# Lab 01 · 3 VM : site web en HTTPS derrière Nginx, avec mon propre DNS

**Semaines 1 à 3** · Compétences : Linux admin, réseau sous Linux, Nginx, TLS, pare-feu

## Le but

Monter un petit réseau de 3 machines virtuelles, comme un mini datacenter :

| VM | Rôle |
|---|---|
| `web` | Fait tourner une petite application web, publiée par **Nginx** en reverse proxy, en **HTTPS** |
| `dns` | Serveur DNS du lab (`bind` ou `dnsmasq`) qui résout les noms des machines |
| `client` | Machine qui teste tout : elle doit joindre le site par son **nom**, en HTTPS |

Un **reverse proxy** est un serveur qui reçoit les requêtes des clients et les transmet à l'application cachée derrière lui (ici Nginx reçoit en HTTPS et transmet à l'appli qui écoute en local).

## Contraintes

- Distribution au choix : Debian 12 ou Ubuntu Server 24.04 (sans interface graphique).
- Un réseau privé entre les 3 VM (dans VirtualBox : réseau interne ou *host-only*) avec un **plan d'adressage que tu choisis et que tu documentes**.
- Un nom de domaine local pour le lab (par exemple `lab.local` ou un domaine de ton choix) servi par la VM `dns`.
- Connexion SSH **par clé uniquement** sur les VM (mot de passe désactivé), pas de connexion SSH en `root`.
- Un utilisateur administrateur avec `sudo` sur chaque VM.
- L'application web peut être très simple (une page qui affiche le nom de la machine et l'heure, en Python ou Java). Elle ne doit **pas** être joignable directement depuis le client : seulement via Nginx.
- HTTPS : Let's Encrypt a besoin d'un vrai domaine public, ce qui n'est pas le cas dans un lab local. Crée donc **ta propre autorité de certification** (avec `openssl` ou l'outil `mkcert`), signe le certificat du site avec elle, et fais confiance à cette autorité sur le client.
- HTTP (port 80) doit rediriger vers HTTPS (port 443).
- Pare-feu `nftables` sur `web` et `dns` : on n'ouvre que ce qui est nécessaire.

## Étapes conseillées

1. Créer les 3 VM, le réseau, et noter le plan d'adressage dans ce README.
2. Sécuriser l'accès : utilisateurs, `sudo`, clés SSH, mises à jour.
3. Monter le DNS et vérifier la résolution depuis le client.
4. Lancer l'application sur `web` comme **service `systemd`** (elle redémarre seule si la VM redémarre).
5. Mettre Nginx devant, en HTTP d'abord, puis en HTTPS.
6. Fermer tout le reste avec `nftables`, puis vérifier avec `ss` et depuis le client que seuls les bons ports répondent.

## Critères de réussite

- [ ] Depuis `client`, `dig` sur le nom du site renvoie la bonne adresse, servie par la VM `dns`.
- [ ] Depuis `client`, `curl` sur `https://<nom-du-site>` affiche la page **sans erreur de certificat** (sans l'option `-k`).
- [ ] `http://<nom-du-site>` redirige vers HTTPS.
- [ ] L'application ne répond pas si on l'appelle directement sur son port depuis `client`.
- [ ] Après un redémarrage de `web`, le site revient tout seul.
- [ ] La connexion SSH par mot de passe est refusée.

## À mettre dans le dépôt

- `configs/` : les fichiers de configuration utiles (Nginx, DNS, `nftables`, unité `systemd`, `sshd_config` modifié). **Jamais de clé privée** (ni SSH, ni TLS).
- `app/` : le code de la petite application.
- Ce README complété avec ton compte rendu (ci-dessous) et un schéma du réseau (draw.io ou Excalidraw, exporté en PNG dans ce dossier).

---

## Mon compte rendu

> À compléter une fois le lab fait.

### Plan d'adressage

| VM | Adresse IP | Nom DNS |
|---|---|---|
| web | | |
| dns | | |
| client | | |

### Schéma

### Ce que j'ai fait

### Commandes clés

### Problèmes rencontrés et solutions

### Ce que j'ai appris
