# Week 6: Advanced Web Application Development Technologies

> 🇬🇷 [Ελληνική έκδοση](README.md)

In this lab, the `myapp` of Lab 5 goes into **containers**: we write a Dockerfile, pass settings through the environment, keep the data in a **volume**, and with **Docker Compose** we bring up, with one command, the application together with a real **MySQL** database.

## Setup

+ Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (on Linux, Docker Engine with the Compose plugin is enough). On **Windows**, WSL 2 is required; it is enabled during installation.
+ Check that it works:
  ```bash
  docker --version
  docker compose version
  docker run --rm hello-world
  ```
+ **Before the lab**, download the images we will need, so that the network does not get overloaded:
  ```bash
  docker pull python:3.13-slim
  docker pull mysql:8.4
  docker pull nginx:alpine
  docker pull redis:8-alpine
  ```
+ We continue in the `myapp/` folder of Lab 5, with the same venv. You need at least **Exercises 6 (SQLite) and 10 (Docker-ready)**. We run all commands from the `myapp/` folder.
+ The Python checks run from the venv, **outside** the container, in a second terminal.
+ If a port is taken (error `Ports are not available` or `port is already allocated`), change the first number: `-p 8001:8000`.
+ Want to stop everything at the end? `docker ps` to see what is running, and `docker stop <name>`.

---

## Exercise 1: The first containers

**Goal:** Get familiar with the basic commands, before building our own image.

**Requirements:**
1. Run a command in a container that is deleted right afterwards:
   ```bash
   docker run --rm python:3.13-slim python --version
   ```
   What Python version does it show? Is it the same as on your computer (`python --version`)?
2. Open an interactive Python inside a container: `docker run --rm -it python:3.13-slim python`. Run `import platform; print(platform.platform())`. Which operating system are you on? Why, even on macOS or Windows?
3. Start a web server in the background and open http://localhost:8080 in your browser (if 8080 is taken, use `-p 8081:80` and the corresponding URL):
   ```bash
   docker run -d -p 8080:80 --name web nginx:alpine
   ```
4. See what is running (`docker ps`) and its logs (`docker logs web`). Refresh the page: do new lines appear?
5. Change the page **inside** the container and refresh the browser:
   ```bash
   docker exec web sh -c "echo '<h1>Hello from the container</h1>' > /usr/share/nginx/html/index.html"
   ```
6. Stop and delete the container, and start a new one with the same `docker run` command. What does the page show now? Why?
7. Delete it: `docker rm -f web`. What is the difference between `docker stop` and `docker rm`?

**Check:**
```bash
docker ps -a     # the web container should no longer be listed
docker images    # the images remain, even though the containers are gone
```

---

## Exercise 2: A Dockerfile for `myapp`

**Goal:** An image with our application, running with Gunicorn and without root privileges.

**Requirements:**
1. Replace `requirements.txt`, so that it has **Gunicorn** instead of Waitress. Gunicorn does not run on Windows, but inside the container we are on Linux.
2. Create `.dockerignore`. What would happen without it, if the folder had a `.env` with secrets or your venv?
3. Create a `Dockerfile` (see the skeleton) with:
   - `python:3.13-slim` as the base image
   - `requirements.txt` and `pip install` **before** `COPY . .`
   - a user `appuser` (not root) and a `/data` folder owned by it
   - `APP_CONFIG=production` and `DATABASE_URL=sqlite:////data/app.db`
   - a `CMD` with Gunicorn, on `0.0.0.0:8000`, with 2 workers
4. Build the image:
   ```bash
   docker build -t myapp:1.0 .
   ```
5. Why does `"app:create_app()"` in `CMD` have parentheses? (Recall the Lab 4 exercise on Waitress and Gunicorn.)
6. Why do we **not** put `ENV SECRET_KEY=...` in the Dockerfile?

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```txt
# requirements.txt
Flask==3.1.3
gunicorn==26.2.0
```

