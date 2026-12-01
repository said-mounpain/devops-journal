# Journal de bord — Semaine 3 (16 au 22 novembre 2026)

> « Ce qui n'est pas écrit n'a pas été fait. »

Dans le cadre de ma formation pour devenir ingénieur DevOps, nous avons un projet fil rouge
qui nous permet de maîtriser de manière pratique les concepts étudiés.
Ce fichier documente les commandes de la **semaine 3**.
>Mboa Market en conteneurs

## Récapitulatif

| Ticket | Sujet | Statut |
|---|---|---|
| OPS-701 |★ ① Docker sur ta VM durcie, pare-feu toujours actif | ✅ |
| OPS-702 |★★ ② L'image de l'API en multi-étapes, au moins deux fois plus légère  | ✅ |
| OPS-703 |★★ L'API ne tourne pas en root | ✅ |
| OPS-704 |★★ Un healthcheck qui dit la vérité |✅ |
| OPS-705 |★★ Les données survivent au conteneur | ✅ |
| OPS-706 |★★ Le pare-feu protège aussi les conteneurs |✅ |

---

## OPS-701 ★ ① Docker sur ta VM durcie, pare-feu toujours actif

**Instruction** : Installe Docker Engine avec la méthode officielle de Docker (le dépôt apt de Docker, pas le
paquet `docker.io` d'Ubuntu)

### On installe chez le fournisseur Docker lui même et non celui de la distribution
```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world

```
---

## OPS-702 ★★ ② L'image de l'API en multi-étapes, au moins deux fois plus légère
**Contexte** : Construire l'image à partir du fichier Dockerfile.naif, observer la taille puis optimiser avec le multi-étapes
```ini
FROM python:3.12
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]

```

## 1. On construit l'image à partir du Dockerfil.naif
```bash
sudo docker build -f Dockerfile.naif -t mboa-api:naif .
sudo docker images

```
```text
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   1e4c05b897a7       25.9kB         9.49kB        
mboa-api:naif        fd9d480ec4c5       1.63GB          419MB        
nginx:alpine         0563c36f94a6       94.5MB         27.2MB        
nginx:alpine3.23     54f2a904c251       93.3MB         26.9MB    
```
>[!NOTE]
> l'image `mboa-api:naif` utilise `1.63GB` de disque ce qui est très lourd

## 2. Contruction multi-stage de l'image pour optimiser la taille

```ini
<#-------Etape 1: Builder ------>
FROM python:3.12 AS construction

WORKDIR /build
<# Copier uniquement les requirements pour maximiser le cache Docker>
COPY requirements.txt .
<# Installer les dépendances>
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

<# ---------- Étape 2 : Runtime (la chambre) ---------->
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=construction /install /usr/local
COPY . .

EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]

```
```bash
	sudo docker images
```

```text
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
alpine:3.22          49340b346798       12.9MB         3.88MB        
hello-world:latest   1e4c05b897a7       25.9kB         9.49kB        
mboa-api:1.0         35d172c66085        188MB         45.6MB        
mboa-api:naif        fd9d480ec4c5       1.63GB          419MB        
```

>[!NOTE]
> La taille de l'image `mboa-api:1.0` est presque 10X moins que celle de l'image naif

---
## OPS-703 ★★ L'API ne tourne pas en root
**Terminé quand** l'image `mboa-api:1.0` a un `USER` qui n'est pas root, et que le conteneur
`mboa-api` tourne à partir de cette image, avec un utilisateur qui n'est pas root.
### 1. on exécute l'application du conteneur avec un user qui n'est pas root
```ini
<#On crée un group et utilisateur system avec id 1001 nologin>
RUN groupadd --system --gid 10001 mboa \
&& useradd --system --uid 10001 --gid mboa --no-create-home --shell /usr/sbin/nologin mboa \
&& install -d -o mboa -g mboa /donnees

COPY --from=construction /install /usr/local
COPY . .
USER mboa
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]

```
### 2. On reconstruit l'image et on vérifie que le conteneur ne s'éxécute plus en root
```bash
	sudo docker rmi mboa-api:1.0
	sudo docker build -t mboa-api:1.0 .
	sudo docker run -d --name mboa-api mboa-api:1.0
	sudo docker exec mboa-api id
```

```text
uid=10001(mboa) gid=10001(mboa) groups=10001(mboa)

```
---

## OPS-704 ★★ Un healthcheck qui dit la vérité

**Terminé quand** l'image `mboa-api:1.0` a un `HEALTHCHECK` qui interroge `/sante`, et que le
conteneur `mboa-api` est `healthy`.
### 1. l'image slim n'ayant pas de curl, on fait le test en python avec `urllib.request`

```ini
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
	CMD ["python3", "-c", "import urllib.request;
urllib.request.urlopen('http://127.0.0.1:8000/sante', timeout=2)"]
```
```bash
	sudo docker ps
	sudo docker inspect --format '{{json .State.Health.Log}}' mboa-api
```
```text
456e6b4fdce6   mboa-api:1.0   "gunicorn --bind 0.0…"   7 seconds ago   Up 6 seconds (healthy)   8000/tcp   mboa-api
```
```text
[{"Start":"2026-11-22T13:56:34.273482385+01:00","End":"2026-11-22T13:56:34.723786511+01:00","ExitCode":0,"Output":""},{"Start":"2026-11-22T13:57:04.725198558+01:00","End":"2026-11-22T13:57:05.190129933+01:00","ExitCode":0,"Output":""},{"Start":"2026-11-22T13:57:35.191663628+01:00","End":"2026-11-22T13:57:35.600859916+01:00","ExitCode":0,"Output":""},{"Start":"2026-11-22T13:58:05.602071329+01:00","End":"2026-11-22T13:58:06.017068596+01:00","ExitCode":0,"Output":""},{"Start":"2026-11-22T13:58:36.019671849+01:00","End":"2026-11-22T13:58:36.423885788+01:00","ExitCode":0,"Output":""}]

```
---

## OPS-705 ★★ Les données survivent au conteneur
**Contexte** L'API garde ses produits dans une base SQLite, dans le dossier `MBOA_DONNEES` (`/donnees` dans
l'image du cours).
### 1. on crée le conteneur avec le volume mboa-donnees connecté à donnees
```bash
sudo docker run -d --name mboa-api --restart unless-stopped -v mboa-donnees:/donnees -p 8081:8000 mboa-api:1.0
curl -s -X POST -H 'Content-Type: application/json'   -d '{"nom": "savon", "prix": 450}'   http://127.0.0.1:8081/produits
```
```text
0b99b233006ed106e4414056ff22ed9fffd26ce11b5f3fbcf308e6a0339b8ce8
{"id":1,"nom":"savon","prix":450}
```
### 2. On supprime le conteneur , puis on le recrée et on fait un curl pour voir si les données ont persistéés

```bash
sudo docker rm -f mboa-api
sudo docker run -d --name mboa-api --restart unless-stopped -v mboa-donnees:/donnees -p 8081:8000 mboa-api:1.0
curl -s http://127.0.0.1:8081/produits
```
```text
mboa-api
bb5889af459ebf5b833560216f772269e84aa934528f58b61615915ad0017f4a
[{"id":1,"nom":"savon","prix":450}]

```
---
## OPS-706 ★★ Le pare-feu protège aussi les conteneurs

Un port publié par Docker contourne ufw : `-p 8081:8000` ouvre le port 8081 au monde entier,
même si ufw ne l'autorise pas.

### 1. On crée le fichier de configuration de docker et on insère les règles 
```bash
sudo nano /etc/docker/daemon.json
```
```text
{
  "ip": "127.0.0.1",
  "default-network-opts": {
    "bridge": {
      "com.docker.network.bridge.host_binding_ipv4": "127.0.0.1"
    }
  }
}
```
>[!NOTE]
> On fixe l'ip pour qu'il écoute en local ainsi que les réseaux créés.





```
