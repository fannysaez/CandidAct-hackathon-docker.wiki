# 2 - Dockerfile Frontend

Fichier `CandidAct-hackathon-frontend/Dockerfile` :

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 4200
CMD ["npm", "start", "--", "--host", "0.0.0.0"]
```

- `WORKDIR` : définit le répertoire de travail dans l'image
- `COPY package*.json ./` puis `RUN npm ci` : installe les dépendances à partir du fichier de verrouillage, avant de copier le reste du code (pour profiter du cache Docker)
- `EXPOSE 4200` : documente le port utilisé par le serveur Angular
- `CMD` : démarre le serveur Angular en mode développement (`npm start`), avec `--host 0.0.0.0` pour le rendre accessible depuis l'extérieur du conteneur

Ajouter un `.dockerignore` à la racine du dépôt frontend :

```
node_modules
.git
```

**Précédent ←** [[1 - Architecture des dépôts]] · **Suite →** [[3 - Dockerfile Backend]]