# 6 - Démarrer l'application

## Premier lancement (ou après une dépendance/Dockerfile modifié)

```bash
git clone https://github.com/fannysaez/CandidAct-hackathon-docker
cd CandidAct-hackathon-docker
git clone https://github.com/fannysaez/CandidAct-hackathon-backend
git clone https://github.com/fannysaez/CandidAct-hackathon-frontend
```

Recréer `CandidAct-hackathon-backend/.env.local` (contenu partagé en dehors de Git — voir [[5 - Variables d'environnement]]), puis :

```bash
docker compose up -d --build
```

Docker Compose va :
1. Construire les images frontend et backend
2. Démarrer MariaDB et attendre qu'elle soit prête (`service_healthy`)
3. Exécuter les migrations Doctrine
4. Démarrer l'API et le frontend

Générer les clés JWT (une seule fois) :
```bash
docker compose exec backend php bin/console lexik:jwt:generate-keypair
```

## Au quotidien

Inutile de tout reconstruire à chaque session de travail :

```bash
docker compose start   # redémarre les conteneurs existants, en quelques secondes
docker compose stop    # arrête proprement, rien n'est supprimé (conteneurs/réseau/volumes conservés)
```

- Frontend → http://localhost:4200
- Backend → http://localhost:8000
- phpMyAdmin → http://localhost:5050

⚠️ `docker compose down` supprime les conteneurs et le réseau (les volumes sont conservés sauf `-v`) : à réserver aux cas où il faut vraiment repartir de zéro, pas pour une pause simple.

**Précédent ←** [[5 - Variables d'environnement]] · **Suite →** [[7 - Commandes utiles]]