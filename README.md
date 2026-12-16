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
├── TP1/
│   ├── RAPPORT.pdf        rapport complet
│   ├── tp1-rto.md         les deux mesures de RTO et leur explication
│   ├── tp1-limites.md     tableau des limites (cahier des charges du TP2) et bonus
│   ├── configs/           keepalived.conf de n1 et de n2
│   └── captures/          sorties curl de la mission 1, VIP et curl sur la VIP
├── TP2/
│   ├── RAPPORT.pdf        rapport complet
│   ├── tp2-two-node.md    explication de two_node: 1 et de ses risques
│   ├── tp2-bascules.md    tableau des cinq bascules (RTO), failcounts, journal de la panne matérielle
│   ├── tp2-reponses.md    réponses aux questions des missions 1.3, 2.4, 3.1 et au bonus
│   ├── captures/          état du cluster (pcs status, corosync), ressources et propriétés
│   └── logs/              logs du moniteur pour les cinq scénarios de bascule
└── TP3/
    ├── RAPPORT.pdf            rapport complet
    ├── tp3-idempotence.txt    --check --diff initial, puis les passages à changed=0
    ├── tp3-reponses.md        réponses aux questions des missions 2.2, 3.3 et au bonus
    ├── tp3-oreade-infra.tgz   archive du dépôt Ansible (livrable demandé)
    ├── oreade-infra/          le dépôt Ansible : inventaire, rôle web, site.yml, rolling-update.yml, secret chiffré
    ├── captures/              inventaire et ping, sortie du rolling update, git log
    └── logs/                  log du moniteur de VIP pendant le rolling update
```

## TP1 — Redondance d'un service sur plusieurs serveurs

Service web nginx dupliqué sur deux serveurs (n1, n2) derrière une IP virtuelle flottante (192.168.56.100)
gérée par keepalived (VRRP), avec un script de santé qui fait basculer la VIP quand le service tombe.

| Panne | RTO mesuré |
|---|---|
| Arrêt de nginx sur le nœud actif | ≈ 6,5 s |
| Extinction brutale du nœud actif | ≈ 2,4 s |

## TP2 — Cluster de haute disponibilité avec Pacemaker / Corosync

Cluster `oreade-ha` à deux nœuds : Corosync gère l'appartenance et le quorum, Pacemaker gère un groupe
`oreade_web` (VIP puis nginx) avec stickiness, compteur d'échecs et seuil de migration.

| Scénario | RTO mesuré |
|---|---|
| Standby administratif | ≈ 3,1 s |
| Déplacement (`move-with-constraint`) | ≈ 3,1 s |
| 1er kill de nginx (redémarrage sur place) | ≈ 12,2 s |
| 2e kill de nginx (déplacement du groupe) | ≈ 4,3 s |
| Extinction brutale du nœud actif | ≈ 7,1 s |

## TP3 — Automatisation avec Ansible

Contrôleur Ansible sur `adm` (compte `oreade`, clé SSH vers un compte `ansible` sur n1 et n2), dépôt `oreade-infra`
avec un rôle `web` idempotent (second passage à `changed=0`), puis mise à jour de la version 1.1 en rolling update
piloté par le standby de Pacemaker. Le mot de passe du cluster est chiffré avec Ansible Vault.

| Mesure | Résultat |
|---|---|
| Second passage de `site.yml` | `changed=0` sur n1 et n2 |
| Rolling update 1.0 → 1.1 | 2 bascules (≈ 3,1 s et ≈ 2,7 s), 0 erreur 5xx |
| Dérive simulée sur n2 | détectée par `--check --diff`, corrigée au passage suivant |
