# Journal de bord — Semaine 3 (16 au 22 novembre 2026)

> « Ce qui n'est pas écrit n'a pas été fait. »

Dans le cadre de ma formation pour devenir ingénieur DevOps, nous avons un projet fil rouge
qui nous permet de maîtriser de manière pratique les concepts étudiés.
Ce fichier documente les commandes de la **semaine 3**.
>Mboa Market en conteneurs

## Récapitulatif

| Ticket | Sujet | Statut |
|---|---|---|
| OPS-801 |★ ① Deux conteneurs qui s'appellent par leur nom | ✅ |
| OPS-802 |★★ ② À la main : l'API appelle sa base par son nom  | ✅ |
| OPS-803 |★★ À la main : les données survivent au conteneur | ✅ |
| OPS-804 |★★ La boutique en un fichier : Compose |✅ |
| OPS-805 |★★ Chacun son réseau : front et back | ✅ |
| OPS-806 |★★Sauvegarder, tout casser, restaurer |✅ |

---

## OPS-801 ★ ① Deux conteneurs qui s'appellent par leur nom
**Contexte**: Faire une série d'expérimentation pour comprendre comment fonctionne le réseau docker

```bash
# Sur le réseau par défaut
sudo docker run -d --name un alpine:3.22 sleep 1d
sudo docker run -d --name deux alpine:3.22 sleep 1d
sudo docker exec un ping -c 1 deux
sudo docker exec deux hostname -i                 # l'adresse IP de deux
sudo docker exec un ping -c 1 ADRESSE-DE-DEUX

# Sur un réseau à toi
sudo docker network create labo
sudo docker run -d --name trois --network labo alpine:3.22 sleep 1d
sudo docker run -d --name quatre --network labo alpine:3.22 sleep 1d
sudo docker exec trois ping -c 1 quatre
sudo docker exec trois cat /etc/resolv.conf

# Sur un autre réseau
sudo docker network create labo-isole
sudo docker run -d --name cinq --network labo-isole alpine:3.22 sleep 1d
sudo docker exec quatre hostname -i               # l'adresse IP de quatre
sudo docker exec cinq ping -c 1 -W 2 ADRESSE-DE-QUATRE
```

---

## OPS-802 ★★ À la main : l'API appelle sa base par son nom

**Terminé quand** le réseau `boutique` existe ; que `db` (`postgres:18-alpine`) et `api`
(`mboa-api:2.0`) tournent dessus sans publier de port ; que l'API cherche sa base par son nom et
est `healthy` ; et que `db.env` a un vrai mot de passe, lisible par toi seul. Une fois validé, ce
ticket reste acquis.

### 1. on met l'api et la bd dans un même réseau pour qu'ils communiquent sans exposer de port

```bash
cp db.env.exemple db.env && chmod 600 db.env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 16)/" db.env
sudo docker build -t mboa-api:2.0 api
sudo docker network create boutique
sudo docker run -d --name db --network boutique --env-file db.env postgres:18-alpine
sudo docker run -d --name api --network boutique --env-file db.env -e MBOA_DB_HOST=db mboa-api:2.0
sudo docker run --rm --network boutique alpine:3.22 wget -qO- http://api:8000/sante

```
```text
{"etat":"ok"}

```
>Le test marche donc l'api et la bd communiquent sans problème

---
## OPS-803 ★★ À la main : les données survivent au conteneur
*Terminé quand** `db` a le volume nommé `pgdata` sur `/var/lib/postgresql`, et que la base
contient un produit plus ancien que le conteneur `db` : la preuve qu'il a survécu. Une fois
validé, ce ticket reste acquis.

### 1. on ajoute un produit depuis un conteneur réseau après avoir crée le volume de la bd
```bash
sudo docker stop db && sudo docker rm db
sudo docker volume create pgdata
sudo docker run -d --name db --network boutique --env-file db.env \
  -v pgdata:/var/lib/postgresql \
  -v ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro \
  postgres:18-alpine
sudo docker run --rm --network boutique alpine:3.22 wget -qO- --header 'Content-Type: application/json' --post-data '{"nom": "Savon noir", "prix": 600}' http://api:8000/produits
```
### 2. On supprime le conteneur et on le recrée pour voir si les données sont persistentes.
```bash
sudo docker stop db && sudo docker rm db
sudo docker run -d --name db --network boutique --env-file db.env -v pgdata:/var/lib/postgresql -v ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro postgres:18-alpine
curl -s http://127.0.0.1:8081/produits
```
```text
[{"id":1,"nom":"savon","prix":450}]

```
---

