# Ateliers Docker — livrable technique

Ce dépôt contient mon livrable individuel pour les deux ateliers Docker du module *Virtualisation et introduction au Cloud* (Licence 3) :

1. **Atelier 1 :** construire, optimiser et publier ses propres images (dossiers `app`, `ping`, `couches` et `go`).
2. **Atelier 2 :** stockage et réseaux, avec `monapp` (compteur dans un volume, puis application reliée à sa base Redis).
3. **Bonus :** déploiement de `monapp` avec Docker Swarm.

Les réponses aux questions et les valeurs « À noter » des deux TP sont dans [REPONSES.md](REPONSES.md).

**Environnement :** Windows 11, Docker Desktop (Client et Server 29.10.1), PowerShell. Sous Windows, on tape `curl.exe` à la place de `curl`.

## Images publiées sur Docker Hub

Le nom complet de l'image a la forme `registry/identifiant/nom:tag`.

| Image | Contenu |
|---|---|
| `docker.io/tayssirafli/monapp:1.1` | Atelier 1 : app Flask, avec HEALTHCHECK et l'utilisateur `appuser` |
| `docker.io/tayssirafli/monapp:1.2` | Atelier 1 : même image avec `APP_VERSION=1.2` |
| `docker.io/tayssirafli/monapp:3.0` | Atelier 2 : monapp reliée à Redis, utilisée par le bonus Swarm |

Page Docker Hub : https://hub.docker.com/r/tayssirafli/monapp/tags

## Organisation du dépôt

```
docker-ateliers/
├── atelier1/
│   ├── app/          app.py, requirements.txt, Dockerfile final (1.2), .dockerignore
│   ├── ping/         Dockerfile final (CMD seul)
│   ├── couches/      Dockerfile.trois, Dockerfile.un, Dockerfile.add, hello.txt, archive.tar
│   └── go/           main.go, Dockerfile.simple, Dockerfile (multi-stage)
├── atelier2/
│   ├── compteur-v2/  monapp 2.0 : compteur dans un fichier, sur un volume
│   ├── compteur/     monapp 3.0 : compteur dans Redis (version finale)
│   └── site/         index.html pour le bind mount nginx
├── bonus-swarm/
│   └── docker-stack.yml
├── captures/         captures d'écran des résultats
├── README.md
└── REPONSES.md
```

---

# Atelier 1 : construire, optimiser et publier ses images

```powershell
docker version
cd atelier1\app
```

## 1. Écrire un premier Dockerfile

Dans sa première version, le Dockerfile est simple : `FROM`, `WORKDIR`, `ENV`, `COPY . .`, `RUN pip install` puis `CMD`.

```powershell
docker build -t monapp:1.0 .
docker images monapp
docker run -d --name web1 -p 8080:5000 monapp:1.0
curl.exe http://localhost:8080
docker ps
```

Résultat : `Bonjour depuis le conteneur c477e682cbc6 (version 1.0)`. Le nom affiché est le **CONTAINER ID** abrégé.

![Partie 1](captures/tp1-01-premier-dockerfile.jpg)

## 2. Vérifier qu'EXPOSE n'ouvre aucun port

```powershell
docker run -d --name web2 monapp:1.0
curl.exe http://localhost:5000          # échec : aucun -p
docker inspect --format "{{.Config.ExposedPorts}}" monapp:1.0
docker inspect --format "{{.Config.Env}}" monapp:1.0
docker rm -f web1 web2
```

- `web2` affiche seulement `5000/tcp` : `EXPOSE` documente le port, mais ne l'ouvre pas.
- C'est l'option `-p` qui ouvre réellement l'accès depuis le poste.

![Partie 2](captures/tp1-02-expose.jpg)

## 3. Distinguer CMD et ENTRYPOINT (dossier `ping`)

```powershell
cd ..\ping
docker build -t monping .
docker run --rm monping
docker run --rm monping 8.8.8.8
docker run --rm --entrypoint echo monping salut
```

Première version du Dockerfile : `ENTRYPOINT ["ping","-c","3"]` et `CMD ["127.0.0.1"]`.

| Commande tapée | Commande exécutée | Résultat observé |
|---|---|---|
| `docker run --rm monping` | `ping -c 3 127.0.0.1` | 3 réponses de 127.0.0.1 |
| `docker run --rm monping 8.8.8.8` | `ping -c 3 8.8.8.8` (CMD remplacé) | 3 réponses de 8.8.8.8 |
| `docker run --rm --entrypoint echo monping salut` | `echo salut` (ENTRYPOINT et CMD remplacés) | `salut` |