```
# .dockerignore
__pycache__/
*.pyc
.git
.gitignore
.env
*.db
venv/
flask_lab/
.pytest_cache/
tests/
Dockerfile
.dockerignore
compose*.yaml
```

```dockerfile
# Dockerfile
FROM python:3.13-slim

ENV PYTHONUNBUFFERED=1
WORKDIR /app

# Dependencies first: this layer is rebuilt only when requirements.txt changes
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser && mkdir /data && chown appuser /data
USER appuser

ENV APP_CONFIG=production
ENV DATABASE_URL=sqlite:////data/app.db

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "--access-logfile", "-", "app:create_app()"]
```

</details>

**Check:**
```bash
docker images myapp
docker run --rm myapp:1.0 ls -a /app     # no tests/, venv, .env or *.db
docker run --rm myapp:1.0 id             # uid=1000(appuser)
docker history myapp:1.0                 # one line per layer
```

---

## Exercise 3: Running the application in a container

**Goal:** Settings from environment variables, logs as a stream, and commands inside the container. This is why we did Exercise 10 of Lab 5.

**Requirements:**
1. Run the image **without** `SECRET_KEY`. What happens? Where do you see the error?
   ```bash
   docker run --rm -p 8000:8000 myapp:1.0
   ```
2. Run it properly, in the background:
   ```bash
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t myapp:1.0
   ```
3. What does `/health` return? Initialise the database **inside** the container, and try again:
   ```bash
   docker exec myapp flask --app run init-db
   ```
4. Make a few requests and see the logs with `docker logs -f myapp` (`Ctrl+C` to exit: the container keeps running). Do you see the lines of the hook from Exercise 5 of Lab 5? What are the other lines?
5. Try `stop`/`start`: do the users exist after `docker stop myapp` and `docker start myapp`?
6. Delete the container (`docker rm -f myapp`) and start a new one with the command of step 2. What does `/health` return? Where were the data stored?
7. Open a shell inside the container (`docker exec -it myapp sh`) and run `whoami`, `ls -la /data`, `which curl`, `which ps`. What do you notice? Why would an image have few tools? Type `exit` to leave.

**Check:**
```python
import requests

BASE = 'http://127.0.0.1:8000'

r = requests.get(f'{BASE}/health', timeout=5)
print(r.status_code, r.json(), r.headers.get('Server'))   # 503 before init-db, 200 after

r = requests.post(f'{BASE}/api/v1/users', json={'username': 'alice', 'email': 'alice@example.com'}, timeout=5)
print(r.status_code, r.headers.get('Location'))           # 201 (after init-db)

print([u['username'] for u in requests.get(f'{BASE}/api/v1/users', timeout=5).json()])
```

---

## Exercise 4: Layers & Build Cache

**Goal:** Understand why the order of the instructions matters.

**Requirements:**
1. Build the image again with no changes: `docker build -t myapp:1.0 .` How long did it take? What does `CACHED` mean?
2. Change the message of `index()` in `app/main/routes.py`, and rebuild. Which steps were `CACHED` and which were not?
3. Does your container run the new message? What must you do for it to run?
4. In the Dockerfile, move `COPY . .` **before** `pip install`. Change the message again and rebuild **twice** (once for the new order and once after a small code change). What changes? Restore the correct order.
5. Add a line to `requirements.txt` (e.g. `requests`) and build. Which layers were rebuilt? Remove the line.

**Check:**
```bash
docker build -t myapp:1.0 . 2>&1 | grep -E "CACHED|COPY|RUN"
```
After a change to code **only**, `pip install` must be `CACHED`.

---

## Exercise 5: Volumes - Data that survive

**Goal:** Data must not be lost when we replace the container.

**Requirements:**
1. Stop and delete the old container (`docker rm -f myapp`).
2. Start it with a **named volume** on `/data`:
   ```bash
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t \
       -v myapp-data:/data myapp:1.0
   docker exec myapp flask --app run init-db
   ```