## OPS-804 ★★ La boutique en un fichier : Compose
**Terminé quand** les trois services tournent et redémarrent seuls (`restart: unless-stopped`) ;
que `db` et `api` sont `healthy` ; que `api` attend `db`, et `web` attend `api` (`depends_on`,
`condition: service_healthy`) ; que seul `web` publie un port, sur `127.0.0.1:8082` ; et que
`http://127.0.0.1:8082/produits` répond, à travers nginx.

### 1. on ecrit le fichier compose.yml

```ini
name: boutique
11
12 services:
13   db:
14     image: postgres:18-alpine
15     env_file: db.env                   # les identifiants : le même fichier qu'à la main
16     volumes:
17       - pgdata:/var/lib/postgresql     # les données, dans le volume nommé (déclaré en bas)
18       - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro   # lancé au premier démarrage seulement
19     healthcheck:                       # « healthy » quand la base accepte les connexions en TCP
20       test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-U", "mboa", "-d", "boutique"]
21       interval: 5s
22       timeout: 3s
23       retries: 5
24     restart: unless-stopped
 api:
32     build: ./api
33     image: mboa-api:2.0
34     env_file: db.env
35     environment:
36       MBOA_BD_HOST: db
37     depends_on:
38       db:
39         condition: service_healthy
40     restart: unless-stopped
41  
 web:
48     image: nginx:1.30-alpine
49     ports:
50       - 127.0.0.1:8082:80
51     volumes:
52       - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
53     depends_on:
54       api:   
55         condition: service_healthy
56     restart: unless-stopped
57 volumes:
58   pgdata:

```
### 2. on construit en une seule commande les images et on lance les conteneurs automatiquement

```bash
cd ~/tp08/boutique
sudo docker compose config --quiet && echo "fichier valide"
sudo docker compose up -d --build
sudo docker compose ps
curl -s http://127.0.0.1:8082/produits
```

```text
[+] Building 0.6s (17/17) FINISHED                                                                        
 => [internal] load local bake definitions                                                           0.0s
 => => reading from stdin 498B                                                                       0.0s
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 1.29kB                                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                                  0.0s
 => [internal] load metadata for docker.io/library/python:3.12                                       0.0s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 64B                                                                     0.0s
 => [internal] load build context                                                                    0.0s
 => => transferring context: 63B                                                                     0.0s
 => [construction 1/4] FROM docker.io/library/python:3.12@sha256:5411fa1b302c43f510324381162b5f5d0d  0.0s
 => => resolve docker.io/library/python:3.12@sha256:5411fa1b302c43f510324381162b5f5d0d93b9ee2af538f  0.0s
 => [stage-1 1/5] FROM docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d5039cffb8181c6593009  0.0s
 => => resolve docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d5039cffb8181c65930093949194a  0.0s
 => CACHED [stage-1 2/5] RUN groupadd --system --gid 10001 mboa     && useradd --system --uid 10001  0.0s
 => CACHED [construction 2/4] RUN python3 -m venv /opt/venv                                          0.0s
 => CACHED [construction 3/4] COPY requirements.txt .                                                0.0s
 => CACHED [construction 4/4] RUN pip install --no-cache-dir -r requirements.txt                     0.0s
 => CACHED [stage-1 3/5] COPY --from=construction /opt/venv /opt/venv                                0.0s
 => CACHED [stage-1 4/5] WORKDIR /app                                                                0.0s
 => CACHED [stage-1 5/5] COPY app.py .                                                               0.0s
 => exporting to image                                                                               0.1s
 => => exporting layers                                                                              0.0s
 => => exporting manifest sha256:d2ba28cb258fa727601a94efb5f2561994c803c38859308b6b8eb8129fafc274    0.0s
 => => exporting config sha256:fa1bea61f11d09d57b619e5664997db94b16002dc8180463d9963c4ecb1230f9      0.0s
 => => exporting attestation manifest sha256:c273b0b923a8908d271a53f404ce8ad598639f229b9ee623dbd290  0.0s
 => => exporting manifest list sha256:ecf101258637a709988679b0dc66e52adff0c946c627b54885de016263849  0.0s
 => => naming to docker.io/library/mboa-api:2.0                                                      0.0s
 => => unpacking to docker.io/library/mboa-api:2.0                                                   0.0s
 => resolving provenance for metadata file                                                           0.0s
[+] up 6/6
 ✔ Image mboa-api:2.0       Built                                                                     0.8s
 ✔ Network boutique_default Created                                                                   0.1s
 ✔ Volume boutique_pgdata   Created                                                                   0.0s
 ✔ Container boutique-db-1  Healthy                                                                   6.1s
 ✔ Container boutique-api-1 Healthy                                                                  12.4s
 ✔ Container boutique-web-1 Started                 
```
```text
NAME             IMAGE                COMMAND                  SERVICE   CREATED          STATUS                    PORTS
boutique-api-1   mboa-api:2.0         "gunicorn --bind 0.0…"   api       26 seconds ago   Up 20 seconds (healthy)   8000/tcp
boutique-db-1    postgres:18-alpine   "docker-entrypoint.s…"   db        26 seconds ago   Up 26 seconds (healthy)   5432/tcp
boutique-web-1   nginx:1.30-alpine    "/docker-entrypoint.…"   web       26 seconds ago   Up 13 seconds             127.0.0.1:8082->80/tcp

```
```text
[{"id":1,"nom":"Savon de Marseille","prix":450,"cree_le":"2026-12-01T15:38:36+00:00"},{"id":2,"nom":"Riz parfumé 5 kg","prix":4500,"cree_le":"2026-12-01T15:38:36+00:00"},{"id":3,"nom":"Huile de palme 1 L","prix":1600,"cree_le":"2026-12-01T15:38:36+00:00"}]

```
> On Docker compose nous permet de lancer en une seule commande tous les conteneurs après avoir construit leurs images
---
## OPS-805 ★★ Chacun son réseau : front et back