Le **Dockerfile final** ne contient qu'une ligne `CMD ["ping", "-c", "3", "127.0.0.1"]`. Avec lui, `docker run --rm monping echo salut` affiche `salut` : tout le CMD est remplacé.

![Partie 3](captures/tp1-03-cmd-entrypoint.jpg)

## 4. Observer les couches et le copy-on-write

```powershell
cd ..\app
docker history monapp:1.0
docker run -d --name cow monapp:1.0
docker exec cow sh -c "echo test > /app/note.txt && echo modif >> /etc/issue"
docker diff cow
docker stop cow
docker start cow
docker exec cow cat /app/note.txt
docker rm -f cow
docker run --rm monapp:1.0 cat /app/note.txt
```

![history](captures/tp1-04a-history.jpg)

- `docker diff` affiche `A /app/note.txt` et `C /etc/issue`.
- `note.txt` existe encore après `stop` puis `start`.
- Il est absent d'un nouveau conteneur (`No such file or directory`).

![copy-on-write](captures/tp1-04b-copy-on-write.jpg)

## 5. RUN, ADD et la taille des couches (dossier `couches`)

```powershell
cd ..\couches
docker build -f Dockerfile.trois -t couches:trois .
docker build -f Dockerfile.un -t couches:un .
docker images couches
docker history couches:trois
docker run --rm couches:un
```

| Image | Taille sur le disque | Taille du contenu |
|---|---|---|
| `couches:trois` (3 RUN) | 165 MB | 48,3 MB |
| `couches:un` (1 RUN chaîné) | 130 MB | 32,9 MB |

![couches](captures/tp1-05a-couches.jpg)

On compare ensuite `COPY` et `ADD` :

```powershell
echo bonjour > hello.txt
tar -cf archive.tar hello.txt
docker build -f Dockerfile.add -t couches:add .
docker run --rm couches:add
```

- `/avec-copy` contient `archive.tar`.
- `/avec-add` contient `hello.txt` : `ADD` a extrait l'archive.

![COPY vs ADD](captures/tp1-05b-copy-add.jpg)

## 6. Exploiter le cache de build

On reconstruit sans rien changer : tout est `CACHED` (0,2 s). On remplace ensuite « Bonjour » par « Salut » : `COPY . .` puis `pip install` sont rejoués (6,4 s).

![cache avant](captures/tp1-06a-cache-avant.jpg)

On réordonne le Dockerfile : `COPY requirements.txt`, puis `RUN pip install`, puis `COPY . .`. On ajoute aussi le [`.dockerignore`](atelier1/app/.dockerignore). Après « Salut » → « Hello », seule la dernière `COPY` est rejouée : `pip install` reste `CACHED` (0,4 s).

![cache après](captures/tp1-06b-cache-apres.jpg)

## 7. Test de santé et utilisateur non-root

Le [Dockerfile](atelier1/app/Dockerfile) ajoute `useradd` et `USER appuser`, plus un `HEALTHCHECK` en Python qui appelle `/health`.

```powershell
docker build -t monapp:1.1 .
docker run -d --name sante -p 8080:5000 monapp:1.1
docker exec sante whoami                 # appuser
docker ps                                # (health: starting) puis (healthy)
docker exec sante touch /tmp/panne       # (unhealthy) après environ 15 s
```

![healthcheck](captures/tp1-07a-healthcheck.jpg)

Avec deux `HEALTHCHECK` dans le même Dockerfile, seul le **dernier** est gardé : le conteneur `test` devient `healthy`.

![deux healthcheck](captures/tp1-07b-deux-healthcheck.jpg)

## 8. Alléger une image avec le multi-stage (dossier `go`)

```powershell
cd ..\go
docker build -f Dockerfile.simple -t hello:simple .
docker build -t hello:multi .
docker images hello
docker run -d --name go1 -p 8081:8080 hello:multi
curl.exe http://localhost:8081
docker exec go1 sh                       # échec voulu : pas de shell dans scratch
```

| Image | Taille sur le disque | Taille du contenu |
|---|---|---|
| `hello:simple` (golang:1.22) | 1,31 GB | 319 MB |
| `hello:multi` (scratch) | **11 MB** | **4,04 MB** |

