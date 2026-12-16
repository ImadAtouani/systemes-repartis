# TP3 — Réponses aux questions

## Écarts avec l'énoncé

- `sudo` et `git` ne sont pas installés sur une Debian 12 minimale (mot de passe root donné à l'installation) :
  `apt -y install sudo` sur n1 et n2 avant de créer `/etc/sudoers.d/ansible`, et `apt -y install git` sur adm.
- Le compte `oreade` n'existait pas sur adm (seul le dossier `/home/oreade` avec `watch-vip.sh`) : il a été créé
  avec `useradd -d /home/oreade -s /bin/bash oreade`.
- `python3-apt` était déjà présent : `--check` a fonctionné directement.

## Mission 1 — Remarque sur les facts

`ansible web -m setup -a 'filter=ansible_default_ipv4'` renvoie `10.0.2.15` (interface `enp0s3`) sur les deux nœuds :
l'adresse « par défaut » est celle de la route par défaut, donc la carte NAT, identique sur toutes les VM. Ce n'est pas
l'adresse du cluster (`enp0s8`), il ne faut pas s'en servir pour identifier un nœud.
`ansible cluster -a 'crm_node -l'` affiche `CHANGED` alors qu'il ne fait que lire : le module `command` ne sait pas si
la commande a modifié quelque chose. Dans un playbook on met `changed_when: false` sur ce type de tâche.

## Mission 2.2 — Lignes de différence trouvées sur n2 par `--check --diff`

| Élément | Écart entre l'état posé à la main (TP1) et le code |
|---|---|
| Paquets | `iputils-arping` absent (`The following NEW packages will be installed: iputils-arping`) |
| `/var/www/oreade/index.html` | `+<p>Deploye par Ansible</p>` |
| `/etc/nginx/sites-available/oreade` | `+# Fichier gere par Ansible - toute modification locale sera ecrasee` et `+    add_header X-App-Version "1.0" always;` |
| `worker_connections` | `ok` : la valeur Debian par défaut est déjà 768 |

n1 présente exactement les mêmes écarts (seul le nom du nœud change dans la page). Dans notre lab, n1 et n2 avaient
été configurés avec les mêmes commandes au TP1, donc il n'y avait pas de divergence entre eux : les écarts viennent
uniquement de ce que le code ajoute (mention Ansible, en-tête de version, paquet arping).

Autres observations : en mode `--check`, `nginx -t` est `skipping` (une tâche `command` n'est pas simulée), et le
handler est `changed` sur n1 (nginx actif) mais `skipping` sur n2 (nginx arrêté par le cluster), ce qui montre que la
condition `when` protège le nœud passif.

Idempotence : 1er passage `changed=4` (n1) / `changed=3` (n2), second passage `changed=0` sur les deux nœuds.
`systemctl is-enabled nginx` reste `disabled` sur n1 et n2, et la VIP renvoie `X-App-Version: 1.0`.

## Mission 3.3 — `serial: 1`, `max_fail_percentage: 0` et `crm_resource --wait`

- **`serial: 1`** traite les nœuds un par un : n1 entièrement, puis n2. Il garantit qu'un nœud reste en service
  pendant que l'autre est mis à jour. Il ne dit pas quoi faire en cas d'échec : par défaut Ansible écarte le nœud en
  erreur mais continue avec le suivant.
- **`max_fail_percentage: 0`** arrête tout le playbook au premier échec : si n1 rate sa mise à jour, n2 n'est jamais
  touché et reste sain. Seul, il ne limite pas le nombre de nœuds traités en même temps : sans `serial`, n1 et n2
  passeraient en standby ensemble et le service serait coupé.
- Il faut les deux : un nœud à la fois, et arrêt à la première erreur.
- **Sans `crm_resource --wait`**, Ansible enchaînerait pendant que Pacemaker déplace encore les ressources. La
  vérification « nginx ne tourne plus » pourrait échouer (nginx encore en cours d'arrêt), et surtout, juste après le
  `unstandby` de n1, le `standby` de n2 pourrait arriver alors que le groupe n'a pas fini de redémarrer : les deux
  nœuds seraient indisponibles en même temps, et le contrôle de la VIP pourrait passer sur un cluster pas encore stable.

Résultat mesuré (`/tmp/tp3-rolling.log`) : 2 bascules, ≈ 3,1 s (10:50:05 → 10:50:08, n1 → n2) puis ≈ 2,7 s
(10:50:30 → 10:50:32, n2 → n1), 10 sondes `000`, 147 sondes `200`, **0 ligne 5xx**. Grâce à la stickiness, le groupe
est resté sur n2 après le retour de n1, et n'est revenu sur n1 qu'au standby de n2 : 2 bascules au lieu de 4.
En actif/passif, une coupure nulle est impossible (chaque standby arrête puis redémarre le groupe) : il faudrait un
fonctionnement actif/actif derrière un répartiteur.

État final : `X-App-Version: 1.1`, `version 1.1` dans `index.html` sur n1 et n2, `pcs status nodes` sans nœud en
standby. La seule contrainte présente est `location-oreade_web-n1-50`, posée volontairement au bonus du TP2 : aucune
contrainte `cli-prefer`/`cli-ban` laissée par un move, puisque le playbook utilise standby/unstandby.

## Bonus — Vault et dérive

Le mot de passe `hacluster` est chiffré dans `group_vars/cluster_vault.yml` (`$ANSIBLE_VAULT;1.1;AES256`), illisible
dans Git ; Ansible le déchiffre avec `--ask-vault-pass`. Le mot de passe du vault n'est pas dans le dépôt. Remarque :
la commande `debug` affiche le secret en clair, dans un vrai playbook on mettrait `no_log: true`.

Dérive simulée sur n2 (`worker_connections 768` → `64` à la main) : `--check --diff --limit n2` la montre
(`- worker_connections 64;` / `+ worker_connections 768;`, `changed=1`), puis `ansible-playbook site.yml --limit n2`
la corrige, et un passage complet redonne `changed=0` sur les deux nœuds.

**Pourquoi `--check --diff` est le bon outil d'audit** : il compare l'état réel de chaque machine à l'état décrit
dans le code, sans rien modifier, et montre l'écart ligne par ligne, nœud par nœud.

**Sa limite** : il ne voit que ce que le code décrit. Un paquet installé à la main, un compte ajouté, un fichier que
le rôle ne gère pas ou un service lancé hors du cluster passent inaperçus. Même dans `nginx.conf`, `lineinfile` ne
contrôle que la ligne `worker_connections`. En mode check, les tâches `command`/`shell` ne sont pas exécutées
(`nginx -t` était `skipping`). Et c'est une photo à un instant donné : il faut le relancer régulièrement.
