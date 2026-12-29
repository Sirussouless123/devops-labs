# Lab 03 · Script Python de supervision de sites avec alerte

**Semaine 5** · Compétences : Python, HTTP, JSON/YAML, `argparse`, journaux, alertes

## Le but

Écrire un petit outil en ligne de commande `check_sites.py` qui vérifie que plusieurs sites web répondent correctement et qui envoie une **alerte** quand l'un d'eux tombe.

C'est la première brique du **projet fil rouge** : cet outil de supervision pourra devenir l'application que tu conteneurises en phase 2 puis déploies sur AWS en phase 3.

## Ce que le script doit faire

- Lire la liste des sites à surveiller dans un fichier **YAML** ou **JSON** (URL, code HTTP attendu, délai maximum de réponse).
- Pour chaque site, faire une requête avec la bibliothèque `requests` et mesurer : le **code HTTP**, le **temps de réponse**, et si la page a répondu avant le délai maximum.
- Afficher un résumé clair dans le terminal (site OK / KO, code, temps).
- Proposer des options avec `argparse` : chemin du fichier de config, `--json` pour sortir le résultat en JSON, `--verbose`.
- Écrire un journal avec le module `logging`.
- Renvoyer un **code retour** différent de 0 si au moins un site est KO (pour pouvoir l'utiliser dans un autre script ou une CI plus tard).
- Envoyer une **alerte** quand un site est KO, au choix : webhook Discord ou Slack, bot Telegram, ou e-mail. Le jeton ou le mot de passe se lit dans une **variable d'environnement**, jamais dans le code ni dans le dépôt.

## Pour tester

- Surveille ton site HTTPS du lab 01, plus quelques sites publics.
- Ajoute exprès une URL qui n'existe pas et une URL très lente pour vérifier que les cas d'erreur sont bien gérés (site injoignable, délai dépassé, erreur de certificat).

## Critères de réussite

- [ ] `python check_sites.py --help` explique comment l'utiliser.
- [ ] Un site arrêté (coupe Nginx sur la VM `web`) déclenche bien une alerte.
- [ ] Le script ne plante pas sur un site injoignable : il le signale comme KO.
- [ ] Aucun secret dans le dépôt (vérifie avec `git log -p` avant de pousser).
- [ ] Un fichier `requirements.txt` liste les dépendances, et le README explique comment installer et lancer l'outil dans un environnement virtuel (`python -m venv`).
- [ ] Bonus : quelques tests avec `pytest`.
- [ ] Bonus : lancement automatique toutes les 5 minutes avec `cron` ou un timer `systemd`.

## À mettre dans le dépôt

- `check_sites.py`, `requirements.txt`, un exemple de fichier de configuration `sites.example.yaml`.
- Ce README complété.

---

## Mon compte rendu

> À compléter une fois le lab fait.

### Installation et utilisation

### Exemple de sortie

### Choix techniques

### Problèmes rencontrés et solutions

### Ce que j'ai appris
