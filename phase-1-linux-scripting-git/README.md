# Phase 1 · Linux, scripting et Git

**Période :** 29 décembre 2026 → 31 janvier 2027 (5 semaines, environ 10 h par semaine)
**Pourquoi :** tout le DevOps repose sur Linux en ligne de commande. Le but est d'avoir un dépôt GitHub à montrer **dès les candidatures de stage** (février – mars).

## Ce que je dois savoir faire à la fin

- **Linux admin :** arborescence, droits, utilisateurs, paquets (`apt`/`dnf`), `systemd`, `journald`, `cron`, SSH par clé, disques et LVM.
- **Réseau sous Linux :** `ip`, `ss`, `nftables`, DNS (`bind` ou `dnsmasq`), Nginx en reverse proxy, TLS.
- **Bash :** variables, boucles, conditions, fonctions, codes retour, `set -euo pipefail`.
- **Python pour l'automatisation :** fichiers, JSON/YAML, requêtes HTTP (`requests`), petit outil en ligne de commande avec `argparse`.
- **Git :** branches, merge, pull requests, `.gitignore`, messages de commit propres (voir [le mémo Git](../docs/git-memo.md)).

## Les 3 labs

| # | Lab | Issue |
|---|---|---|
| 01 | [3 VM : site web derrière Nginx en HTTPS + serveur DNS](01-vm-nginx-dns/) | voir l'onglet *Issues* |
| 02 | [Script Bash de sauvegarde (rsync + rotation + cron)](02-sauvegarde-bash/) | voir l'onglet *Issues* |
| 03 | [Script Python de supervision de sites avec alerte](03-supervision-python/) | voir l'onglet *Issues* |

## Programme semaine par semaine

Les cours du second semestre reprennent le **4 janvier** : la semaine 1 est la plus chargée, ensuite on passe au rythme « 2 soirs + 1 demi-journée le week-end ».

| Semaine | Dates | Théorie | Pratique |
|---|---|---|---|
| 1 | 29 déc. → 4 janv. | Learn Git Branching (niveaux principaux) · Linux Journey : *Getting Started*, *Command Line*, *Text-Fu* | Installer VirtualBox, créer les 3 VM (lab 01, étape 1). Cloner ce dépôt, premier commit sur une branche. |
| 2 | 5 → 11 janv. | Linux Journey : *User Management*, *Permissions*, *Processes*, *Packages* · OverTheWire Bandit 0 → 5 | Lab 01 : SSH par clé entre les VM, utilisateurs, mises à jour, `systemd`. |
| 3 | 12 → 18 janv. | Linux Journey : *Networking* · `ip`, `ss`, `nftables` · OverTheWire Bandit 6 → 10 | Lab 01 : DNS, Nginx en reverse proxy, HTTPS, pare-feu. Fusionner la PR du lab 01. |
| 4 | 19 → 25 janv. | Bash : *The Linux Command Line* (W. Shotts), partie 4 « Writing Shell Scripts » | Lab 02 : script de sauvegarde + `cron`. Fusionner la PR du lab 02. |
| 5 | 26 → 31 janv. | Python : `argparse`, `requests`, `json`, `logging` | Lab 03 : script de supervision. Soigner les README. Épingler le dépôt sur mon profil. |

Si une semaine déborde (partiels, TP du M1), décale le lab suivant plutôt que de bâcler. Le minimum à avoir pour février : le lab 01 et le lab 02 propres.

## Ressources

- [Linux Journey](https://linuxjourney.com) puis [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) pour la ligne de commande.
- [Learn Git Branching](https://learngitbranching.js.org/?locale=fr_FR) pour Git.
- *The Linux Command Line*, William Shotts (livre gratuit sur [linuxcommand.org](https://linuxcommand.org/tlcl.php)).
- [roadmap.sh/devops](https://roadmap.sh/devops) comme carte générale du métier.

## Certification

Aucune pour cette phase. Un dépôt GitHub propre compte plus pour un stage de M1.
