# Architecture de systèmes répartis

Dépôt regroupant les travaux pratiques du module **Architecture de systèmes répartis** (BTC2).

| | |
|---|---|
| **Module** | Architecture de systèmes répartis |
| **Niveau** | BTC2 |
| **Auteur** | Imad Atouani |
| **Formateur** | Ayoub Benhamdi |

## Organisation du dépôt

```
systemes-repartis/
├── README.md
└── TP1/
    ├── RAPPORT.pdf        rapport complet
    ├── tp1-rto.md         les deux mesures de RTO et leur explication
    ├── tp1-limites.md     tableau des limites (cahier des charges du TP2) et bonus
    ├── configs/           keepalived.conf de n1 et de n2
    └── captures/          sorties curl de la mission 1, VIP et curl sur la VIP
```

## TP1 — Redondance d'un service sur plusieurs serveurs

Service web nginx dupliqué sur deux serveurs (n1, n2) derrière une IP virtuelle flottante (192.168.56.100)
gérée par keepalived (VRRP), avec un script de santé qui fait basculer la VIP quand le service tombe.

| Panne | RTO mesuré |
|---|---|
| Arrêt de nginx sur le nœud actif | ≈ 6,5 s |
| Extinction brutale du nœud actif | ≈ 2,4 s |
