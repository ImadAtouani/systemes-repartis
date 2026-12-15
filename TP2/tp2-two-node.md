# TP2 — La directive `two_node: 1`

```
quorum {
    provider: corosync_votequorum
    two_node: 1
}
```

`corosync-quorumtool -s` sur n1 :

```
Expected votes:   2
Total votes:      2
Quorum:           1
Flags:            2Node Quorate WaitForAll
```

## Ce qu'elle fait au calcul du quorum

Normalement le quorum est la majorité stricte des votes : avec 2 nœuds à 1 vote chacun, il faut
(2 / 2) + 1 = 2 votes. `two_node: 1` abaisse ce seuil à 1 (on le voit avec `Quorum: 1` alors qu'il y a
2 votes). Un nœud qui se retrouve seul garde donc le quorum.

Elle active aussi automatiquement `wait_for_all` (flag `WaitForAll`) : au démarrage, le cluster ne
devient quorate qu'après avoir vu les deux nœuds au moins une fois.

## Pourquoi elle est nécessaire

Sans elle, la perte d'un seul nœud fait perdre le quorum au survivant, qui arrête ses ressources.
Le cluster tomberait dès qu'un nœud tombe, donc la redondance ne servirait à rien. On l'a vérifié en
mission 3.3 : après le poweroff de n2, n1 est resté `partition with quorum` et a repris le service.

## Pourquoi elle est dangereuse

Le cluster ne fait pas la différence entre « l'autre nœud est mort » et « le lien entre nous est coupé ».
Si c'est le lien qui tombe, chaque nœud ne voit que lui-même, a 1 vote, donc le quorum, et se croit
légitime : les deux démarrent la VIP et nginx, c'est le split-brain. Normalement c'est le fencing
(STONITH) qui départage, le premier qui éteint l'autre gagne. Ici `stonith-enabled=false`, donc rien
n'empêche les deux maîtres. Le journal de la mission 3.3 le montre bien : « Stonith/shutdown of node n2
was not expected », Pacemaker n'a aucune preuve que n2 est vraiment arrêté.
`wait_for_all` ne protège qu'au démarrage, pas pendant une coupure. La vraie solution est un 3e votant
(qdevice), prévu au TP5.
