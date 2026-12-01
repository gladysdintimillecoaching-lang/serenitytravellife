# Brief pour Claude Code : Kakeibo Serenity avec comptes séparés

## Objectif
Construire une application web avec un compte par cliente et un espace coach, à partir de ce qui existe déjà dans ce dépôt.

## À lire d'abord
1. `kakeibo-serenity/hercules/PROMPT_HERCULES.md` : toutes les fonctionnalités, les règles de confidentialité et la checklist de vérification. C'est la spécification fonctionnelle.
2. `kakeibo-serenity/index.html` : l'interface actuelle (design, dictée vocale, PDF, textes français et anglais). La reprendre comme base du front-end, sans la réécrire.
3. `multimono-achm/` : un autre projet de ce dépôt qui a déjà une architecture serveur avec comptes (voir `server/auth.js`, `server/db.js`, `server/index.js`, `Dockerfile`). S'en inspirer pour la structure.

## Choix techniques
- Node.js 20, Express, SQLite (`better-sqlite3`), sans framework front-end : l'interface reste en HTML, CSS et JavaScript servis par Express.
- Mots de passe hachés (argon2 ou bcrypt), sessions par cookie `HttpOnly`, `Secure`, `SameSite=Lax`.
- Protection CSRF, limitation du nombre de tentatives de connexion, en-têtes de sécurité (`helmet`), validation de toutes les entrées côté serveur.
- Chaque requête de lecture ou d'écriture est filtrée par l'identifiant de la cliente connectée. Une cliente ne peut jamais lire les données d'une autre.
- La coach lit uniquement les mois partagés par la cliente (copie figée, sans le détail des dépenses). Le taux d'épargne n'est calculé et envoyé que dans l'espace coach.
- E-mails (bienvenue, mot de passe oublié) via SMTP configurable par variables d'environnement.
- Variables d'environnement documentées dans `.env.example`. Aucun secret dans le dépôt.
- Tests automatiques sur l'étanchéité entre comptes, le partage et le retrait, le code d'accès à l'inscription, et le calcul du taux d'épargne.
- `Dockerfile` et README de déploiement.

## Ordre de travail proposé
1. Squelette du serveur, base de données, inscription avec code d'accès, connexion, mot de passe oublié.
2. Carnet de la cliente (reprendre `index.html` et enregistrer côté serveur au lieu du navigateur).
3. Partage avec la coach et retrait.
4. Espace coach : liste, fiche, taux d'épargne par mois, notes, PDF.
5. Réglages de la coach (logo, photo, coordonnées, code d'accès) et suppression de compte avec export des données.
6. Tests, README et déploiement.

## Hébergement
Cette application a besoin d'un serveur qui exécute Node.js. Un hébergement Hostinger de sites HTML ne suffit pas : il faut une offre Hostinger qui prend en charge Node.js (ou un VPS), ou un autre hébergeur. Le site actuel reste en HTML, et l'application est reliée par un bouton ou un sous-domaine, par exemple `kakeibo.serenitytravellife.com`.
