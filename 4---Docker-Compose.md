# 4 - Docker Compose

Fichier `CandidAct-hackathon-docker/docker-compose.yml` (version simplifiée) :

```yaml
services:
  frontend:
    build:
      context: ./CandidAct-hackathon-frontend
    ports:
      - "4200:4200"
    depends_on:
      - backend

  backend:
    build:
      context: ./CandidAct-hackathon-backend
    ports:
      - "8000:80"
    environment:
      DATABASE_URL: ${DATABASE_URL}
    volumes:
      - ./CandidAct-hackathon-backend:/var/www/html
      - /var/www/html/vendor
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mariadb:11
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root -p$$MYSQL_ROOT_PASSWORD"]
      interval: 5s
      timeout: 5s
      retries: 20

  phpmyadmin:
    image: phpmyadmin
    ports:
      - "5050:80"
    environment:
      PMA_HOST: db

volumes:
  mysql_data:
```

### Comprendre les points importants

- `context: ./CandidAct-hackathon-backend` : indique à Docker où trouver le code et le Dockerfile de chaque service, même si `docker-compose.yml` se trouve dans un 3e dépôt
- `volumes` sur `backend` : sans eux, un fichier créé **dans** le conteneur (ex : une entité générée via `make:entity`) resterait invisible côté hôte/VS Code ; le volume anonyme sur `/vendor` évite que le dossier local (sans vendor) n'écrase celui déjà construit dans le conteneur
- `depends_on` + `condition: service_healthy` sur la base : évite que le backend démarre avant que MariaDB soit réellement prête à accepter des connexions

**Précédent ←** [[3 - Dockerfile Backend]] · **Suite →** [[5 - Variables d'environnement]]