3. Create a user (see the Check). Delete the container and start a **new** one with the same `docker run` command (without `init-db`). Does the user exist?
4. Simulate an upgrade: change something in the code, build `myapp:1.1`, and run the new image on the **same** volume. This is why we separate code and data.
5. See the volume with `docker volume ls` and `docker volume inspect myapp-data`.
6. Why was `/data` created in the Dockerfile with `appuser` as its owner? (Think about which user runs Gunicorn.)
7. Clean up: `docker rm -f myapp`, then `docker volume rm myapp-data`. What would happen if you tried to delete the volume before the container?

**Check:**
```python
import requests

URL = 'http://127.0.0.1:8000/api/v1/users'

r = requests.post(URL, json={'username': 'keepme', 'email': 'keep@example.com'}, timeout=5)
print(r.status_code)     # 201 the first time, 409 after a new container: the user is still there
print([u['username'] for u in requests.get(URL, timeout=5).json()])
```

---

## Exercise 6: HEALTHCHECK & the 127.0.0.1 trap

**Goal:** Docker should know whether the application is healthy, and we should understand the container's network.

**Requirements:**
1. Add a `HEALTHCHECK` to the Dockerfile that calls `/health` (see the skeleton). `python:slim` has **no** `curl` (you saw this in Exercise 3), so the check uses Python.
2. Build and run it, **without** `init-db`, and watch the `STATUS` column of `docker ps` for about 40 seconds. What does it show? What does it show after `init-db`?
3. See the detailed state:
   ```bash
   docker inspect -f '{{json .State.Health}}' myapp
   ```
4. Does Docker do anything when a container becomes `unhealthy`? Who should react?
5. **The classic mistake:** run Gunicorn listening only on `127.0.0.1` inside the container:
   ```bash
   docker rm -f myapp
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t \
       myapp:1.0 gunicorn --bind 127.0.0.1:8000 "app:create_app()"
   curl -i http://localhost:8000/health
   ```
   What does `curl` answer? Why? Then try **inside** the container: does it work there?
   ```bash
   docker exec myapp python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/').read())"
   ```
6. In the `docker run` of step 5, what did the command after the image name do to the `CMD` of the Dockerfile?
7. Clean up: `docker rm -f myapp`.

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```dockerfile
# Dockerfile (after EXPOSE)
# python:slim has no curl, so the check uses Python itself
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"
```

</details>

**Check:**
```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
# myapp    Up 45 seconds (unhealthy)      before init-db
# myapp    Up 1 minute (healthy)          after init-db
```

---

## Exercise 7: From SQLite to MySQL

**Goal:** The application should work with whichever database `DATABASE_URL` declares, without the routes knowing which one it is.

**Requirements:**
1. Install the driver in your venv, and add it to `requirements.txt`:
   ```bash
   pip install PyMySQL cryptography
   ```
   (`cryptography` is required by the `caching_sha2_password` authentication method, the default of MySQL 8.4.)
2. Create `app/schema.mysql.sql`. How does it differ from `schema.sql`?
3. In `app/db.py`, add the `MySQLDatabase` class (see the skeleton). It has the `sqlite3` methods we use: `execute`, `executescript`, `commit`, `close`. `get_db()` chooses the database from the URI.
4. Adapt the routes:
   - `IntegrityError` and `DatabaseError` from `app.db`, instead of `sqlite3.*`
   - `SELECT COUNT(*) AS total ...` and `['total']`, instead of `[0]`. Why? Does it work on both?
5. All tests must pass **with no changes** (on SQLite):
   ```bash
   python -m pytest
   ```
6. Why is `sql.replace('?', '%s')` safe here, but would it be wrong if our SQL had text containing `?`?
7. Why do we convert `created_at` to a string? (Think about the JSON the API returns and the `shortdate` filter.)

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```txt
# requirements.txt
Flask==3.1.3
gunicorn==26.2.0
PyMySQL==1.2.3
cryptography==50.0.2
```

