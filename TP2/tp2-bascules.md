# TP2 — Les trois bascules et leur coût

Mesures faites depuis `adm` avec `/home/oreade/watch-vip.sh` (une sonde toutes les ~0,5 s, `000` = pas de
réponse). Le RTO est calculé avec les horodatages, du premier échec à la première réponse du nouveau nœud
(les sondes en échec durent plus longtemps à cause du timeout de curl). Logs dans `logs/`.

| Scénario | RTO mesuré | Mécanisme de détection | Visible du client ? |
|---|---|---|---|
| 3.1 standby | ≈ 3,1 s (5 sondes en échec) | Aucun : ordre de l'administrateur (`pcs node standby n1`). Pacemaker arrête nginx puis la VIP sur n1 et les démarre sur n2 | Oui, courte coupure due à l'arrêt/démarrage en série |
| 3.1 move | ≈ 3,1 s (5 sondes) | Aucun : contrainte de localisation INFINITY (`cli-prefer-oreade_web`) posée par `move-with-constraint` | Oui, courte coupure, même séquence |
| 3.2 1ᵉʳ kill | ≈ 12,2 s (23 sondes) | Opération `monitor` de nginx (toutes les 15 s) qui renvoie `not running`, redémarrage sur place, failcount n1 = 1 | Oui, la plus longue : dépend du moment du prochain monitor (0 à 15 s) |
| 3.2 2ᵉ kill | ≈ 4,3 s (8 sondes) | Même monitor ; failcount n1 = 2 = `migration-threshold`, le groupe est déplacé sur n2 | Oui, courte ici car le monitor est passé 1 s après le kill |
| 3.3 poweroff | ≈ 7,1 s (8 sondes) | Corosync : token perdu (3000 ms) puis consensus (3600 ms) → `Node n2 state is now lost`, démarrage du groupe sur n1 | Oui, ~7 s ; le service ne revient pas au retour du nœud |

## Détail des logs

```
standby   10:49:33.150 200 n1 / 10:49:33.717 000 / 10:49:36.800 200 n2
move      10:51:30.511 200 n2 / 10:51:31.056 000 / 10:51:34.110 200 n1
kill1     10:53:25.811 200 n1 / 10:53:26.342 000 / 10:53:38.576 200 n1
kill2     10:54:53.838 200 n1 / 10:54:54.367 000 / 10:54:58.621 200 n2
poweroff  10:57:22.144 200 n2 / 10:57:23.074 000 / 10:57:30.130 200 n1
```

## Compteurs d'échec (mission 3.2)

Après le 1er kill :

```
Failed Resource Actions:
  * oreade_nginx 15s-interval monitor on n1 returned 'not running' (failed) at Tue Dec 15 10:53:35 2026
Failcounts for resource 'oreade_nginx'
  n1: 1
```

Après le 2e kill (groupe sur n2) :

```
  * oreade_vip        (ocf:heartbeat:IPaddr2):         Started n2
  * oreade_nginx      (systemd:nginx):         Started n2
Failed Resource Actions:
  * oreade_nginx 15s-interval monitor on n1 returned 'not running' (failed) at Tue Dec 15 10:54:55 2026
Failcounts for resource 'oreade_nginx'
  n1: 2
```

Puis `pcs resource cleanup oreade_nginx` → `No failcounts`, le groupe reste sur n2.

## Extrait de journal de la mission 3.3 (sur n1, survivant)

Le groupe tournait sur n2, c'est donc `oreade-n2` qui a été éteint (`VBoxManage controlvm "oreade-n2" poweroff`).

```
10:57:23 corosync [TOTEM ] Token has not been received in 2250 ms
10:57:24 corosync [TOTEM ] A processor failed, forming new configuration: token timed out (3000ms), waiting 3600ms for consensus.
10:57:28 corosync [QUORUM] Sync members[1]: 1
10:57:28 corosync [QUORUM] Sync left[1]: 2
10:57:28 corosync [QUORUM] Members[1]: 1
10:57:28 pacemaker-based:    notice: Node n2 state is now lost
10:57:28 pacemaker-controld: notice: Node n2 state is now lost
10:57:28 pacemaker-controld: warning: Stonith/shutdown of node n2 was not expected
10:57:28 pacemaker-fenced:   notice: Purged 1 peer with id=2 and/or uname=n2 from the membership cache
10:57:28 pacemaker-attrd:    notice: Lost attribute writer n2
10:57:29 pacemaker-schedulerd: notice: On loss of quorum: Ignore
```

Environ 5 s de détection côté Corosync, puis ~2 s pour démarrer le groupe sur n1. n1 reste
`partition with quorum` seul grâce à `two_node: 1`. « Stonith/shutdown of node n2 was not expected » :
sans fencing, Pacemaker n'a aucune preuve que n2 est vraiment arrêté.

Au redémarrage de n2, `pcs status` affiche `Online: [ n1 n2 ]` et le groupe reste sur n1 : grâce à
`resource-stickiness`, pas de retour automatique (contrairement à la préemption VRRP du TP1).
