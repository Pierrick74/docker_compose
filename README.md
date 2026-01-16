# Artichaut Docker Compose

Configuration Docker Compose pour déployer l'application Artichaut (front, back, base de données).

## Structure des fichiers

| Fichier | Description |
|---------|-------------|
| `compose.yaml` | Configuration de base (services, networks, volumes) |
| `compose.local.yaml` | Override pour l'exécution locale (images depuis registry.gitlab.com) |
| `compose.ci.yaml` | Override pour le pipeline CI/CD (images depuis $CI_REGISTRY) |

## Prérequis

- Docker
- Docker Compose

## Installation

1. Copier le fichier d'environnement :
   ```bash
   cp .env.example .env
   ```

2. Modifier `.env` avec vos propres valeurs :
   ```env
   MYSQL_ROOT_PASSWORD=votre_mot_de_passe_root
   MYSQL_DATABASE=app_db
   MYSQL_USER=app_user
   MYSQL_PASSWORD=votre_mot_de_passe
   ```

3. Se connecter au registry GitLab :
   ```bash
   docker login registry.gitlab.com
   ```

## Démarrage

### En local

```bash
docker compose -f compose.yaml -f compose.local.yaml up -d
```

### En CI/CD (pipeline)

```bash
docker compose -f compose.yaml -f compose.ci.yaml up -d
```

## Services

| Service | Port local | Port CI | Description |
|---------|------------|---------|-------------|
| `front` | 3000 | 3000 | Frontend (Nginx) |
| `back` | 8080 | 8080 | Backend API |
| `db` | 3307 | 3306 | MySQL 8.0 |

## Connexion à la base de données

### En local

```bash
mysql -h 127.0.0.1 -P 3307 -u app_user -p
```

Ou via Docker :
```bash
docker compose -f compose.yaml -f compose.local.yaml exec db mysql -u app_user -p
```

### En remote (serveur CI)

```bash
mysql -h <IP_SERVEUR> -P 3306 -u app_user -p
```

## Commandes utiles

| Commande | Description |
|----------|-------------|
| `docker compose -f compose.yaml -f compose.local.yaml up -d` | Démarrer en local |
| `docker compose -f compose.yaml -f compose.local.yaml down` | Arrêter (conserve les données) |
| `docker compose -f compose.yaml -f compose.local.yaml down -v` | Arrêter et supprimer les données |
| `docker compose -f compose.yaml -f compose.local.yaml logs -f` | Voir les logs |
| `docker compose -f compose.yaml -f compose.local.yaml ps` | État des conteneurs |
| `docker compose -f compose.yaml -f compose.local.yaml pull` | Mettre à jour les images |

## Données

Les données MySQL sont persistées dans un volume Docker nommé `mysql_data`.
