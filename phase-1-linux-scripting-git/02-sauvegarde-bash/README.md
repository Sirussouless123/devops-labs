# Lab 02 · Script Bash de sauvegarde (rsync + rotation + cron)

**Semaine 4** · Compétences : Bash, `rsync`, `cron`, codes retour, journaux

## Le but

Écrire un script `backup.sh` qui sauvegarde automatiquement des dossiers d'une VM (par exemple la config Nginx et le dossier de l'application du lab 01) vers un dossier de sauvegarde, ou vers une autre VM par SSH, et qui ne garde que les sauvegardes les plus récentes.

La **rotation** consiste à supprimer automatiquement les sauvegardes trop anciennes pour ne pas remplir le disque.

## Ce que le script doit faire

- Commencer par `set -euo pipefail` (le script s'arrête à la première erreur, refuse les variables non définies et détecte les erreurs dans les pipes `|`). Comprends et explique chaque lettre dans ton compte rendu.
- Prendre ses réglages en **arguments** ou dans un petit fichier de configuration : dossiers à sauvegarder, destination, nombre de sauvegardes à garder.
- Afficher une aide avec `-h` ou `--help`.
- Créer une sauvegarde **horodatée** (le nom contient la date et l'heure).
- Utiliser `rsync`.
- Ne garder que les **N** dernières sauvegardes (N configurable, par exemple 7).
- Écrire dans un **fichier journal** (*log*) : début, fin, durée, succès ou échec.
- Renvoyer un **code retour** différent de 0 en cas d'échec (destination absente, dossier source introuvable…).
- Être découpé en **fonctions**.

## Automatisation

- Planifier le script avec `cron` (par exemple chaque nuit à 2 h).
- Bonus : faire la même chose avec un **timer `systemd`** et noter la différence avec `cron` dans ton compte rendu.
- Bonus : sauvegarder vers une autre VM par SSH, avec une clé dédiée.

## Critères de réussite

- [ ] `./backup.sh --help` explique comment l'utiliser.
- [ ] Lancé 10 fois avec N = 7, il ne reste que 7 sauvegardes.
- [ ] Avec un dossier source qui n'existe pas, le script s'arrête, l'écrit dans le journal et renvoie un code différent de 0 (vérifie avec `echo $?`).
- [ ] La tâche `cron` tourne vraiment (preuve dans le journal).
- [ ] [ShellCheck](https://www.shellcheck.net/) ne signale aucune erreur sur le script.

## À mettre dans le dépôt

- `backup.sh`
- Un exemple de fichier de configuration (sans aucun secret).
- La ligne `cron` (et l'unité `systemd` si tu fais le bonus).
- Ce README complété.

---

## Mon compte rendu

> À compléter une fois le lab fait.

### Utilisation

### Ce que fait `set -euo pipefail`

### Choix techniques

### Problèmes rencontrés et solutions

### Ce que j'ai appris