![multi-stage](captures/tp1-08a-multistage.jpg)

On compare ensuite les variantes de l'image Python : `python:3.12` fait 1,64 GB, `3.12-slim` 179 MB et `3.12-alpine` 74,9 MB. Alpine utilise BusyBox et la bibliothèque C musl.

![images python](captures/tp1-08b-images-python.jpg)

## 9. Publier l'image sur Docker Hub

```powershell
cd ..\app
docker login
docker tag monapp:1.1 tayssirafli/monapp:1.1
docker images
docker push tayssirafli/monapp:1.1
```

`monapp:1.1` et `tayssirafli/monapp:1.1` ont le même IMAGE ID (`228d70de7ef7`) : `docker tag` ajoute seulement un nom.

![push](captures/tp1-09a-push.jpg)

```powershell
docker rmi monapp:1.1 tayssirafli/monapp:1.1
docker run -d --name hub -p 8082:5000 tayssirafli/monapp:1.1
curl.exe http://localhost:8082
docker build -t tayssirafli/monapp:1.2 .     # APP_VERSION=1.2
docker push tayssirafli/monapp:1.2
```

- `docker run` affiche `Unable to find image … locally` puis télécharge l'image.
- `curl` répond `Hello depuis le conteneur … (version 1.1)`.
- Pour la version 1.2, la plupart des couches sont déjà sur Docker Hub (`Layer already exists`).

![pull et 1.2](captures/tp1-09b-pull-et-v12.jpg)

Nettoyage :

```powershell
docker rm -f hub
docker image prune -f
docker system df
```

---

# Atelier 2 : stockage et réseaux (`monapp`)

## 1. Conserver le compteur dans un volume (dossier `compteur-v2`)

`monapp:2.0` écrit le nombre de visites dans `/data/compteur.txt`.

```powershell
cd atelier2\compteur-v2
docker build -t monapp:2.0 .
docker volume create compteur
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080           # visite n° 1
curl.exe http://localhost:8080           # visite n° 2
docker rm -f web
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080           # visite n° 3 : le volume a gardé le compteur
```

![volume](captures/tp2-01a-volume.jpg)

```powershell
docker run -d --name web2 -p 8081:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8081           # autre conteneur, visite n° 4
docker rm -f web web2
docker volume ls
docker run --rm -v compteur:/data alpine:3.20 cat /data/compteur.txt    # 4
```

![volume partagé](captures/tp2-01b-volume-partage.jpg)

## 2. Bind mount (dossier `site`)

```powershell
cd ..
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html" nginx:alpine
curl.exe http://localhost:8082           # Version 1, puis Version 2 après modification du fichier
docker rm -f site
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:alpine
docker exec site touch /usr/share/nginx/html/test.html    # Read-only file system
docker rm -f site
```

![bind mount](captures/tp2-02-bind-mount.jpg)

## 3. Faire communiquer deux conteneurs

```powershell
docker run -d --name a1 alpine:3.20 sleep 3600
docker exec a1 hostname -i                        # 172.17.0.2
docker run --rm alpine:3.20 ping -c 2 a1          # bad address 'a1'
docker run --rm alpine:3.20 ping -c 2 172.17.0.2  # OK
docker network create tpnet
docker run -d --name a2 --network tpnet alpine:3.20 sleep 3600
docker run --rm --network tpnet alpine:3.20 ping -c 2 a2   # OK : DNS de Docker
docker rm -f a1 a2
docker network rm tpnet
```

![réseaux](captures/tp2-03-reseaux.jpg)

## 4. Relier l'application à sa base de données (dossier `compteur`)

`monapp:3.0` stocke le compteur dans **Redis**. Les deux conteneurs sont sur le réseau `backnet`, et les données de Redis sont dans le volume `redis-data` :

```
  votre poste                    réseau backnet
                        ┌──────────────────────────────────────┐
  curl :8080  ─────────>│  web (monapp 3.0) ─────> redis       │
                        └──────────────────────────────┬───────┘
                                                       │
                                              volume redis-data
```