nginx n'a rien à demander à la base. Coupe la boutique en deux réseaux :

- `front` : `web` et `api` ;
- `back` : `api` et `db`, avec `internal: true` (pas d'accès à Internet).

### 1.on modifie le fichier compose pour mettre web dans le front et les autres dans le backend

```ini
# La boutique Mboa Market en un fichier : nginx → l'API → PostgreSQL.
#   sudo docker compose up -d --build    construit l'API, crée les réseaux et le volume, lance tout
#   sudo docker compose ps               l'état des services
#   sudo docker compose logs -f api      les journaux d'un service
#   sudo docker compose down             arrête et supprime les conteneurs et les réseaux (le volume reste)
#
# Le service db est complet : lis-le ligne par ligne, c'est ton modèle.
# À FAIRE (OPS-804) : écris les services api et web, là où c'est indiqué.
# À FAIRE (OPS-805) : deux réseaux, front et back (internal: true), et range chaque service.
name: boutique

services:
  db:
    image: postgres:18-alpine
    env_file: db.env                   # les identifiants : le même fichier qu'à la main
    volumes:
      - pgdata:/var/lib/postgresql     # les données, dans le volume nommé (déclaré en bas)
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro   # lancé au premier démarrage seulement
    networks:
      - back
    healthcheck:                       # « healthy » quand la base accepte les connexions en TCP
      test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-U", "mboa", "-d", "boutique"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

  # api : l'API, construite depuis le dossier ./api (build), et nommée mboa-api:2.0 (image).
  #   - elle lit db.env, comme db (env_file) ;
  #   - elle cherche sa base à l'adresse « db » : MBOA_DB_HOST: db (environment) ;
  #   - elle démarre quand db est en bonne santé (depends_on, condition: service_healthy) ;
  #   - elle redémarre seule, et ne publie AUCUN port.
  api:
    build: ./api
    image: mboa-api:2.0
    env_file: db.env
    environment:
      MBOA_BD_HOST: db
    networks:
      - front
      - back
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
 
    
  # web : nginx:1.30-alpine, la seule porte d'entrée de la boutique.
  #   - il publie son port 80 sur 127.0.0.1:8082, et nulle part ailleurs (ports) ;
  #   - sa configuration : ./web/default.conf, en lecture seule, sur /etc/nginx/conf.d/default.conf ;
  #   - il démarre quand api est en bonne santé, et redémarre seul.
  web:
    image: nginx:1.30-alpine
    ports:
      - 127.0.0.1:8082:80
    volumes:
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - front
    depends_on:
      api:   
        condition: service_healthy
    restart: unless-stopped
networks:
  front:
  back:
    internal: true
volumes:
  pgdata:

```
```bash
sudo docker compose down
sudo docker compose up -d
sudo docker compose exec web ping -c 1 db"
```
```text
[+] down 3/3
 ✔ Container boutique-web-1 Removed                                                                   0.3s
 ✔ Container boutique-api-1 Removed                                                                   0.5s
 ✔ Container boutique-db-1  Removed  

[+] up 5/5
 ✔ Network boutique_back    Created                                                                   0.1s
 ✔ Network boutique_front   Created                                                                   0.0s
 ✔ Container boutique-db-1  Healthy                                                                   5.9s
 ✔ Container boutique-api-1 Healthy                                                                  11.6s
 ✔ Container boutique-web-1 Started  

ping: bad address 'db'

```
>[!NOTE]
> Docker compose a crée les différents réseaux front et backend et le service web n'arrive plus a présent à communiquer avec le service bd
---

## OPS-806 ★★★ Sauvegarder, tout casser, restaurer
Un exercice d'incendie : une sauvegarde ne compte que le jour où tu as réussi à la restaurer.

### 1. On ajoute un produit, on sauvegarde la bd  et on crée un incident
```bash
curl -s -X POST -H 'Content-Type: application/json' -d '{"nom": "Savon noir", "prix": 600}' http://127.0.0.1:8082/produits
sudo docker compose exec -T db pg_dump -U mboa -d boutique --clean --if-exists > ~/tp08/sauvegardes/boutique-$(date +%F-%H%M).sql
sudo docker compose down -v

```
```text
[+] down 6/6
 ✔ Container boutique-web-1 Removed                                                                   0.3s
 ✔ Container boutique-api-1 Removed                                                                   0.8s
 ✔ Container boutique-db-1  Removed                                                                   0.2s
 ✔ Volume boutique_pgdata   Removed                                                                   0.1s
 ✔ Network boutique_front   Removed                                                                   0.1s
 ✔ Network boutique_back    Removed  
```
### 2. On relance et on vérifie le produit ajouté précédement

```bash
sudo docker compose up -d
 curl -s http://127.0.0.1:8082/produits

```
```text
[+] up 6/6
 ✔ Volume boutique_pgdata   Created                                                                   0.0s
 ✔ Network boutique_back    Created                                                                   0.1s
 ✔ Network boutique_front   Created                                                                   0.1s
 ✔ Container boutique-db-1  Healthy                                                                   7.2s
 ✔ Container boutique-api-1 Healthy                                                                  13.4s
 ✔ Container boutique-web-1 Started     

[{"id":1,"nom":"Savon de Marseille","prix":450,"cree_le":"2026-12-01T16:04:59+00:00"},{"id":2,"nom":"Riz parfumé 5 kg","prix":4500,"cree_le":"2026-12-01T16:04:59+00:00"},{"id":3,"nom":"Huile de palme 1 L","prix":1600,"cree_le":"2026-12-01T16:04:59+00:00"}]

```
>[!NOTE]
> On constate que notre produit esr absent
### 3. on restaure la bd à partir de la sauvegarde

```bash
sudo docker compose exec -T db psql -U mboa -d boutique < ~/tp08/sauvegardes/boutique-2026-12-01-1704.sql
curl -s http://127.0.0.1:8082/produits

```
```text
SET
SET
SET
SET
SET
SET
 set_config 
------------
 
(1 row)

SET
SET
SET
SET
ALTER TABLE
ALTER TABLE
DROP SEQUENCE
DROP TABLE
SET
SET
CREATE TABLE
ALTER TABLE
CREATE SEQUENCE
ALTER SEQUENCE
ALTER SEQUENCE
ALTER TABLE
COPY 4
 setval 
--------
      4
(1 row)

ALTER TABLE

```
```text
[{"id":1,"nom":"Savon de Marseille","prix":450,"cree_le":"2026-12-01T15:38:36+00:00"},{"id":2,"nom":"Riz parfumé 5 kg","prix":4500,"cree_le":"2026-12-01T15:38:36+00:00"},{"id":3,"nom":"Huile de palme 1 L","prix":1600,"cree_le":"2026-12-01T15:38:36+00:00"},{"id":4,"nom":"Savon noir","prix":600,"cree_le":"2026-12-01T16:04:09+00:00"}]

```
>[!NOTE]
> On voit bien que notre produit `savon noir` a été restauré.
