# Artichaut Docker Compose


Configuration Docker Compose pour déployer l'application Artichaut (front, back, base de données).

## Structure des fichiers

| Fichier | Description |
|---------|-------------|
| `compose.yaml` | Configuration de base (services, networks, volumes) |
| `compose.local.yaml` | Override pour l'exécution locale (images depuis registry.gitlab.com) |
| `compose.ci.yaml` | Override pour le pipeline CI/CD (images depuis $CI_REGISTRY) |
| `compose.test.yaml` | Configuration pour les tests (BDD temporaire avec tmpfs) |
| `Dockerfile.test` | Image Docker pour exécuter les tests pytest |
| `sql/01-init.sql` | Script de création des tables (utilisé en test et prod) |
| `sql/02-input.sql` | Données de test (utilisé en test uniquement) |

## Pipeline CI/CD

Le pipeline exécute deux stages :

```
┌─────────────┐         ┌─────────────┐
│    TEST     │──OK────▶│   DEPLOY    │
│  (tmpfs)    │         │   (prod)    │
└─────────────┘         └─────────────┘
      │
    FAIL
      │
      ▼
    STOP
```

- **Test** : Lance une BDD temporaire (tmpfs), exécute les tests pytest
- **Deploy** : Déploie sur le serveur avec une BDD vide (tables uniquement)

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

## Tests

### Lancer les tests en local

```bash
docker compose -f compose.test.yaml up --abort-on-container-exit --exit-code-from tests
```

### Nettoyer après les tests

```bash
docker compose -f compose.test.yaml down -v
```

Les tests utilisent une BDD temporaire (tmpfs) qui est automatiquement supprimée à l'arrêt. Aucune donnée de test ne persiste.

### Structure des tests

```
test/
├── conftest.py           # Configuration pytest et fixtures
├── generators.py         # Générateurs de données fake
├── test_adress.py
├── test_booking.py
├── test_client_mysql_pytest.py
├── test_mysql.py
├── test_news.py
├── test_performance.py
├── test_promocode.py
├── test_room.py
├── test_room_type.py
├── test_service.py
├── test_service_booking.py
├── test_usecases.py
└── test_user.py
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
| `docker compose -f compose.test.yaml up --abort-on-container-exit` | Lancer les tests |
| `docker compose -f compose.test.yaml down -v` | Nettoyer après les tests |

## Données

- **Production** : Les données MySQL sont persistées dans un volume Docker nommé `mysql_data`. La BDD est initialisée avec les tables vides (`01-init.sql`).
- **Tests** : Les données sont stockées en RAM (tmpfs) et supprimées automatiquement.
