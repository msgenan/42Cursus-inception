# Inception

A WordPress site that runs in three Docker containers, each built from its own Dockerfile on plain Debian: NGINX, WordPress with PHP-FPM, and MariaDB. No ready-made application images are used.

A 42 project by [@msgenan](https://github.com/msgenan).

## What is in it

- **NGINX** is the only way in: port 443, TLS 1.2 and 1.3 only, with a certificate made on the first start
- **WordPress** installs and configures itself with WP-CLI, with an administrator and a second user
- **MariaDB** creates its database and user on the first start
- The site and the database are kept in volumes, so they survive a restart or a rebuild
- Passwords are Docker secrets, never environment variables and never in the repository

```
browser ── 443, TLS ──> nginx ── 9000 ──> wordpress ── 3306 ──> mariadb
                          └── site files ──┘                └── database files
```

## Run it

You need a Linux machine (Debian 12 was used) with Docker, the Compose plugin and `make`.

1. Clone the repository:

   ```sh
   git clone https://github.com/msgenan/42Cursus-inception.git
   cd 42Cursus-inception
   ```

2. Create the files that are kept out of git:

   | File | Content |
   |---|---|
   | `secrets/db_password.txt` | Password of the WordPress database user |
   | `secrets/db_root_password.txt` | MariaDB root password |
   | `secrets/credentials.txt` | `WP_ADMIN_PASSWORD=...` and `WP_USER_PASSWORD=...`, one per line |
   | `srcs/.env` | Domain, database name, user names and emails; there is an example in [DEV_DOC.md](DEV_DOC.md) |

3. Point the domain to the machine by adding `127.0.0.1 mugenan.42.fr` to `/etc/hosts`.

4. Run `make` and open `https://mugenan.42.fr`. The browser warns about the certificate because it is self-signed.

Data is stored in `/home/mugenan/data`, and your user must be able to create that folder. To use another one, change it in the `Makefile` and in `srcs/docker-compose.yml` before running `make`.

| Command | Effect |
|---|---|
| `make` | Build and start everything |
| `make stop` / `make start` | Pause and continue |
| `make down` | Remove the containers, keep the data |
| `make fclean` | Remove everything, including the data |

## How it works

- **First start and later starts.** Each container begins with a script that checks whether its data already exists. If not, it sets it up; then it starts the service as the container's main process, so Docker sees when it stops.
- **Order.** WordPress waits for MariaDB's health check, which asks over the network. The temporary server used during setup has no network, so it is never mistaken for a ready database.
- **Network.** The containers find each other by name on a private network. Only port 443 is open to the outside.

## Design choices

| Choice | Instead of | Why |
|---|---|---|
| Containers | A virtual machine per service | They share the host's kernel, so they are lighter and start faster |
| Docker secrets | Environment variables | Variables show up in `docker inspect` and can leak into logs; secrets are mounted as files under `/run/secrets` and do not show up there |
| A bridge network | The host network | The services stay isolated, and only the chosen port is published |
| Named volumes | Plain bind mounts | Docker manages them by name, while the data still sits in a known folder on the host |

## Code

```
srcs/docker-compose.yml              services, network, volumes, secrets
srcs/requirements/nginx              TLS and forwarding to PHP
srcs/requirements/wordpress          PHP-FPM and WP-CLI
srcs/requirements/mariadb            the database
USER_DOC.md                          using and checking the site
DEV_DOC.md                           setup, volumes, changing things
```

## Resources

The official documentation of [Docker](https://docs.docker.com/), [Compose](https://docs.docker.com/compose/), [WP-CLI](https://wp-cli.org/), [NGINX](https://nginx.org/en/docs/) and [MariaDB](https://mariadb.com/kb/en/documentation/).

AI (Claude) was used to explain Docker concepts, to review the Dockerfiles, scripts and Makefile, and to track down virtual machine networking problems. Every suggestion was tested and understood before it was committed.
