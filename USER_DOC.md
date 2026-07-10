# User Documentation

## Services Provided
This stack includes three services:

- MariaDB stores the WordPress database.
- WordPress provides the website and administration panel.
- NGINX exposes the site over HTTPS and acts as the reverse proxy.

<br>

## Start and Stop the Project
From the project root, use these commands:

```bash
make
```

This builds the images and starts the services.

```bash
make down
```

This stops and removes the running containers.

<br>

## Access the Website and Admin Panel
Open the configured domain over HTTPS in your browser. If you are testing locally, use the domain name set for the project, or `https://localhost` if that is how your system is configured.

The WordPress administration panel is available at:

```text
/wp-admin
```

<br>

## Credentials
The login and password values are stored in the `secrets/` directory as text files. The main files are:

- `secrets/db_root_password.txt`
- `secrets/db_user.txt`
- `secrets/db_password.txt`
- `secrets/wp_admin_user.txt`
- `secrets/wp_admin_password.txt`
- `secrets/wp_admin_email.txt`
- `secrets/wp_user.txt`
- `secrets/wp_user_password.txt`
- `secrets/wp_user_email.txt`

If you change any of these files, restart the stack so Docker loads the new values.

<br>

## Check That Services Are Running Correctly
Use the following commands to verify the stack:

```bash
docker ps
```

This shows whether the containers are running.

```bash
docker compose -f srcs/docker-compose.yml logs -f
```

This lets you inspect the service logs.

You can also open the website in a browser and confirm that the page loads without errors.