```sql
-- app/schema.mysql.sql
DROP TABLE IF EXISTS users;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (username, email) VALUES
    ('john', 'john@example.com'),
    ('jane', 'jane@example.com');
```

```python
# app/db.py
import sqlite3
from urllib.parse import urlparse
import click
import pymysql
from flask import current_app, g

DatabaseError = (sqlite3.Error, pymysql.MySQLError)
IntegrityError = (sqlite3.IntegrityError, pymysql.IntegrityError)

class MySQLDatabase:
    """Gives PyMySQL the small API of sqlite3 that our routes use."""

    def __init__(self, uri):
        url = urlparse(uri)
        self.connection = pymysql.connect(
            host=url.hostname,
            port=url.port or 3306,
            user=url.username,
            password=url.password,
            database=url.path.lstrip('/'),
            charset='utf8mb4',
            connect_timeout=3,
            cursorclass=pymysql.cursors.DictCursor,   # rows behave like dicts
            # created_at as a string, the same as SQLite
            conv={**pymysql.converters.conversions, pymysql.constants.FIELD_TYPE.TIMESTAMP: str},
        )

    def execute(self, sql, args=()):
        cursor = self.connection.cursor()
        cursor.execute(sql.replace('?', '%s'), args)
        return cursor

    def executescript(self, script):
        for statement in script.split(';'):
            if statement.strip():
                self.execute(statement)
        self.commit()

    def commit(self):
        self.connection.commit()

    def close(self):
        self.connection.close()

def is_mysql():
    return current_app.config['DATABASE_URI'].startswith('mysql://')

def get_db():
    if 'db' not in g:
        uri = current_app.config['DATABASE_URI']
        if is_mysql():
            g.db = MySQLDatabase(uri)
        else:
            g.db = sqlite3.connect(uri.removeprefix('sqlite:///'))
            g.db.row_factory = sqlite3.Row     # rows behave like dicts
    return g.db

def init_db():
    db = get_db()
    schema = 'schema.mysql.sql' if is_mysql() else 'schema.sql'
    with current_app.open_resource(schema) as f:
        db.executescript(f.read().decode('utf-8'))

# close_db, init_db_command and init_app stay as they were
```

```python
# app/api/routes.py
from app.db import IntegrityError, get_db     # instead of import sqlite3
# ... and everywhere: except IntegrityError:

    total = db.execute(f'SELECT COUNT(*) AS total FROM users {where}', args).fetchone()['total']
```

```python
# app/main/routes.py
from app.db import DatabaseError, get_db      # instead of import sqlite3
# ... and in health(): except DatabaseError:
```

</details>

**Check:**
```bash
python -m pytest
docker build -t myapp:1.0 .     # the new requirements are installed: the pip layer is rebuilt
```
We will try MySQL in the next exercise.

---

## Exercise 8: Docker Compose - Web + MySQL

**Goal:** The whole stack with one command.

**Requirements:**
1. Create `.env.example` (for Git) and copy it to `.env` (with your own values). Make sure `.env` is in `.gitignore`.
2. Create `compose.yaml` (see the skeleton) with the services:
   - `web`: `build: .`, port `8000`, and `DATABASE_URL` with host **`db`**
   - `db`: `mysql:8.4`, **without** `ports`, with a named volume and a healthcheck
3. Start them, and wait until they are healthy:
   ```bash
   docker compose up -d --wait
   ```
   (The first start of MySQL takes a few seconds.) See `docker compose ps` and `docker compose logs db`.
4. Where did the users `john` and `jane` come from, without running `init-db`?
5. Run the checks. Then open a MySQL shell and see the data:
   ```bash
   docker compose exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SELECT * FROM users"'
   ```
6. Which of the two keeps the data? Try them in order, looking at the users each time:
   - `docker compose down` then `docker compose up -d --wait`
   - `docker compose down -v` then `docker compose up -d --wait`
