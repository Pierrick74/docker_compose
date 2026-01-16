# MySQL Docker Compose

Configuration Docker Compose pour déployer une base de données MySQL 8.0.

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

3. Démarrer le conteneur :
   ```bash
   docker compose up -d
   ```

## Connexion

### En local

```bash
mysql -h 127.0.0.1 -P 3307 -u app_user -p
```

Ou via Docker :
```bash
docker compose exec db mysql -u app_user -p
```

### En remote

```bash
mysql -h <IP_SERVEUR> -P 3307 -u app_user -p
```

## Commandes utiles

| Commande | Description |
|----------|-------------|
| `docker compose up -d` | Démarrer en arrière-plan |
| `docker compose down` | Arrêter (conserve les données) |
| `docker compose down -v` | Arrêter et supprimer les données |
| `docker compose logs db` | Voir les logs |
| `docker compose ps` | État du conteneur |
| `docker compose restart db` | Redémarrer |

## Données

Les données MySQL sont persistées dans un volume Docker nommé `mysql_data`.