```powershell
cd compteur
docker build -t monapp:3.0 .
docker network create backnet
docker volume create redis-data
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
docker run -d --name web --network backnet -p 8080:5000 -e REDIS_HOST=redis monapp:3.0
docker ps
curl.exe http://localhost:8080           # visite n° 1
curl.exe http://localhost:8080           # visite n° 2
docker rm -f redis
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
curl.exe http://localhost:8080           # visite n° 3 : les données sont dans le volume
```

![app + redis](captures/tp2-04a-app-redis.jpg)

**Pour aller plus loin :**
- Un conteneur du réseau `frontnet` joint `web`, mais pas `redis` (`bad address 'redis'`).
- Pour le nettoyage, on supprime les conteneurs, les réseaux et les volumes.

```powershell
docker network create frontnet
docker network connect frontnet web
docker run --rm --network frontnet alpine:3.20 wget -qO- http://web:5000
docker run --rm --network frontnet alpine:3.20 ping -c 2 redis
docker rm -f web redis
docker network rm backnet frontnet
docker volume rm compteur redis-data
```

![frontnet et nettoyage](captures/tp2-04b-frontnet-nettoyage.jpg)

---

# Bonus : déployer monapp avec Docker Swarm

Fichier : [`bonus-swarm/docker-stack.yml`](bonus-swarm/docker-stack.yml). Il reprend l'architecture de l'atelier 2, partie 4.

```powershell
docker tag monapp:3.0 tayssirafli/monapp:3.0
docker push tayssirafli/monapp:3.0
docker swarm init
cd bonus-swarm
docker stack deploy -c docker-stack.yml monapp
docker stack services monapp
curl.exe -s http://localhost:8080        # à répéter plusieurs fois
docker service scale monapp_web=5
docker stack rm monapp
docker swarm leave --force
```

Résultat :
- `monapp_web` a 3 répliques sur 3, et `monapp_redis` 1 sur 1.
- Les visites sont servies par trois conteneurs différents (`322908df6e0b`, `dfaa7fdb015b`, `bbe7beb70500`), et le compteur reste commun (1, 2, 3, 4).
- `docker service scale` passe ensuite le service à 5 répliques.

![swarm](captures/bonus-swarm.jpg)

### Mes choix

| Choix | Raison |
|---|---|
| **`docker stack deploy`** avec un fichier au format Compose | Le fichier décrit exactement l'architecture de l'atelier 2 (web, redis, backnet, redis-data). La section `deploy:` ajoute ce qui est propre à Swarm. |
| **Image `tayssirafli/monapp:3.0` sur Docker Hub** | Dans un cluster, chaque nœud doit pouvoir télécharger l'image, et Swarm ignore `build:`. On réutilise donc le registry vu en partie 9 de l'atelier 1. |
| **3 répliques pour `web`** | L'application est *sans état* : le compteur est dans Redis, donc on peut la dupliquer. Le *routing mesh* de Swarm répartit les requêtes arrivant sur le port 8080. |
| **1 seule réplique pour `redis`**, placée sur le manager | Redis a un état. Plusieurs copies auraient chacune leur propre compteur. La contrainte `node.role == manager` garde Redis sur le nœud où se trouve le volume `redis-data`. |
| **Réseau `overlay` nommé `backnet`** | C'est l'équivalent multi-machines du réseau de l'atelier 2. `web` trouve toujours `redis` par son nom grâce au DNS de Docker. |
| **Pas de port publié pour `redis`** | Comme dans l'atelier 2 (question 10), seule l'application a besoin de parler à la base. |
| **`update_config` (1 à la fois, 5 s) et `restart_policy`** | Mise à jour progressive sans coupure, et redémarrage automatique d'une réplique en panne. |
| **Un seul nœud (Docker Desktop)** | C'est suffisant pour l'atelier. On ajouterait d'autres machines avec `docker swarm join`. |

---

# Publication du dépôt sur GitHub

Dépôt : https://github.com/tayssirafli972-a11y/docker-ateliers

1. Sur https://github.com/new, créer le dépôt `docker-ateliers`, en **Public**, sans README, sans `.gitignore` et sans licence.
2. Enregistrer et envoyer le projet :

```powershell
git add .
git commit -m "Livrable ateliers Docker"
git remote add origin https://github.com/tayssirafli972-a11y/docker-ateliers.git
git push -u origin main
```

3. Vérifier sur GitHub que le README et les captures s'affichent, et que le dépôt est **Public**.
4. Déposer le lien sur Moodle avant le **dimanche 27 décembre 2026 à 23 h 59**.