7. Why does `db` have no `ports:`? How does `web` reach it then? Try from your computer:
   ```bash
   python -c "import socket; s = socket.create_connection(('127.0.0.1', 3306), timeout=2); print('open')"
   ```
8. What does `condition: service_healthy` do? What does `$$` mean in the healthcheck? Run `docker compose config` to see the result with the values from `.env`.

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```bash
# .env.example
SECRET_KEY=change-me
MYSQL_ROOT_PASSWORD=change-me-too
MYSQL_DATABASE=flaskdb
MYSQL_USER=flaskuser
MYSQL_PASSWORD=change-me-as-well
LOG_LEVEL=INFO
```

```yaml
# compose.yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      APP_CONFIG: production
      SECRET_KEY: ${SECRET_KEY:?Set SECRET_KEY in .env}
      LOG_LEVEL: ${LOG_LEVEL:-INFO}
      DATABASE_URL: mysql://${MYSQL_USER}:${MYSQL_PASSWORD}@db:3306/${MYSQL_DATABASE}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
      - ./app/schema.mysql.sql:/docker-entrypoint-initdb.d/schema.sql:ro
    healthcheck:
      # 127.0.0.1, not localhost: during initialisation MySQL listens only on its socket
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u$$MYSQL_USER -p$$MYSQL_PASSWORD --silent"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 20s
    restart: unless-stopped

volumes:
  db_data:
```

</details>

**Check:** `fetch_all_pages()` comes **unchanged** from Lab 3: the same API, now on MySQL.
```python
import requests

BASE = 'http://127.0.0.1:8000/api/v1'

print(requests.get('http://127.0.0.1:8000/health', timeout=5).json())

r = requests.post(f'{BASE}/users', json={'username': 'alice', 'email': 'alice@example.com'}, timeout=5)
print(r.status_code, r.headers.get('Location'), r.json())           # 201
r = requests.post(f'{BASE}/users', json={'username': 'alice', 'email': 'alice@example.com'}, timeout=5)
print(r.status_code)                                                # 409, from the UNIQUE of MySQL

r = requests.patch(f'{BASE}/users/1', json={'email': 'Γιάννης@example.com'}, timeout=5)
print(r.status_code, r.json()['email'])                             # Greek text survives the database

for i in range(1, 11):
    requests.post(f'{BASE}/users', json={'username': f'student{i}', 'email': f'student{i}@ionio.gr'}, timeout=5)

def fetch_all_pages(url, params=None, max_pages=5):
    items = []
    pages = 0

    while url and pages < max_pages:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()

        items.extend(response.json())
        pages += 1
        print(f"Page {pages}: {response.url}")

        url = response.links.get('next', {}).get('url')
        params = None

    return items

print(f"Total users: {len(fetch_all_pages(f'{BASE}/users', params={'per_page': 4}))}")

r = requests.post(f'{BASE}/users', json={'username': "x'); DROP TABLE users; --", 'email': 'evil@example.com'}, timeout=5)
print(r.status_code, requests.get(f'{BASE}/users', timeout=5).headers['X-Total-Count'])   # the table is still there
```

---

## Exercise 9: Development with Compose

**Goal:** Change code without a rebuild, with the same MySQL database.

**Requirements:**
1. `DevelopmentConfig` must read `DATABASE_URL`, like `ProductionConfig` (see the skeleton).
2. Create `compose.dev.yaml` (see the skeleton) and start with **both** files:
   ```bash
   docker compose down
   docker compose -f compose.yaml -f compose.dev.yaml up -d --build --wait
   docker compose -f compose.yaml -f compose.dev.yaml logs -f web
   ```
