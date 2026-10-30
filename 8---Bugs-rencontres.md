<html>
<body>
<!--StartFragment--><html><head></head><body><h1>8 - Bugs rencontrés</h1>

Bug | Cause | Solution
-- | -- | --
JWT Token not found sur une route protégée malgré un token valide | Apache (php:8.3-apache) ne transmet pas l'en-tête Authorization à PHP | CGIPassAuth On dans le <Directory> du Dockerfile backend — voir [[3 - Dockerfile Backend]]
Fichiers créés dans le conteneur invisibles côté VS Code | Service backend sans volume monté | Ajouter ./CandidAct-hackathon-backend:/var/www/html + volume anonyme sur /vendor — voir [[4 - Docker Compose]]
FormatException Symfony Dotenv au build | Commentaire resté collé à une ligne active dans .env | Toujours séparer chaque variable/commentaire sur sa propre ligne
Erreur d'encodage JWT (private key/passphrase) | Clés .pem générées avec une passphrase différente du .env restauré | lexik:jwt:generate-keypair --overwrite
certificate not yet valid au démarrage de MariaDB (WSL2) | Désynchronisation de l'horloge de la VM WSL2 | wsl --shutdown (depuis PowerShell) puis docker compose down -v + up -d --build
Conflits de ports en clonant le projet | Port déjà utilisé par un autre projet local | Fichier docker-compose.override.yml non versionné, pour remapper les ports côté hôte sans toucher au docker-compose.yml partagé


<p><strong>Précédent ←</strong> [[7 - Commandes utiles]] · <strong>Suite →</strong> [[9 - Securite]]</p></body></html><!--EndFragment-->
</body>
</html>