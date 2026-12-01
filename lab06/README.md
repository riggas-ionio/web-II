# Εβδομάδα 6: Προχωρημένες Τεχνολογίες Ανάπτυξης Εφαρμογών Διαδικτύου

> 🇬🇧 [English version](README.en.md)

Σε αυτό το εργαστήριο το `myapp` του Εργαστηρίου 5 μπαίνει σε **containers**: γράφουμε Dockerfile, περνάμε τις ρυθμίσεις από το environment, κρατάμε τα δεδομένα σε **volume**, και με **Docker Compose** σηκώνουμε με μία εντολή την εφαρμογή μαζί με μια πραγματική βάση **MySQL**.

## Προετοιμασία

+ Εγκαταστήστε το [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (σε Linux αρκεί το Docker Engine με το Compose plugin). Σε **Windows** απαιτείται το WSL 2, που ενεργοποιείται κατά την εγκατάσταση.
+ Ελέγξτε ότι δουλεύει:
  ```bash
  docker --version
  docker compose version
  docker run --rm hello-world
  ```
+ **Πριν το εργαστήριο**, κατεβάστε τα images που θα χρειαστούμε, για να μη φορτωθεί το δίκτυο:
  ```bash
  docker pull python:3.13-slim
  docker pull mysql:8.4
  docker pull nginx:alpine
  docker pull redis:8-alpine
  ```
+ Συνεχίζουμε στον φάκελο `myapp/` του Εργαστηρίου 5, με το ίδιο venv. Χρειάζονται τουλάχιστον οι **Ασκήσεις 6 (SQLite) και 10 (Έτοιμο για Docker)**. Τρέχουμε όλες τις εντολές από τον φάκελο `myapp/`.
+ Οι έλεγχοι με Python τρέχουν από το venv, **εκτός** container, σε δεύτερο τερματικό.
+ Αν ένα port είναι πιασμένο (σφάλμα `Ports are not available` ή `port is already allocated`), αλλάξτε το πρώτο νούμερο: `-p 8001:8000`.
+ Θέλετε να σταματήσετε τα πάντα στο τέλος; `docker ps` για να δείτε τι τρέχει, και `docker stop <name>`.

---

## Άσκηση 1: Τα πρώτα containers

**Στόχος:** Εξοικείωση με τις βασικές εντολές, πριν φτιάξουμε δικό μας image.

**Απαιτήσεις:**
1. Τρέξτε μια εντολή σε container που διαγράφεται αμέσως μετά:
   ```bash
   docker run --rm python:3.13-slim python --version
   ```
   Τι έκδοση Python δείχνει; Είναι ίδια με αυτή του υπολογιστή σας (`python --version`);
2. Ανοίξτε ένα διαδραστικό Python μέσα σε container: `docker run --rm -it python:3.13-slim python`. Τρέξτε `import platform; print(platform.platform())`. Σε ποιο λειτουργικό βρίσκεστε; Γιατί, ακόμη και σε macOS ή Windows;
3. Ξεκινήστε έναν web server στο background και ανοίξτε το http://localhost:8080 στον browser (αν το 8080 είναι πιασμένο, χρησιμοποιήστε `-p 8081:80` και το αντίστοιχο URL):
   ```bash
   docker run -d -p 8080:80 --name web nginx:alpine
   ```
4. Δείτε τι τρέχει (`docker ps`) και τα logs του (`docker logs web`). Ανανεώστε τη σελίδα: εμφανίζονται νέες γραμμές;
5. Αλλάξτε τη σελίδα **μέσα** στο container και ανανεώστε τον browser:
   ```bash
   docker exec web sh -c "echo '<h1>Hello from the container</h1>' > /usr/share/nginx/html/index.html"
   ```
6. Σταματήστε και διαγράψτε το container, και ξεκινήστε ένα νέο με την ίδια εντολή `docker run`. Τι δείχνει τώρα η σελίδα; Γιατί;
7. Διαγράψτε το: `docker rm -f web`. Ποια η διαφορά ανάμεσα στο `docker stop` και στο `docker rm`;

**Έλεγχος:**
```bash
docker ps -a     # the web container should no longer be listed
docker images    # the images remain, even though the containers are gone
```

---

## Άσκηση 2: Dockerfile για το `myapp`

**Στόχος:** Ένα image με την εφαρμογή μας, που τρέχει με Gunicorn και χωρίς δικαιώματα root.

**Απαιτήσεις:**
1. Αντικαταστήστε το `requirements.txt`, ώστε να έχει **Gunicorn** αντί για Waitress. Ο Gunicorn δεν τρέχει σε Windows, αλλά μέσα στο container είμαστε σε Linux.
2. Δημιουργήστε `.dockerignore`. Τι θα γινόταν χωρίς αυτό, αν ο φάκελος είχε ένα `.env` με μυστικά ή το venv σας;
3. Δημιουργήστε `Dockerfile` (βλ. σκελετό) με:
   - `python:3.13-slim` ως base image
   - `requirements.txt` και `pip install` **πριν** το `COPY . .`
   - χρήστη `appuser` (όχι root) και φάκελο `/data` που του ανήκει
   - `APP_CONFIG=production` και `DATABASE_URL=sqlite:////data/app.db`
   - `CMD` με Gunicorn, σε `0.0.0.0:8000`, με 2 workers
4. Χτίστε το image:
   ```bash
   docker build -t myapp:1.0 .
   ```
5. Γιατί στο `CMD` το `"app:create_app()"` έχει παρενθέσεις; (Θυμηθείτε την Άσκηση του Εργαστηρίου 4 για Waitress και Gunicorn.)
6. Γιατί **δεν** βάζουμε `ENV SECRET_KEY=...` στο Dockerfile;

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:**
```bash
docker images myapp
docker run --rm myapp:1.0 ls -a /app     # no tests/, venv, .env or *.db
docker run --rm myapp:1.0 id             # uid=1000(appuser)
docker history myapp:1.0                 # one line per layer
```

---

## Άσκηση 3: Τρέχουμε την εφαρμογή σε container

**Στόχος:** Ρυθμίσεις από environment variables, logs σε stream και εντολές μέσα στο container. Εδώ φαίνεται γιατί έγινε η Άσκηση 10 του Εργαστηρίου 5.

**Απαιτήσεις:**
1. Τρέξτε το image **χωρίς** `SECRET_KEY`. Τι γίνεται; Πού βλέπετε το σφάλμα;
   ```bash
   docker run --rm -p 8000:8000 myapp:1.0
   ```
2. Τρέξτε το σωστά, στο background:
   ```bash
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t myapp:1.0
   ```
3. Τι επιστρέφει το `/health`; Αρχικοποιήστε τη βάση **μέσα** στο container, και ξαναδοκιμάστε:
   ```bash
   docker exec myapp flask --app run init-db
   ```
4. Κάντε μερικά requests και δείτε τα logs με `docker logs -f myapp` (`Ctrl+C` για έξοδο: το container συνεχίζει). Βλέπετε τις γραμμές του hook της Άσκησης 5 του Εργ. 5; Τι είναι οι υπόλοιπες γραμμές;
5. Τρέξτε τα βήματα `stop`/`start`: υπάρχουν οι χρήστες μετά από `docker stop myapp` και `docker start myapp`;
6. Διαγράψτε το container (`docker rm -f myapp`) και ξεκινήστε ένα νέο με την εντολή του βήματος 2. Τι επιστρέφει το `/health`; Πού είχαν αποθηκευτεί τα δεδομένα;
7. Ανοίξτε ένα shell μέσα στο container (`docker exec -it myapp sh`) και τρέξτε `whoami`, `ls -la /data`, `which curl`, `which ps`. Τι παρατηρείτε; Γιατί ένα image να έχει λίγα εργαλεία; Γράψτε `exit` για να βγείτε.

**Έλεγχος:**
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

## Άσκηση 4: Layers & Build Cache

**Στόχος:** Να καταλάβουμε γιατί έχει σημασία η σειρά των οδηγιών.

**Απαιτήσεις:**
1. Χτίστε ξανά το image χωρίς καμία αλλαγή: `docker build -t myapp:1.0 .` Πόση ώρα πήρε; Τι σημαίνει το `CACHED`;
2. Αλλάξτε το μήνυμα του `index()` στο `app/main/routes.py`, και ξαναχτίστε το. Ποια βήματα έγιναν `CACHED` και ποια όχι;
3. Τρέχει το container σας το νέο μήνυμα; Τι πρέπει να κάνετε για να τρέξει;
4. Στο Dockerfile, μετακινήστε το `COPY . .` **πριν** το `pip install`. Αλλάξτε ξανά το μήνυμα και ξαναχτίστε **δύο φορές** (μία για τη νέα σειρά και μία μετά από μια μικρή αλλαγή κώδικα). Τι αλλάζει; Επαναφέρετε τη σωστή σειρά.
5. Προσθέστε μια γραμμή στο `requirements.txt` (π.χ. `requests`) και χτίστε. Ποια layers ξαναχτίστηκαν; Αφαιρέστε τη γραμμή.

**Έλεγχος:**
```bash
docker build -t myapp:1.0 . 2>&1 | grep -E "CACHED|COPY|RUN"
```
Μετά από αλλαγή **μόνο** κώδικα, το `pip install` πρέπει να είναι `CACHED`.

---

## Άσκηση 5: Volumes - Δεδομένα που επιβιώνουν

**Στόχος:** Τα δεδομένα να μη χάνονται όταν αντικαθιστούμε το container.

**Απαιτήσεις:**
1. Σταματήστε και διαγράψτε το παλιό container (`docker rm -f myapp`).
2. Ξεκινήστε το με **named volume** στο `/data`:
   ```bash
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t \
       -v myapp-data:/data myapp:1.0
   docker exec myapp flask --app run init-db
   ```
3. Δημιουργήστε έναν χρήστη (βλ. Έλεγχο). Διαγράψτε το container και ξεκινήστε **νέο** με την ίδια εντολή `docker run` (χωρίς `init-db`). Υπάρχει ο χρήστης;
4. Προσομοιώστε μια αναβάθμιση: αλλάξτε κάτι στον κώδικα, χτίστε `myapp:1.1`, και τρέξτε το νέο image στο **ίδιο** volume. Αυτός είναι ο λόγος που χωρίζουμε κώδικα και δεδομένα.
5. Δείτε το volume με `docker volume ls` και `docker volume inspect myapp-data`.
6. Γιατί το `/data` δημιουργήθηκε στο Dockerfile με ιδιοκτήτη τον `appuser`; (Σκεφτείτε ποιος χρήστης τρέχει τον Gunicorn.)
7. Καθαρίστε: `docker rm -f myapp`, και μετά `docker volume rm myapp-data`. Τι θα συνέβαινε αν προσπαθούσατε να διαγράψετε το volume πριν το container;

**Έλεγχος:**
```python
import requests

URL = 'http://127.0.0.1:8000/api/v1/users'

r = requests.post(URL, json={'username': 'keepme', 'email': 'keep@example.com'}, timeout=5)
print(r.status_code)     # 201 the first time, 409 after a new container: the user is still there
print([u['username'] for u in requests.get(URL, timeout=5).json()])
```

---

## Άσκηση 6: HEALTHCHECK & η παγίδα του 127.0.0.1

**Στόχος:** Το Docker να γνωρίζει αν η εφαρμογή είναι υγιής, και να καταλάβουμε το δίκτυο του container.

**Απαιτήσεις:**
1. Προσθέστε `HEALTHCHECK` στο Dockerfile που καλεί το `/health` (βλ. σκελετό). Το `python:slim` **δεν** έχει `curl` (το είδατε στην Άσκηση 3), οπότε ο έλεγχος γίνεται με Python.
2. Χτίστε και τρέξτε το, **χωρίς** `init-db`, και παρακολουθήστε τη στήλη `STATUS` του `docker ps` για περίπου 40 δευτερόλεπτα. Τι δείχνει; Τι δείχνει μετά το `init-db`;
3. Δείτε τη λεπτομερή κατάσταση:
   ```bash
   docker inspect -f '{{json .State.Health}}' myapp
   ```
4. Κάνει κάτι το Docker όταν ένα container γίνει `unhealthy`; Ποιος θα έπρεπε να αντιδράσει; 
5. **Το κλασικό λάθος:** τρέξτε τον Gunicorn να ακούει μόνο στο `127.0.0.1` μέσα στο container:
   ```bash
   docker rm -f myapp
   docker run -d --name myapp -p 8000:8000 -e SECRET_KEY=s3cr3t \
       myapp:1.0 gunicorn --bind 127.0.0.1:8000 "app:create_app()"
   curl -i http://localhost:8000/health
   ```
   Τι απαντά το `curl`; Γιατί; Μετά δοκιμάστε **μέσα** στο container: δουλεύει εκεί;
   ```bash
   docker exec myapp python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/').read())"
   ```
6. Στο `docker run` του βήματος 5, τι έκανε η εντολή μετά το όνομα του image στο `CMD` του Dockerfile;
7. Καθαρίστε: `docker rm -f myapp`.

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

```dockerfile
# Dockerfile (after EXPOSE)
# python:slim has no curl, so the check uses Python itself
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"
```

</details>

**Έλεγχος:**
```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
# myapp    Up 45 seconds (unhealthy)      before init-db
# myapp    Up 1 minute (healthy)          after init-db
```

---

## Άσκηση 7: Από το SQLite στη MySQL

**Στόχος:** Η εφαρμογή να δουλεύει με όποια βάση δηλώνει το `DATABASE_URL`, χωρίς οι routes να ξέρουν ποια είναι.

**Απαιτήσεις:**
1. Εγκαταστήστε τον driver στο venv σας, και προσθέστε τον στο `requirements.txt`:
   ```bash
   pip install PyMySQL cryptography
   ```
   (Το `cryptography` το απαιτεί η μέθοδος αυθεντικοποίησης `caching_sha2_password`, το default της MySQL 8.4.)
2. Δημιουργήστε `app/schema.mysql.sql`. Ποιες διαφορές έχει από το `schema.sql`;
3. Στο `app/db.py` προσθέστε την κλάση `MySQLDatabase` (βλ. σκελετό). Έχει τις μεθόδους του `sqlite3` που χρησιμοποιούμε: `execute`, `executescript`, `commit`, `close`. Το `get_db()` διαλέγει βάση από το URI.
4. Προσαρμόστε τις routes:
   - `IntegrityError` και `DatabaseError` από το `app.db`, αντί για `sqlite3.*`
   - `SELECT COUNT(*) AS total ...` και `['total']`, αντί για `[0]`. Γιατί; Δουλεύει και στα δύο;
5. Όλα τα tests πρέπει να περνούν **χωρίς καμία αλλαγή** (σε SQLite):
   ```bash
   python -m pytest
   ```
6. Γιατί το `sql.replace('?', '%s')` είναι ασφαλές εδώ, αλλά θα ήταν λάθος αν στα SQL μας υπήρχε κείμενο με `?`;
7. Γιατί μετατρέπουμε το `created_at` σε string; (Σκεφτείτε το JSON που επιστρέφει το API και το filter `shortdate`.)

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:**
```bash
python -m pytest
docker build -t myapp:1.0 .     # the new requirements are installed: the pip layer is rebuilt
```
Θα δοκιμάσουμε τη MySQL στην επόμενη άσκηση.

---

## Άσκηση 8: Docker Compose - Web + MySQL

**Στόχος:** Όλη η στοίβα με μία εντολή.

**Απαιτήσεις:**
1. Δημιουργήστε `.env.example` (για το Git) και αντιγράψτε το σε `.env` (με τις δικές σας τιμές). Βεβαιωθείτε ότι το `.env` είναι στο `.gitignore`.
2. Δημιουργήστε `compose.yaml` (βλ. σκελετό) με τα services:
   - `web`: `build: .`, port `8000`, και το `DATABASE_URL` με host **`db`**
   - `db`: `mysql:8.4`, **χωρίς** `ports`, με named volume και healthcheck
3. Ξεκινήστε τα, και περιμένετε να γίνουν healthy:
   ```bash
   docker compose up -d --wait
   ```
   (Η πρώτη εκκίνηση της MySQL χρειάζεται μερικά δευτερόλεπτα.) Δείτε τα `docker compose ps` και `docker compose logs db`.
4. Από πού ήρθαν οι χρήστες `john` και `jane`, χωρίς να τρέξουμε `init-db`;
5. Τρέξτε τους ελέγχους. Μετά ανοίξτε ένα MySQL shell και δείτε τα δεδομένα:
   ```bash
   docker compose exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SELECT * FROM users"'
   ```
6. Ποιο από τα δύο κρατά τα δεδομένα; Δοκιμάστε με τη σειρά, κοιτώντας κάθε φορά τους χρήστες:
   - `docker compose down` και μετά `docker compose up -d --wait`
   - `docker compose down -v` και μετά `docker compose up -d --wait`
7. Γιατί το `db` δεν έχει `ports:`; Πώς το φτάνει τότε το `web`; Δοκιμάστε από τον υπολογιστή σας:
   ```bash
   python -c "import socket; s = socket.create_connection(('127.0.0.1', 3306), timeout=2); print('open')"
   ```
8. Τι κάνει το `condition: service_healthy`; Τι σημαίνει το `$$` στο healthcheck; Τρέξτε `docker compose config` για να δείτε το αποτέλεσμα με τις τιμές του `.env`.

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:** Η `fetch_all_pages()` είναι **αυτούσια** από το Εργαστήριο 3: το ίδιο API, τώρα σε MySQL.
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

## Άσκηση 9: Development με Compose

**Στόχος:** Να αλλάζουμε κώδικα χωρίς rebuild, με την ίδια βάση MySQL.

**Απαιτήσεις:**
1. Το `DevelopmentConfig` να διαβάζει το `DATABASE_URL`, όπως το `ProductionConfig` (βλ. σκελετό).
2. Δημιουργήστε `compose.dev.yaml` (βλ. σκελετό) και ξεκινήστε με **και τα δύο** αρχεία:
   ```bash
   docker compose down
   docker compose -f compose.yaml -f compose.dev.yaml up -d --build --wait
   docker compose -f compose.yaml -f compose.dev.yaml logs -f web
   ```
3. Αλλάξτε το μήνυμα του `index()` και αποθηκεύστε. Τι δείχνουν τα logs; Έγινε rebuild; Τι έκανε δυνατό το reload;
4. Στο `compose.dev.yaml`, γιατί το port είναι `127.0.0.1:8000:8000`, ενώ στον Flask δίνουμε `--host 0.0.0.0`; Τι προστατεύει το καθένα; (Θυμηθείτε τον debugger, στο Εργαστήριο 4.)
5. Τι κάνει το `!override`; Τι θα γινόταν χωρίς αυτό;
6. Επιστρέψτε σε production: `docker compose -f compose.yaml -f compose.dev.yaml down` και `docker compose up -d --build --wait`. Χρησιμοποιεί τώρα το container το bind mount; Πού βρίσκεται ο κώδικας που τρέχει;

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:**
```bash
docker compose -f compose.yaml -f compose.dev.yaml ps --format "table {{.Service}}\t{{.Ports}}"
# web   127.0.0.1:8000->8000/tcp
curl http://127.0.0.1:8000/     # your new message, with no rebuild
docker compose -f compose.yaml -f compose.dev.yaml logs web | grep -E "Debug mode|Detected change"
```

---

## Άσκηση 10: Χαλάμε πράγματα επίτηδες

**Στόχος:** Να αναγνωρίζουμε τα συνηθισμένα σφάλματα από τα συμπτώματά τους. Το πρώτο βήμα είναι σχεδόν πάντα **`docker compose logs`**.

**Απαιτήσεις:** Για κάθε σενάριο, ξεκινώντας με `docker compose up -d --wait`: (α) προβλέψτε τι θα γίνει, (β) δοκιμάστε το, (γ) βρείτε το σχετικό μήνυμα στα logs, (δ) επαναφέρετε την αλλαγή.

1. **Η βάση σταματά.** `docker compose stop db`. Τι επιστρέφουν το `/health` και το `/api/v1/users`; Γιατί διαφέρουν; Μετά `docker compose start db`. Χρειάζεται επανεκκίνηση το `web`;
2. **`localhost` αντί για `db`.** Αλλάξτε τον host στο `DATABASE_URL` σε `localhost` και τρέξτε `docker compose up -d`. Τι δείχνει το `/health`; Γιατί το `localhost` δεν είναι εδώ η MySQL;
3. **Λείπει το `.env`.** Μετονομάστε το σε `.env.bak` και τρέξτε `docker compose config`. Τι κάνει το `${SECRET_KEY:?...}`; Τι θα γινόταν με σκέτο `${SECRET_KEY}`;
4. **Το schema αλλάζει.** Προσθέστε έναν τρίτο χρήστη στο `app/schema.mysql.sql`. Τρέξτε `docker compose down` και `docker compose up -d --wait`. Εμφανίζεται; Και με `docker compose down -v`; Γιατί; (Προσοχή: το `-v` διαγράφει όλα τα δεδομένα.)
5. **Ξεχάσαμε το `--build`.** Αλλάξτε το μήνυμα του `index()` και τρέξτε `docker compose up -d`. Άλλαξε η απάντηση; Και με `docker compose up -d --build`;
6. **Το port είναι πιασμένο.** Ενώ τρέχει το Compose, τρέξτε `docker run --rm -p 8000:80 nginx:alpine`. Τι σφάλμα παίρνετε;

**Έλεγχος:** Στο τέλος, η στοίβα σας πρέπει να είναι πάλι υγιής:
```bash
docker compose up -d --build --wait
docker compose ps
curl http://127.0.0.1:8000/health
```

---

## Bonus A: Reverse Proxy & Scaling

**Στόχος:** Τρία αντίγραφα του `web` πίσω από έναν nginx. Έτσι απαντούμε και στην ερώτηση του Εργαστηρίου 5 για το `request.remote_addr`.

**Απαιτήσεις:**
1. Δημιουργήστε `nginx/default.conf` και προσθέστε service `nginx` στο `compose.yaml`. Αφαιρέστε τα `ports:` από το `web`. Γιατί;
2. `TRUSTED_PROXIES` στο config από environment variable (default `0`), και `ProxyFix` στο `create_app()` μόνο όταν είναι μεγαλύτερο από 0. Γιατί όχι πάντα; (Σκεφτείτε τι μπορεί να στείλει ένας client στο `X-Forwarded-For`.)
3. Προσθέστε το `request.remote_addr` στο log της Άσκησης 5 του Εργ. 5.
4. Ξεκινήστε με τρία αντίγραφα:
   ```bash
   docker compose up -d --build --wait --scale web=3
   ```
5. Κάντε πολλά requests, και δείτε στα `docker compose logs web` ποιο αντίγραφο απάντησε. Βλέπετε και τα τρία;
6. Στέλνοντας `X-Forwarded-For: 6.6.6.6`, ποια IP καταγράφεται; Το URL του `Link` header έχει το σωστό port (`8081`); Τι θα γινόταν χωρίς το `proxy_set_header Host`;

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:**
```bash
for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8081/; done
docker compose logs web | grep "GET / " | cut -d' ' -f1 | sort | uniq -c
curl -si -H "X-Forwarded-For: 6.6.6.6" "http://localhost:8081/api/v1/users?per_page=1" | grep -i "^link"
```

---

## Bonus B: Rate Limiting με Redis

**Στόχος:** Το Bonus B του Εργαστηρίου 5 κρατούσε τα requests σε ένα `deque` στη μνήμη. Με πολλούς workers και containers, κάθε process έχει το δικό του μετρητή. Με **Redis**, ο μετρητής είναι κοινός.

**Απαιτήσεις:**
1. Με τον κώδικα του Εργ. 5, 2 workers και 3 containers: πόσα requests το λεπτό θα περνούσαν στην πράξη, με όριο 10;
2. Προσθέστε service `redis` στο `compose.yaml` και `redis` στο `requirements.txt`.
3. Γράψτε (ή αλλάξτε) το `app/ratelimit.py` με **fixed window**: `INCR` ενός κλειδιού ανά IP, με `EXPIRE` 60 δευτερολέπτων στο πρώτο request.
4. **Καλέστε το `register_rate_limit(app)` μετά το `register_hooks(app)`.** Δοκιμάστε και ανάποδα. Γιατί παίρνετε `500` αντί για `429`; (Υπόδειξη: τι γίνεται με το `g.start_time`, όταν ένα `before_request` κάνει `abort`;)
5. Αν το Redis δεν απαντά, η εφαρμογή να συνεχίζει χωρίς περιορισμό και με ένα warning στα logs. Το ονομάζουμε **fail open**. Πότε θα ήταν προτιμότερο το fail closed;
6. Γιατί το `INCR` είναι ασφαλές χωρίς `threading.Lock`, ακόμη και από πολλά containers;

**Σκελετός κώδικα:**
<details>
<summary><b>Κώδικας</b></summary>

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

**Έλεγχος:** (Το port είναι `8081` αν κάνατε το Bonus A, αλλιώς `8000`.)
```bash
docker compose up -d --build --wait
for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code} " http://localhost:8081/api/v1/users; done; echo
curl -si http://localhost:8081/api/v1/users | grep -iE "^HTTP|^retry-after"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/health    # 200: /health is not limited
docker compose stop redis
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/          # 200: fail open
docker compose start redis
```