3. Change the message of `index()` and save. What do the logs show? Was there a rebuild? What made the reload possible?
4. In `compose.dev.yaml`, why is the port `127.0.0.1:8000:8000`, while we give Flask `--host 0.0.0.0`? What does each one protect? (Recall the debugger, in Lab 4.)
5. What does `!override` do? What would happen without it?
6. Go back to production: `docker compose -f compose.yaml -f compose.dev.yaml down` and `docker compose up -d --build --wait`. Does the container use the bind mount now? Where is the code that runs?

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```python
# config.py
class DevelopmentConfig(Config):
    DEBUG = True
    DATABASE_URI = os.environ.get('DATABASE_URL') or 'sqlite:///dev.db'
```

```yaml
# compose.dev.yaml
services:
  web:
    command: flask --app run run --debug --host 0.0.0.0 --port 8000
    environment:
      APP_CONFIG: development
    volumes:
      - .:/app
    ports: !override
      - "127.0.0.1:8000:8000"
```

</details>

**Check:**
```bash
docker compose -f compose.yaml -f compose.dev.yaml ps --format "table {{.Service}}\t{{.Ports}}"
# web   127.0.0.1:8000->8000/tcp
curl http://127.0.0.1:8000/     # your new message, with no rebuild
docker compose -f compose.yaml -f compose.dev.yaml logs web | grep -E "Debug mode|Detected change"
```

---

## Exercise 10: Breaking things on purpose

**Goal:** Recognise common errors from their symptoms. The first step is almost always **`docker compose logs`**.

**Requirements:** For each scenario, starting with `docker compose up -d --wait`: (a) predict what will happen, (b) try it, (c) find the relevant message in the logs, (d) undo the change.

1. **The database stops.** `docker compose stop db`. What do `/health` and `/api/v1/users` return? Why do they differ? Then `docker compose start db`. Does `web` need a restart?
2. **`localhost` instead of `db`.** Change the host in `DATABASE_URL` to `localhost` and run `docker compose up -d`. What does `/health` show? Why is `localhost` not MySQL here?
3. **`.env` is missing.** Rename it to `.env.bak` and run `docker compose config`. What does `${SECRET_KEY:?...}` do? What would happen with plain `${SECRET_KEY}`?
4. **The schema changes.** Add a third user to `app/schema.mysql.sql`. Run `docker compose down` and `docker compose up -d --wait`. Does it appear? And with `docker compose down -v`? Why? (Careful: `-v` deletes all the data.)
5. **We forgot `--build`.** Change the message of `index()` and run `docker compose up -d`. Did the response change? And with `docker compose up -d --build`?
6. **The port is taken.** While Compose is running, run `docker run --rm -p 8000:80 nginx:alpine`. What error do you get?

**Check:** At the end, your stack must be healthy again:
```bash
docker compose up -d --build --wait
docker compose ps
curl http://127.0.0.1:8000/health
```

---

## Bonus A: Reverse Proxy & Scaling

**Goal:** Three copies of `web` behind an nginx. This also answers the Lab 5 question about `request.remote_addr`.

**Requirements:**
1. Create `nginx/default.conf` and add an `nginx` service to `compose.yaml`. Remove `ports:` from `web`. Why?
2. `TRUSTED_PROXIES` in the config from an environment variable (default `0`), and `ProxyFix` in `create_app()` only when it is greater than 0. Why not always? (Think about what a client can send in `X-Forwarded-For`.)
3. Add `request.remote_addr` to the log of Exercise 5 of Lab 5.
4. Start with three copies:
   ```bash
   docker compose up -d --build --wait --scale web=3
   ```
5. Make many requests, and see in `docker compose logs web` which copy answered. Do you see all three?
6. When sending `X-Forwarded-For: 6.6.6.6`, which IP is logged? Does the URL in the `Link` header have the right port (`8081`)? What would happen without `proxy_set_header Host`?

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```nginx
# nginx/default.conf
server {
    listen 80;

    location / {
        proxy_pass http://web:8000;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```yaml
# compose.yaml (a new service; remove "ports" from web and add TRUSTED_PROXIES: "1" to its environment)
  nginx:
    image: nginx:alpine
    ports:
      - "8081:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      web:
        condition: service_healthy
    restart: unless-stopped
