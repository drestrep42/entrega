# Developer Documentation

## Environment Setup
Before running the project, make sure you have:

- Docker installed.
- Docker Compose available through the Docker CLI.
- A Linux user with permission to run Docker commands.

The main configuration files are:

- `srcs/.env` for project variables such as `DOMAIN_NAME`, `MYSQL_DATABASE`, and `WORDPRESS_SITE_TITLE`.
- `srcs/docker-compose.yml` for the service definitions, volumes, network, and secrets.
- The `secrets/` directory for credential files used by Docker secrets.
- The service-specific files in `srcs/requirements/*/conf/` and `srcs/requirements/*/tools/`.

The secrets files must exist before starting the stack:

- `db_root_password.txt`
- `db_user.txt`
- `db_password.txt`
- `wp_admin_user.txt`
- `wp_admin_password.txt`
- `wp_admin_email.txt`
- `wp_user.txt`
- `wp_user_password.txt`
- `wp_user_email.txt`

## Build and Launch
From the project root, use the Makefile targets:

```bash
make
```

This builds the images and starts the stack.

```bash
make build
make up
```

`make build` builds the images and prepares the persistent data directories. `make up` starts the containers in detached mode.

You can also run Compose directly:

```bash
docker compose -f srcs/docker-compose.yml build
docker compose -f srcs/docker-compose.yml up -d
```

## Container and Volume Management
Useful commands for development and maintenance:

```bash
make down
make clean
make fclean
make re
```

- `make down` stops and removes the containers.
- `make clean` stops the stack and removes unused Docker resources with `docker system prune -af`.
- `make fclean` removes the project volumes and the local data directory.
- `make re` performs a full cleanup and then rebuilds the project.

If you need to inspect the stack manually, these commands are useful:

```bash
docker ps
docker compose -f srcs/docker-compose.yml logs -f
docker volume ls
docker volume inspect mariadb_data
docker volume inspect wordpress_data
```

## Data Storage and Persistence
Project data is stored outside the containers so it survives restarts:

- MariaDB data is stored in the `mariadb_data` volume.
- WordPress files are stored in the `wordpress_data` volume.
- In this project, both volumes are created from bind-backed directories under `/home/$USER/data/`.

The Makefile creates these directories automatically:

- `/home/$USER/data/mariadb`
- `/home/$USER/data/wordpress`

Because the volumes are external, the database and WordPress files remain available even if the containers are stopped or recreated. Removing the volumes or the `/home/$USER/data/` directory will delete the persistent data.
