# Technical Notes

## 1. Biggest Docker problem and how I solved it

**Problem:** `docker compose up --build -d` kept failing while Docker was downloading images from Docker Hub. The error changed between attempts:

- `lookup registry-1.docker.io: no such host` (Docker could not resolve Docker Hub)
- `connectex: A connection attempt failed ...` (timeout while loading the metadata of `php:8.3-apache`)
- `short read: expected 15434095 bytes but got 1912248: unexpected EOF` (the connection dropped in the middle of pulling `mysql:8.0`)

**Cause:** an unstable internet connection, not a mistake in my Dockerfile or Compose file. The same Dockerfile had already built successfully before.

**Solution:** I read the error messages carefully and recognized that they were network errors, not configuration errors. I retried the download until it completed. Docker keeps the layers that were already downloaded, so every retry resumes from where it stopped. After `mysql:8.0` was fully pulled, `docker compose up --build -d` worked and both containers started (the database became `healthy`).

**Lesson:** distinguish network errors from configuration errors, and pull large base images separately (`docker pull mysql:8.0`) when the connection is weak.

## 2. Other Docker problems solved by design

| Problem | Solution |
| --- | --- |
| `Class "mysqli" not found` in a plain PHP image | The Dockerfile installs the extension with `docker-php-ext-install mysqli` |
| The app cannot connect to `localhost` inside a container | `db.php` reads `DB_HOST` from environment variables and Compose sets it to `db`, the service name |
| PHP starts before MySQL is ready | A MySQL healthcheck plus `depends_on: condition: service_healthy` |
| Image upload fails because of file permissions | `chown www-data` on the `uploads` folder in the Dockerfile |
| Data lost when containers are recreated | Named volumes `db_data` and `uploads_data` |
| `init.sql` does not run again | It only runs when the database volume is empty; use `docker compose down -v` to re-initialize |

## 3. Most important Git/GitHub lesson

Decide what must never enter the repository **before** the first commit. User-uploaded images are runtime data, not source code, so I excluded them with `.gitignore` and kept the empty folder with a `.gitkeep` file. I checked the result with `git ls-files` before pushing. I also learned that small commits with clear prefixes (`feat:`, `docker:`, `docs:`, `chore:`) make the history easy to read and easy to review.

## 4. Known limitations and future improvements

- Uploaded files keep their original names and are not validated; they should be type- and size-checked and renamed randomly.
- Timestamps are shown in UTC because the container timezone is UTC.
- `view_news.php` expects a default image at `uploads/default.png` for articles without a picture.
- The default database passwords in `docker-compose.yml` are for local development only; use a `.env` file for any real deployment.

## 5. Multi-stage build: measured result (Bonus C)

I split the Dockerfile into a `builder` stage (compiles the `mysqli` extension) and a runtime stage (copies only the compiled extension). I measured the images with `docker images`:

| Image | Content size | Disk usage |
| --- | --- | --- |
| `single-stage` | 177 MB | 713 MB |
| `multi-stage` | 177 MB | 713 MB |

The size did not change. This application has no real build step (no Composer or npm packages), and both stages start from the same `php:8.3-apache` base image, so there is little build-only content to discard. The multi-stage structure is still useful as a pattern: when a project later needs build tools (for example Composer), they stay in the builder stage and never reach the final image.

## 6. Other problems and lessons

- The first `git push` of the CI workflow failed with `Could not resolve host: github.com`. It was a temporary network problem, the commit was safe locally, and a retry worked. This confirmed the lesson that network errors and configuration errors must be told apart.
- Opening a new terminal starts in the home folder, not in the project folder, so Git reported `not a git repository`. Always `cd` into the project first.
- Feature work was done on a separate branch and merged through a Pull Request, which keeps `main` stable.

- ---

# Assignment #3 – VPS Deployment Notes
## Challenges and solutions

1. **Choosing a VPS provider.** The recommended provider (Claw Cloud) is no longer offering VPS services, and AWS required a bank card for account verification, which I don't have. I used the iximiuz Labs Docker Playground instead: it's free, needs no card, and gives a real Linux VM with Git and Docker pre-installed.

2. **Limited session time.** The free plan gives about one hour per day and the environment is temporary. I prepared all commands beforehand and took screenshots right after each step.

3. **Lost connection after `docker compose up`.** The terminal printed "Connection closed by server" right after the build. I reconnected and ran `docker compose ps`; both containers were still `Up (healthy)`, so the deployment had succeeded.

4. **Public URL showed `upstream connect error`.** The app worked locally (`curl http://localhost:8080/health.php` returned 200 OK), so the problem was the port exposure settings. The port was exposed with Access = private and HTTPS = Yes, but Apache serves plain HTTP. Fix: set Access to public and HTTPS to No. After that the public URL opened the login page.

5. **`curl https://docker-01:8080` failed with "wrong version number".** I was using HTTPS against a plain HTTP service. Using `http://` fixed it.
