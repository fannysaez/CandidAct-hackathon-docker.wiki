<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1 - Architecture des dépôts</h1>
<p>Candid'Act est composé de 3 dépôts GitHub distincts : un frontend Angular, une API Symfony, et un dépôt d'orchestration Docker qui réunit les deux.</p>
<pre><code>CandidAct-hackathon-docker/      # Dépôt Git 1 (orchestration)
├── docker-compose.yml
├── .gitignore
├── CandidAct-hackathon-backend/ # Dépôt Git 2
│   ├── Dockerfile
│   ├── .env
│   └── config/jwt/
└── CandidAct-hackathon-frontend/ # Dépôt Git 3
    ├── Dockerfile
    └── src/
</code></pre>
<p>Les dépôts frontend et backend sont clonés <strong>à l'intérieur</strong> du dépôt docker, mais chacun garde son propre <code>.git</code> — ce sont bien 3 dépôts indépendants, pas des sous-modules.</p>
<p>Le dépôt <code>CandidAct-hackathon-docker</code> ne contient pas de code source : il réunit et orchestre les deux applications. Dans <code>docker-compose.yml</code>, chaque service utilise un chemin relatif (<code>context: ./CandidAct-hackathon-backend</code>) vers son dépôt local plutôt qu'une image déjà publiée.</p>

Dépôt | Rôle | Techno | Port
-- | -- | -- | --
CandidAct-hackathon-docker | orchestration (ce dépôt) | Docker Compose | —
CandidAct-hackathon-frontend | interface utilisateur | Angular 19 | 4200
CandidAct-hackathon-backend | API | Symfony 7.4 / PHP 8.3 | 8000
— | base de données | MariaDB 11 | 3306
— | admin base de données | phpMyAdmin | 5050


<p><strong>Suite →</strong> [[2 - Dockerfile Frontend]]</p></body></html><!--EndFragment-->
</body>
</html>