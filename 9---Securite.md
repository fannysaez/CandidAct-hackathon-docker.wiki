# 9 - Sécurité

- `.env`, `.env.local` et `config/jwt/` ne sont **jamais versionnés** (`.gitignore`) — à recréer/régénérer localement par chaque personne qui clone le projet
- leur contenu est partagé en dehors de Git (Discord), jamais commité
- avant tout `git push`, vérifier avec `git status` qu'aucun de ces fichiers n'apparaît dans les fichiers à committer
- protection de branche recommandée sur `main` (interdiction des force-push) pour éviter d'écraser le travail des autres membres de l'équipe

**Précédent ←** [[8 - Bugs rencontres]] · **Retour au** [[Sommaire]]