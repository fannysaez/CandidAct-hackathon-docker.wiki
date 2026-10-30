# 3 - Dockerfile Backend

Fichier `CandidAct-hackathon-backend/Dockerfile`, basé sur l'image `php:8.3-apache` :

- installe PHP, les extensions nécessaires (dont `pdo_mysql`), Composer et Symfony CLI
- ajoute **`CGIPassAuth On`** dans le bloc `<Directory>` de la config Apache
- `EXPOSE 8000`

### Pourquoi `CGIPassAuth On` ?

Sans cette ligne, Apache ne transmet pas l'en-tête HTTP `Authorization` à PHP. Résultat : le token JWT envoyé par le frontend n'est jamais lu par Symfony, même valide (erreur "JWT Token not found" sur toute route protégée). Voir [[8 - Bugs rencontrés]] pour le détail du bug.

Ajouter un `.dockerignore` à la racine du dépôt backend :

```
vendor
.git
.env
var/cache
```

**Précédent ←** [[2 - Dockerfile Frontend]] · **Suite →** [[4 - Docker Compose]]