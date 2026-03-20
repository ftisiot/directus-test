# Directus Docker Setup

A Docker Compose configuration for running [Directus](https://directus.io/) with PostgreSQL or MySQL as the database backend.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Quick Start

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd directus-test
   ```

2. Create your environment file:
   ```bash
   cp env.example .env
   ```

3. Generate a secure secret and update `.env`:
   ```bash
   openssl rand -base64 32
   ```
   Copy the output to the `SECRET` variable in `.env`.

4. Update the admin credentials in `.env`:
   ```
   ADMIN_EMAIL=your-email@example.com
   ADMIN_PASSWORD=your-secure-password
   ```

5. Start Directus:
   ```bash
   docker compose up -d
   ```

6. Access Directus at http://localhost:8055

## Configuration Options

### PostgreSQL (Default)

The default `docker-compose.yml` uses PostgreSQL 16:

```bash
docker compose up -d
```

### MySQL

To use MySQL 8 instead, use the alternative compose file:

```bash
docker compose -f docker-compose.mysql.yml up -d
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SECRET` | Secret key for signing tokens (required) | - |
| `DB_PASSWORD` | Database password | `directus` |
| `ADMIN_EMAIL` | Initial admin email | `admin@example.com` |
| `ADMIN_PASSWORD` | Initial admin password | `admin` |
| `PUBLIC_URL` | Public URL for Directus | `http://localhost:8055` |

## Services

| Service | Description | Port |
|---------|-------------|------|
| Directus | Headless CMS | 8055 |
| PostgreSQL/MySQL | Database | Internal |
| Redis | Cache | Internal |

## Directory Structure

```
.
├── Containerfile             # Custom Directus image
├── docker-compose.yml        # PostgreSQL configuration
├── docker-compose.mysql.yml  # MySQL configuration
├── env.example               # Environment template
├── uploads/                  # File uploads (persistent)
└── extensions/               # Directus extensions
```

## Customizing Directus

The `Containerfile` allows you to customize the Directus image:

```dockerfile
FROM directus/directus:11

# Add custom extensions
COPY ./custom-extensions /directus/extensions

# Install additional npm packages
RUN pnpm install some-package
```

Rebuild after changes:
```bash
docker compose build directus
docker compose up -d
```

## Common Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs
docker compose logs -f directus

# Restart Directus
docker compose restart directus

# Remove all data (including database)
docker compose down -v
```

## Production Considerations

Before deploying to production:

1. Use strong, unique values for `SECRET` and `DB_PASSWORD`
2. Change the default admin credentials
3. Set `PUBLIC_URL` to your actual domain
4. Consider adding a reverse proxy (nginx, Traefik) with SSL
5. Set up regular database backups
6. Review [Directus security documentation](https://directus.io/docs/configuration/security)

## Resources

- [Directus Documentation](https://directus.io/docs)
- [Directus GitHub](https://github.com/directus/directus)
- [Directus Docker Hub](https://hub.docker.com/r/directus/directus)
