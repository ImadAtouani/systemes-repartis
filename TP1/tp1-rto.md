# TP1 — Mesures d'indisponibilité (RTO)

Les mesures sont faites depuis `adm` avec `/home/oreade/watch-vip.sh`, qui interroge la VIP toutes les ~0,5 s
(un `000` veut dire pas de réponse). J'ai calculé le RTO avec les horodatages du log plutôt qu'avec
« nombre de 000 × 0,5 s », parce qu'une sonde en échec prend un peu plus de temps (timeout de curl à 0,4 s).

## Résumé

| Panne | Sondes en échec | Premier `000` | Première réponse de n2 | RTO |
|---|---|---|---|---|
| 3.1 — nginx arrêté sur n1 | 12 | 11:47:49.304 | 11:47:55.754 | **≈ 6,5 s** |
| 3.2 — n1 éteint brutalement | 3 | 11:50:38.042 | 11:50:40.444 | **≈ 2,4 s** |

Dans les deux cas la VIP a changé de nœud en moins de 10 s.

## 3.1 — Panne du service (le processus meurt, le serveur vit)

```
11:47:48.763 200 n1
11:47:49.304 000 -
...
11:47:55.754 200 n2
```

Journal keepalived de n1 :

```
11:47:50 Script `chk_oreade` now returning 7
11:47:52 VRRP_Script(chk_oreade) failed (exited with status 7)
11:47:52 (VI_OREADE) Changing effective priority from 150 to 90
11:47:55 (VI_OREADE) Master received advert from 192.168.56.12 with higher priority 100, ours 90
11:47:55 (VI_OREADE) Entering BACKUP STATE
```

Ce qui fait perdre la VIP à n1, c'est le bloc `track_script { chk_oreade }` avec le `vrrp_script`.
Le script interroge `http://127.0.0.1/health` toutes les 2 s (`interval 2`). Après 2 échecs de suite
(`fall 2`), keepalived applique `weight -60`, donc la priorité de n1 passe à 150 − 60 = 90. C'est moins
que les 100 de n2, donc n2 prend la VIP et l'annonce par ARP gratuit. Le serveur n1 lui-même marche
toujours, c'est seulement sa priorité qui a baissé.

Le temps se décompose en ~3 s de détection par le script (code 7 de curl = connexion refusée)
et ~3 s d'élection VRRP.

Avec `weight -20`, n1 serait tombé à 150 − 20 = 130, ce qui reste au-dessus de 100. Il aurait donc
gardé la VIP alors que nginx était arrêté, et le site serait resté en panne jusqu'à ce que quelqu'un
relance nginx. Il faut que le poids soit plus grand que l'écart de priorité entre les deux nœuds (50 ici).

## 3.2 — Panne brutale du serveur (`VBoxManage controlvm "oreade-n1" poweroff`)

```
11:50:37.113 200 n1
11:50:38.042 000 -
...
11:50:40.444 200 n2
```

Journal de n2 : `11:50:39 (VI_OREADE) Entering MASTER STATE`.

Cette fois la bascule est plus rapide. Quand n1 est éteint d'un coup, ses annonces VRRP s'arrêtent tout
de suite. n2 attend le délai d'expiration du master (`advert_int` × 3, plus un petit décalage
lié à sa priorité, ≈ 3,6 s après la dernière annonce reçue) et prend la VIP. Il n'y a qu'un seul délai.

En 3.1, n1 était vivant et continuait d'envoyer ses annonces, donc pour n2 tout allait bien. Il fallait
d'abord que le script local de n1 détecte la panne (2 × 2 s), puis seulement l'élection.
Les deux délais s'additionnent, d'où le RTO plus long.

## Retour de n1 : préemption

Au redémarrage de n1 (`VBoxManage startvm "oreade-n1" --type headless`), la VIP revient sur n1 :

```
11:51:59.813 200 n2
11:52:00.362 200 n1
```

Journal de n2 :

```
11:52:00 (VI_OREADE) Master received advert from 192.168.56.11 with higher priority 150, ours 100
11:52:00 (VI_OREADE) Entering BACKUP STATE
```

Ici la coupure a été trop courte pour que le moniteur la voie (0 `000`), mais c'est quand même une
deuxième bascule qui ne sert à rien : n2 marchait très bien. C'est la préemption VRRP : le nœud de plus
forte priorité reprend toujours la VIP quand il revient. Si n1 est instable, la VIP peut faire des
allers-retours (flapping). La contre-mesure est de mettre les deux nœuds en `state BACKUP` avec
`nopreempt`, pour que la VIP reste sur le nœud qui la porte jusqu'à sa propre panne.
