# 7 - Commandes utiles

Vérifier l'état des services :
```bash
docker compose ps
```

Consulter les logs :
```bash
docker compose logs -f backend   # ou frontend, db
```

### Base de données

```bash
docker compose exec db mysql -u root -p candidact
docker compose exec backend php bin/console doctrine:database:create --if-not-exists
docker compose exec backend php bin/console doctrine:migrations:migrate
docker compose exec backend php bin/console doctrine:fixtures:load   # ⚠️ purge la base, demande confirmation
```

### JWT

```bash
docker compose exec backend php bin/console lexik:jwt:generate-keypair             # première génération
docker compose exec backend php bin/console lexik:jwt:generate-keypair --overwrite # si erreur d'encodage après changement de passphrase
```

### Symfony

```bash
docker compose exec backend php bin/console make:entity
docker compose exec backend php bin/console cache:clear
```

### Arrêter les services

```bash
docker compose stop
```

**Précédent ←** [[6 - Demarrer l'application]] · **Suite →** [[8 - Bugs rencontres]]