# 5 - Variables d'environnement

Dans le dépôt `CandidAct-hackathon-docker`, créer un `.env` :

```
MYSQL_DATABASE=candidact
MYSQL_USER=app_user
MYSQL_PASSWORD=app_password
MYSQL_ROOT_PASSWORD=root

DATABASE_URL=mysql://app_user:app_password@db:3306/candidact
```

Et dans `CandidAct-hackathon-backend/.env.local` (non versionné), la même `DATABASE_URL` ainsi que `APP_SECRET`, `JWT_SECRET_KEY` / `JWT_PUBLIC_KEY` / `JWT_PASSPHRASE`, et `CORS_ALLOW_ORIGIN`.

Docker Compose lit automatiquement le fichier `.env` pour remplacer les expressions `${VARIABLE}` présentes dans `docker-compose.yml`.

### Pourquoi un fichier `.env` ?

Il permet de centraliser les paramètres qui changent selon la machine :
- les ports exposés sur la machine
- le nom de la base de données
- les identifiants MySQL
- l'URL de connexion utilisée par Symfony

Le `.env` doit être placé à côté de `docker-compose.yml`, et ne doit pas être versionné s'il contient des secrets.

### Comment les services communiquent entre eux

Docker Compose crée un réseau interne où chaque service est joignable par son **nom** (pas `localhost`) :

- le backend se connecte à MariaDB via `mysql://app_user:app_password@db:3306/candidact` — `db` est le nom du service
- le port 3306 n'a pas besoin d'être exposé côté hôte pour que le backend accède à la base, seule la communication interne entre conteneurs est nécessaire
- côté navigateur en revanche, le frontend appelle l'API sur `http://localhost:8000` — `DATABASE_URL` reste réservée au backend, le frontend ne doit jamais y accéder directement

**NE JAMAIS versionner** `.env` et `.env.local` du dépôt — ajoutés au `.gitignore`. En revanche, un fichier `.env.example` (mêmes variables, valeurs vides ou factices) peut être versionné pour que les autres développeurs sachent quelles variables configurer.

Même règle pour `config/jwt/` (clés privée/publique JWT) : jamais versionnées, régénérées localement par chaque personne avec la passphrase partagée.

**Précédent ←** [[4 - Docker Compose]] · **Suite →** [[6 - Demarrer l'application]]