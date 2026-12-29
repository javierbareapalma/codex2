# WordPress with Docker Compose

This Compose stack runs WordPress, Nginx, and MariaDB. Nginx publishes port `8080` and proxies requests to WordPress. WordPress connects to MariaDB over a private `database` network; Nginx and WordPress share a separate `web` network. Named volumes persist WordPress files and database data.

## Configure

Create a `.env` file in the project directory with strong passwords:

```dotenv
MYSQL_PASSWORD=replace-with-a-strong-password
MYSQL_ROOT_PASSWORD=replace-with-a-different-strong-password
```

`MYSQL_DATABASE` and `MYSQL_USER` are optional; both default to `wordpress`.

## Start

```sh
podman-compose up -d
  OR
docker compose up -d
```

Open [http://localhost:8080](http://localhost:8080) to complete the WordPress setup.


## Stop

```sh
podman-compose down 
  OR
docker compose down
```