```

```python
# config.py (in class Config)
    TRUSTED_PROXIES = int(os.environ.get('TRUSTED_PROXIES', 0))
```

```python
# app/__init__.py (inside create_app)
    if app.config['TRUSTED_PROXIES']:
        from werkzeug.middleware.proxy_fix import ProxyFix
        n = app.config['TRUSTED_PROXIES']
        app.wsgi_app = ProxyFix(app.wsgi_app, x_for=n, x_proto=n, x_host=n)
```

</details>

**Check:**
```bash
for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8081/; done
docker compose logs web | grep "GET / " | cut -d' ' -f1 | sort | uniq -c
curl -si -H "X-Forwarded-For: 6.6.6.6" "http://localhost:8081/api/v1/users?per_page=1" | grep -i "^link"
```

---

## Bonus B: Rate Limiting with Redis

**Goal:** Bonus B of Lab 5 kept the requests in an in-memory `deque`. With many workers and containers, each process has its own counter. With **Redis**, the counter is shared.

**Requirements:**
1. With the code of Lab 5, 2 workers and 3 containers: how many requests per minute would really pass, with a limit of 10?
2. Add a `redis` service to `compose.yaml` and `redis` to `requirements.txt`.
3. Write (or change) `app/ratelimit.py` with a **fixed window**: `INCR` a key per IP, with an `EXPIRE` of 60 seconds on the first request.
4. **Call `register_rate_limit(app)` after `register_hooks(app)`.** Try it the other way round too. Why do you get a `500` instead of a `429`? (Hint: what happens to `g.start_time` when a `before_request` calls `abort`?)
5. If Redis does not respond, the application must continue with no limit and with a warning in the logs. We call this **fail open**. When would fail closed be preferable?
6. Why is `INCR` safe without a `threading.Lock`, even from many containers?

**Code skeleton:**
<details>
<summary><b>Code</b></summary>

```yaml
# compose.yaml (a new service; add to the environment of web: REDIS_URL: redis://redis:6379/0)
  redis:
    image: redis:8-alpine
    restart: unless-stopped
```

```txt
# requirements.txt
redis==8.1.0
```

```python
# config.py (in class Config)
    REDIS_URL = os.environ.get('REDIS_URL')
    RATE_LIMIT = int(os.environ.get('RATE_LIMIT', 10))
```

```python
# app/ratelimit.py
import redis
from flask import abort, current_app, request

WINDOW = 60     # seconds

def register_rate_limit(app):
    if not app.config['REDIS_URL']:
        return
    client = redis.Redis.from_url(app.config['REDIS_URL'], socket_timeout=1)

    @app.before_request
    def rate_limit():
        if request.path == '/health':
            return
        key = f'rate:{request.remote_addr}'
        try:
            count = client.incr(key)          # atomic, shared by all workers and containers
            if count == 1:
                client.expire(key, WINDOW)
            ttl = client.ttl(key)
        except redis.RedisError:
            # TODO: log a warning and return (fail open)
            pass
        # TODO: if count > current_app.config['RATE_LIMIT']:
        #           abort(429, description='Too many requests', retry_after=max(ttl, 1))
```

```python
# app/__init__.py (inside create_app)
    from app.hooks import register_hooks
    register_hooks(app)

    # After register_hooks: an abort() here skips any before_request registered later
    from app.ratelimit import register_rate_limit
    register_rate_limit(app)
```

</details>

**Check:** (The port is `8081` if you did Bonus A, otherwise `8000`.)
```bash
docker compose up -d --build --wait
for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code} " http://localhost:8081/api/v1/users; done; echo
curl -si http://localhost:8081/api/v1/users | grep -iE "^HTTP|^retry-after"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/health    # 200: /health is not limited
docker compose stop redis
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/          # 200: fail open
docker compose start redis
```
