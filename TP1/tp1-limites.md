# TP1 — Limites de la redondance keepalived / VRRP

| Limite constatée | Preuve obtenue (commande / observation) | Exigence pour le TP2 |
|---|---|---|
| L'état applicatif n'est pas répliqué | Fichier `export-flotte-2026-10.csv` déposé sur n1 : visible depuis adm via la VIP (`X-Served-By: n1`). Après `systemctl stop nginx` sur n1, `curl http://192.168.56.100/uploads/` répond `X-Served-By: n2` avec un dossier vide. | Stockage partagé ou répliqué (DRBD, NFS…) géré par le cluster comme une ressource |
| Rien ne garantit l'ordre « VIP après service » | nginx arrêté sur n1 et n2 : n1 garde la VIP (priorités 90 contre 40, `ip -4 addr` montre la .100 sur n1) mais `curl` sur la VIP depuis adm renvoie `code HTTP : 000` | Contraintes d'ordre et de colocalisation : démarrer le service puis la VIP, sur le même nœud |
| Aucune notion de quorum : un lien coupé → deux maîtres | VRRP bloqué en entrée sur n2 (`nft … ip protocol 112 drop`) : la VIP 192.168.56.100 apparaît sur n1 **et** sur n2. Dans le journal de n1 : « Received advert from 192.168.56.12 with lower priority 100, ours 150, forcing new election » toutes les secondes. | Quorum (au moins 3 votants ou un arbitre) et fencing / STONITH pour isoler le nœud coupé |
| La préemption fait basculer le service inutilement | Au retour de n1 après le poweroff, n2 repasse BACKUP à 11:52:00 (« higher priority 150, ours 100 ») alors qu'il servait correctement le site | Garder la ressource là où elle tourne (`nopreempt` / stickiness), retour manuel ou planifié |
| Aucun compteur d'échec, aucune politique de retentative | 3 arrêts/redémarrages de nginx sur n1 en 40 s : 6 changements MASTER/BACKUP dans le journal (11:59:56 → 12:00:35). keepalived n'a jamais relancé nginx et n'a jamais écarté n1. | Compteur d'échecs avec seuil (bannir le nœud après N échecs), redémarrage local du service avant de basculer |

## Mission bonus : répartition de charge vs bascule

Avec le répartiteur nginx sur adm (port 8080), les requêtes alternent entre n1 et n2. Quand nginx est arrêté
sur n2, les 6 requêtes suivantes répondent toutes `200` par n1, sans aucune erreur visible pour le client.

La répartition fait travailler les deux nœuds en même temps (actif/actif) : on double la capacité, et
une panne ne coupe rien puisque la requête est renvoyée sur l'autre nœud (`proxy_next_upstream`), sans attendre
une élection. Avec la bascule, un seul nœud travaille et l'autre attend.

Par contre, le répartiteur sur adm devient un nouveau point unique de défaillance : si adm tombe,
plus personne n'accède au site même si n1 et n2 vont bien. Il faudrait doubler le répartiteur lui-même,
par exemple avec deux répartiteurs derrière une VIP keepalived.
