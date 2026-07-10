_This project has been created as part of the 42 curriculum by drestrep._

# Description
This project builds a small Docker-based web stack with MariaDB, WordPress, and NGINX. Each service runs in its own container, uses a dedicated bridge network, stores data in Docker volumes, and keeps credentials in Docker secrets.

## Sources:
`srcs/docker-compose.yml`, the service Dockerfiles and scripts in `srcs/requirements/`, the `conf/` files, and the `secrets/` directory.

## Design choices:
One container per service, isolated networking, persistent volumes, and secrets instead of environment variables.

## Comparisons:

### Virtual Machines vs Docker
Virtual machines emulate a full operating system, so they need more resources and take longer to start. Docker shares the host kernel, which makes containers lighter and faster to deploy for this project.

### Secrets vs Environment Variables
Environment variables are simple, but they are easier to expose through logs or process inspection. Docker secrets keep sensitive values in files mounted only where needed, which is safer for database and admin credentials.

### Docker Network vs Host Network
A dedicated Docker network keeps the services isolated and lets them communicate through predictable service names like `mariadb` and `wordpress`. Host networking would remove that isolation and expose the containers more directly on the host.

### Docker Volumes vs Bind Mounts
Docker volumes are managed by Docker, which makes them a better fit for persistent application data that must survive container recreation. Bind mounts are more tied to the host filesystem and are usually better for local development than for a stable deployment.

<br>
<br>
<br>
<br>

# Instructions
## Requirements
Make sure Docker and Docker Compose are installed on your machine.

## Installation
Clone the repository and move into the project directory. The configuration files, Dockerfiles, and startup scripts are already provided in `srcs/`.

## Compilation and Execution
Run the default target to build the images and start the services:

```bash
make
```

Useful targets:

```bash
make build
make up
make down
make clean
make fclean
make re
```

The website is exposed through NGINX on port 443.

<br>
<br>
<br>
<br>

# Resources

Mainly, I used this tutorial:
https://dev.to/alejiri/docker-nginx-wordpress-mariadb-tutorial-inception42-1eok

For Docker documentation:
https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/
https://docs.docker.com/engine/network/
https://docs.docker.com/engine/storage/volumes/


Docker Compose:
https://docs.docker.com/compose/intro/compose-application-model/


NGINX:
https://nginx.org/en/docs/beginners_guide.html

WordPress:
https://www.turbopress.pro/blog/php-fpm-tuning-wordpress

*AI assistance was used to help develop the scripts.*