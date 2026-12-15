# TP2 — Réponses aux questions

## Mission 1.3 — `two_node: 1`

`two_node: 1` abaisse le quorum de 2 à 1 vote (`Quorum: 1` dans `corosync-quorumtool -s`), donc un nœud seul
reste quorate. C'est nécessaire, sinon la perte d'un nœud arrêterait aussi le survivant. Mais c'est
dangereux : si c'est le lien qui est coupé et pas un nœud, les deux nœuds ont chacun le quorum et démarrent
le service, ce qui donne un split-brain. Sans fencing rien ne les départage, et `wait_for_all` (activé
automatiquement) ne protège qu'au démarrage. Détails dans `tp2-two-node.md`.

## Mission 2.4 — Quelle exigence du TP1 chaque élément satisfait-il ?

| Élément | Limite du TP1 à laquelle il répond |
|---|---|
| Le groupe `oreade_web` | « Rien ne garantit l'ordre VIP après service » : les ressources démarrent dans l'ordre (VIP puis nginx), s'arrêtent dans l'ordre inverse et restent toujours sur le même nœud |
| `resource-stickiness=100` | « La préemption fait basculer le service inutilement » : la ressource préfère rester où elle tourne, elle ne revient pas sur un nœud qui redémarre |
| `migration-threshold=2` | « Aucun compteur d'échec, aucune politique de retentative » : 1er échec = redémarrage sur place, 2e échec = déplacement du groupe, avec un failcount consultable (`failure-timeout=120s` oublie les échecs après 2 min) |

## Mission 3.1 — Pourquoi `move-with-constraint` et `ban` doivent toujours être suivis de `pcs resource clear`

Ces commandes ne déplacent pas la ressource une seule fois : elles créent une contrainte de localisation
permanente. Après `pcs resource move-with-constraint oreade_web n1`, on a vu dans `pcs constraint --full` :

```
Node: n1 (score:INFINITY) (role:Started) (id:cli-prefer-oreade_web)
```

Un score INFINITY est plus fort que la stickiness. Si on l'oublie : quand n1 tombe le groupe part sur n2,
mais il revient sur n1 dès son retour, ce qui fait une coupure de plus (le même problème que la préemption
VRRP). Avec `ban`, c'est −INFINITY : le nœud est interdit pour toujours, et si l'autre nœud tombe le service
ne peut plus tourner nulle part. La contrainte reste dans la configuration sans que personne ne s'en
souvienne et fausse toutes les bascules suivantes. `pcs resource clear oreade_web` l'a supprimée
(« Removing constraint: cli-prefer-oreade_web ») et `pcs constraint --full` est redevenu vide.

À noter : depuis pcs 0.11, `pcs resource move` supprime sa contrainte tout seul après le déplacement
(« Location constraint created to move resource 'oreade_web' has been removed »).

## Mission bonus — `prefers n1=50` contre `resource-stickiness=100`

Le groupe était sur n2, avec la contrainte `pcs constraint location oreade_web prefers n1=50`.
`crm_simulate -LS` ne prévoit aucune action (Transition Summary vide), et les scores donnent :

```
pcmk__primitive_assign: oreade_vip allocation score on n1: 50
pcmk__primitive_assign: oreade_vip allocation score on n2: 200
pcmk__primitive_assign: oreade_nginx allocation score on n1: -INFINITY
pcmk__primitive_assign: oreade_nginx allocation score on n2: 100
```

Le groupe ne revient donc pas sur n1. Dans un groupe, la stickiness des ressources actives s'additionne
(100 + 100 = 200 sur n2), ce qui est bien plus que la préférence de 50 pour n1. nginx a −INFINITY sur n1
parce qu'il doit suivre la VIP. C'est le comportement voulu par Oréade : n1 préféré, sans bascule
automatique à son retour. Pour qu'il revienne tout seul, il faudrait une préférence supérieure à 200
(par exemple 201, ou INFINITY), au prix d'une coupure à chaque retour de n1.
