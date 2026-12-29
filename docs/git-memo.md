# Mémo Git : les mots à connaître et ma routine

Ce mémo explique les termes de Git et de GitHub avec des mots simples. Pour pratiquer, fais [Learn Git Branching](https://learngitbranching.js.org/?locale=fr_FR) (existe en français).

## Les mots de base

| Mot | Ce que ça veut dire |
|---|---|
| **Dépôt** (*repository*, *repo*) | Le dossier du projet suivi par Git, avec tout son historique. `devops-labs` est un dépôt. |
| **Cloner** (*clone*) | Copier un dépôt GitHub sur ton PC pour travailler dessus. On le fait une seule fois. |
| **Commit** | Une « photo » de tes fichiers à un instant donné, avec un message qui explique le changement. L'historique du projet est une suite de commits. |
| **Indexer** (*add*, *staging*) | Choisir quels fichiers modifiés iront dans le prochain commit. |
| **Branche** (*branch*) | Une ligne de travail parallèle. Tu travailles sur une branche sans toucher à la version principale. |
| **`main`** | La branche principale : la version « propre » de ton dépôt, celle que les recruteurs voient. |
| **Pousser** (*push*) | Envoyer tes commits de ton PC vers GitHub. |
| **Tirer** (*pull*) | Récupérer sur ton PC les commits qui sont sur GitHub (par exemple après une fusion faite sur le site). |
| **Fusionner** (*merge*) | Intégrer le travail d'une branche dans une autre, en général dans `main`. |
| **Pull request** (PR) | Sur GitHub, une demande de fusion : « voici ma branche, voici ce qui change, je propose de l'intégrer à `main` ». On peut relire les changements avant de cliquer sur *Merge*. |
| **Issue** | Une fiche de tâche sur GitHub (un lab à faire, un bug, une idée). On la ferme quand c'est fait. |
| **Milestone** | Un jalon qui regroupe plusieurs issues avec une date limite. Ici : un milestone par phase. |
| **`.gitignore`** | La liste des fichiers que Git doit ignorer (secrets, fichiers lourds, fichiers temporaires). |
| **Rebase** | Une autre façon d'intégrer des changements, qui réécrit l'historique pour le garder linéaire. À apprendre après `merge`. |
| **Conflit** | Quand deux branches ont modifié la même ligne : Git te demande de choisir la bonne version à la main. |

## Installation (une seule fois)

```bash
git config --global user.name "Ton Nom"
git config --global user.email "l-adresse-de-ton-compte-github"
git clone https://github.com/Sirussouless123/devops-labs.git
cd devops-labs
```

Pour pousser sans retaper ton mot de passe, configure une **clé SSH** sur GitHub (c'est aussi un exercice de la phase 1) : *Settings → SSH and GPG keys*.

## Ma routine pour chaque lab

1. **Je pars d'un `main` à jour**
   ```bash
   git switch main
   git pull
   ```
2. **Je crée une branche pour le lab** (un nom court et clair)
   ```bash
   git switch -c lab/01-vm-nginx-dns
   ```
3. **Je travaille et je fais des petits commits réguliers**
   ```bash
   git status                 # voir ce qui a changé
   git add chemin/du/fichier  # choisir ce qui part dans le commit
   git commit -m "lab01: ajoute la config Nginx du reverse proxy"
   ```
4. **Je pousse ma branche sur GitHub**
   ```bash
   git push -u origin lab/01-vm-nginx-dns
   ```
5. **J'ouvre une pull request** sur GitHub (bouton *Compare & pull request*). Dans la description, j'écris `Closes #1` (le numéro de l'issue du lab) : l'issue se fermera toute seule à la fusion.
6. **Je relis ma PR** (onglet *Files changed*), puis je clique sur **Merge**.
7. **Je reviens sur `main` en local**
   ```bash
   git switch main
   git pull
   ```

Pourquoi passer par des PR alors que je travaille seul ? Parce que c'est comme ça qu'on travaille en entreprise, et que la PR garde une trace propre de chaque lab.

## Écrire un bon message de commit

- Une ligne courte (moins de 70 caractères) qui dit **ce que fait** le commit, au présent : `lab02: ajoute la rotation des sauvegardes`.
- Préfixe avec le lab ou le sujet (`lab01:`, `docs:`, `fix:`) pour s'y retrouver.
- Un commit = un changement logique. Évite `update`, `test`, `modifs`.

## Les règles d'or

- **Jamais de secret dans Git** : mot de passe, clé privée, token, fichier `.env`. Même supprimé ensuite, il reste dans l'historique.
- Pas de fichiers lourds (images disque de VM, ISO) : ils sont déjà dans le `.gitignore`.
- `git status` avant chaque commit pour vérifier ce que tu envoies.
