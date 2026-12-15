# NewsPulse-Portal

A PHP & MySQL news management system, fully containerized with Docker. Registered users can create categories and news articles, upload images, edit articles, soft-delete and restore them, and print their news list.

## Tech Stack
- PHP 8.3 (Apache) with the `mysqli` extension
- MySQL 8.0
- Bootstrap 5 and Font Awesome (loaded from CDN)
- Docker and Docker Compose
- Git and GitHub

## Features
- User registration, login and logout (passwords hashed with bcrypt)
- Create and list categories
- Create, edit, list and print news articles
- Image upload for articles
- Soft delete and restore of articles
- Dashboard with light/dark theme

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
- Git

## Run with Docker (quick start)

1. Clone the repository:
   ```bash
   git clone https://github.com/maramokasha/NewsPulse-Portal.git
   cd NewsPulse-Portal
   ```
2. Build and start the containers:
   ```bash
   docker compose up --build -d
   ```
3. Check that both services are running (the database should be `healthy`):
   ```bash
   docker compose ps
   ```
4. Open the application: **http://localhost:8080**

The first start downloads the base images, so it can take a few minutes.

## Stop and clean up

| Goal | Command |
| --- | --- |
| Stop the containers (keep data) | `docker compose stop` |
| Start them again | `docker compose start` |
| Remove containers and network (keep data) | `docker compose down` |
| Remove everything including the database and uploaded images | `docker compose down -v` |

## Configuration

| Item | Value |
| --- | --- |
| Application URL | http://localhost:8080 (host port 8080 maps to container port 80) |
| Database | MySQL 8.0, available only inside the Docker network (host name `db`) |
| Environment variables | `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`, `DB_ROOT_PASS` |

Default values work out of the box. To change them, copy `.env.example` to `.env` and edit it:
```bash
cp .env.example .env
```
To use another host port, change `"8080:80"` in `docker-compose.yml`.

Data persistence: the database is stored in the `db_data` volume and uploaded images in the `uploads_data` volume, so data survives container restarts.

The database schema in `db/init.sql` runs only the first time the database volume is created. To re-initialize it, run `docker compose down -v` and start again.

## How to test
1. Open http://localhost:8080 (it redirects to the login page).
2. Click **Register** and create a new account, then log in.
3. Add a category, then add a news article with an image.
4. Open **View News**: the article and its image appear.
5. Edit the article, delete it, then restore it from **Deleted News**.
6. Use the print page to print your news list.
7. Run `docker compose restart` and refresh: the data is still there.

## Project Structure
```text
NewsPulse-Portal/
|-- src/                  # PHP application source code
|   |-- categories/
|   |-- news/
|   |-- uploads/          # runtime uploads (not tracked by Git)
|   |-- dashboard.php, db.php, index.php
|   |-- login.php, logout.php, register.php
|-- db/init.sql           # database schema and sample data
|-- docs/
|   |-- screenshots/      # assignment screenshots
|   |-- notes.md          # technical notes
|-- Makefile
|-- .github/workflows/docker-ci.yml
|-- Dockerfile
|-- docker-compose.yml
|-- .dockerignore
|-- .gitignore
|-- .env.example
|-- README.md
```

## Bonus Features

| Bonus | Implementation |
| --- | --- |
| A. Docker Compose | `docker-compose.yml` runs the PHP/Apache web service and the MySQL database together, with named volumes and a database healthcheck. |
| B. CI | `.github/workflows/docker-ci.yml` builds the image, starts the stack, waits until it is healthy and calls the health endpoint on every push and pull request. |
| C. Multi-stage build | The `Dockerfile` has a `builder` stage that compiles the `mysqli` extension and a runtime stage that copies only the compiled extension. |
| D. Healthcheck | `src/health.php` checks the database connection; the `Dockerfile` `HEALTHCHECK` calls it every 30 seconds. |
| E. Makefile | `make build`, `make run`, `make stop`, `make restart`, `make down`, `make logs`, `make ps`, `make health`, `make clean`. |
| G. PR workflow | Bonus work was done on `feature/docker-bonuses` and merged into `main` through a Pull Request. |

### Useful commands
```bash
make run      # build and start the application
make health   # call http://localhost:8080/health.php
make stop     # stop the containers (data is kept)
make clean    # remove containers and volumes
```
The `make` command is optional; every target is a short alias for a `docker compose` command. On Windows, install it with `winget install ezwinports.make`.

### Health endpoint
`GET http://localhost:8080/health.php` returns `{"status":"ok","database":"up"}` with HTTP 200 when the application and the database are working, and HTTP 503 otherwise.
## Troubleshooting
- **Port 8080 is already in use:** change the host port in `docker-compose.yml`.
- **XAMPP is running:** stop Apache and MySQL in XAMPP to avoid port conflicts.
- **Image download fails with a network error:** run `docker pull mysql:8.0` again until it completes, then rerun `docker compose up --build -d`.

## Attribution
This is an original university coursework project by Maram Okasha. It was first developed as `assignment4/news_system` in the repository `maramokasha/NewsPulse-API` and is containerized and published here as a standalone project. No third-party open-source application code is included. Bootstrap and Font Awesome are loaded from public CDNs under their own licenses.

## Production URL

- **Live URL:** https://6b205d9abc65df0502a5bb2a-db96c7.node-eu-d241.iximiuz.com
- **Health check:** https://6b205d9abc65df0502a5bb2a-db96c7.node-eu-d241.iximiuz.com/health.php
- **Environment:** Ubuntu Linux VM on the iximiuz Labs Docker Playground (4 vCPU, ~10 GB RAM, Docker pre-installed). Note: this is a temporary cloud playground, so the URL is only valid while the session is running.

## Deploying on a VPS (Ubuntu)

### 1. Requirements
- An Ubuntu VPS with a public IP (or a cloud playground with port exposure)
- Port `8080` reachable from the internet (firewall / security group / port exposure)

### 2. Install Git and Docker
```bash
git --version || sudo apt-get update && sudo apt-get install -y git
docker --version || curl -fsSL https://get.docker.com | sudo sh
docker compose version
```

### 3. Clone the repository
```bash
git clone https://github.com/maramokasha/NewsPulse-Portal.git
cd NewsPulse-Portal
```

### 4. Create the `.env` file (random passwords, never committed)
```bash
umask 077
printf 'DB_NAME=news_system\nDB_USER=newspulse\nDB_PASS=%s\nDB_ROOT_PASS=%s\n' \
  "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env
```

### 5. Build and run the containers
```bash
docker compose up --build -d
docker compose ps
```
Both `newspulse-db` and `newspulse-web` should show `Up (healthy)`.

### 6. Verify
```bash
curl -i http://localhost:8080/health.php
# {"status":"ok","database":"up"}
```
Then open `http://<SERVER-IP>:8080` in a browser (or the exposed public URL). You should see the login page.


