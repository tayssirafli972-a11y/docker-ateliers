# Réponses aux questions des TP

Les valeurs « À noter » viennent de mon exécution des TP. Les captures correspondantes sont dans le dossier [captures](captures).

---

## TP 1 — Construire, optimiser et publier ses images

### Valeurs « À noter »

| Élément | Valeur relevée |
|---|---|
| Message affiché par l'application | `Bonjour depuis le conteneur c477e682cbc6 (version 1.0)` |
| Instruction qui produit la couche la plus lourde | La couche de base Debian (`# debian.sh …`, 87,7 MB), qui vient de `python:3.12-slim`. Parmi mes propres instructions : `RUN pip install` (15,3 MB). |
| Taille de `couches:trois` / `couches:un` | 165 MB / 130 MB sur le disque (48,3 MB / 32,9 MB de contenu) |
| Durée du build et étapes non CACHED (après « Salut ») | 6,4 s ; étapes `COPY . .` et `RUN pip install` rejouées |
| Durée du second build (Dockerfile réordonné) | 0,4 s ; seule la dernière `COPY . .` est rejouée |
| Outil(s) disponible(s) | Seulement `python` (`/usr/local/bin/python`) |
| Temps avant `(unhealthy)` | 15 secondes |
| Taille de `hello:simple` / `hello:multi` | 1,31 GB / 11 MB (319 MB / 4,04 MB de contenu) |
| Nom complet de l'image publiée | `docker.io/tayssirafli/monapp:1.1` (puis `docker.io/tayssirafli/monapp:1.2`) |

### Tableau de la partie 3

| Commande tapée | Commande prédite | Résultat observé |
|---|---|---|
| `docker run --rm monping` | `ping -c 3 127.0.0.1` | 3 réponses de 127.0.0.1, 0 % de perte |
| `docker run --rm monping 8.8.8.8` | `ping -c 3 8.8.8.8` | 3 réponses de 8.8.8.8, 0 % de perte |
| `docker run --rm --entrypoint echo monping salut` | `echo salut` | `salut` |

### Questions

**Q1.** Non. `docker build` n'envoie au moteur que le contenu du dossier indiqué par le point (le *build context*, ici `app`). Un `requirements.txt` placé dans `tp-docker` ne serait pas envoyé : `COPY` ne le trouverait pas, `pip install` échouerait et la construction de l'image échouerait.

**Q2.** Non. Avec `127.0.0.1`, Flask n'accepterait que les connexions venant de l'intérieur du conteneur. Le `curl` vient de mon poste, donc de l'extérieur : la connexion transmise par `-p` serait refusée. `0.0.0.0` accepte les connexions venant de toutes les interfaces.

**Q3.** Non, le `curl` a échoué. C'est l'option `-p` de `docker run` qui crée le passage entre le poste et le conteneur. `EXPOSE` n'est qu'une information enregistrée dans l'image (`map[5000/tcp:{}]`) : elle documente le port utilisé par l'application.

**Q4.** Toute personne qui peut récupérer l'image (par exemple sur Docker Hub) peut lire la variable avec `docker inspect` ou `docker history`. Le mot de passe est enregistré en clair dans l'image : c'est une fuite de secret. Il faut le passer au lancement (`-e`, fichier `.env` exclu de l'image, ou *secrets*).

**Q5.** Elle affiche `salut`. Sans `ENTRYPOINT`, ce qu'on tape après le nom de l'image remplace **tout** le `CMD` : la commande devient `echo salut`. Dans la ligne 2 du tableau, `ENTRYPOINT ["ping","-c","3"]` restait fixe et seul l'argument par défaut (`CMD`) était remplacé par `8.8.8.8`.

**Q6.** Seulement dans le conteneur `cow`, dans sa couche d'écriture. Les couches de l'image sont en lecture seule. Grâce au *copy-on-write*, `/etc/issue` a d'abord été copié dans la couche d'écriture de `cow`, puis modifié. Un autre conteneur lancé depuis `monapp:1.0` aura le fichier `/etc/issue` d'origine, sans la ligne « modif ».

**Q7.** `docker start` relance le **même** conteneur : sa couche d'écriture, qui contient `note.txt`, existe toujours. `docker run` crée un **nouveau** conteneur, avec une couche d'écriture vide. La couche de `cow` a disparu avec `docker rm`. Pour conserver des données (par exemple une base de données), il faut les écrire dans un **volume Docker** (ou un bind mount), qui existe indépendamment des conteneurs.

**Q8.** `couches:trois` est la plus grosse (165 MB contre 130 MB). La liste des paquets est ajoutée dans la couche de `apt-get update`. Le `rm -rf` de la couche suivante ne fait que la masquer : une couche déjà créée ne peut plus être modifiée, donc les fichiers occupent toujours de la place. Dans `Dockerfile.un`, le téléchargement et la suppression ont lieu dans la **même** instruction `RUN` : les fichiers supprimés n'entrent dans aucune couche.

**Q9.** Les instructions `RUN` s'exécutent au moment du `docker build`, une seule fois. L'instruction `CMD` s'exécute à chaque `docker run`, donc deux fois ici. C'est pourquoi aucune ligne d'`apt-get` n'apparaît.

**Q10.** `ADD` a automatiquement **extrait** l'archive : `/avec-add` contient `hello.txt`. On conseille `COPY`, car son comportement est simple et prévisible. Ce comportement automatique et caché de `ADD` peut surprendre la personne qui lit le Dockerfile. On réserve donc `ADD` au cas où l'on veut justement extraire une archive.

**Q11.** Oui. `COPY . .` est placé **avant** `RUN pip install`. Modifier `app.py` change le résultat de `COPY . .`, et dès qu'une étape change, toutes les suivantes sont réexécutées : `pip install` est donc rejoué alors que `requirements.txt` n'a pas changé.

**Q12.** Le second build est le plus rapide (0,4 s contre 6,4 s) : `pip install` est resté en cache, et seule la dernière `COPY` a été rejouée. Règle : on place **en haut** les instructions qui changent **rarement**, et **en bas** celles qui changent **souvent**.

**Q13.**
1. Le *build context* est plus léger et l'image plus petite : pas de `.git`, `__pycache__` ni `*.pyc`.
2. C'est plus sûr : le fichier `.env`, qui contient souvent des mots de passe, n'entre pas dans l'image.

En bonus, modifier ces fichiers ne casse plus le cache de `COPY . .`.

**Q14.** 3 échecs (`--retries=3`) × 5 s entre deux tests (`--interval=5s`) = 15 s. La colonne STATUS montre que le conteneur n'a **pas** été redémarré : il est toujours `Up`, mais `(unhealthy)`. Docker seul se contente de **signaler** le problème, il ne le répare pas. Il faut un orchestrateur (comme Swarm) ou une intervention humaine.

**Q15.** Si un pirate prend le contrôle de l'application, il obtient les droits de l'utilisateur qui la fait tourner. Avec `appuser`, il ne peut pas installer de logiciels, modifier les fichiers système ou tenter facilement de s'échapper vers la machine hôte. C'est le principe du **moindre privilège** : on limite les dégâts possibles.

**Q16.** Docker a gardé le **dernier** `HEALTHCHECK` : `docker inspect` n'affiche que le test Python. Conclusion : un Dockerfile ne peut avoir qu'un seul `HEALTHCHECK` effectif, et chaque nouvelle instruction remplace la précédente (comme pour `CMD`).

**Q17.** `hello:simple` fait 1,31 GB, contre 11 MB pour `hello:multi`. `hello:simple` contient toujours l'image `golang:1.22` complète : le compilateur Go, les bibliothèques et un système Debian, qui ne servent plus à l'exécution. `hello:multi` part de `scratch` (image vide) et ne contient **que** le binaire compilé `/hello`.

**Q18.** L'image finale est construite à partir de `scratch`, qui est vide : il n'y a pas de `sh` (`executable file not found`). Un pirate qui entrerait dans ce conteneur n'aurait aucune commande à sa disposition : pas de shell, pas de `ls`, pas de `curl`. C'est un **avantage** pour la sécurité, car la surface d'attaque est minimale. Le seul inconvénient est que le débogage devient plus difficile.

**Q19.** Alpine utilise BusyBox (des commandes simplifiées, dont les options diffèrent, comme `ls --version`) et la bibliothèque C **musl** au lieu de **glibc**. Un programme Python qui fonctionne dans `python:3.12-slim` peut donc échouer dans `python:3.12-alpine` :
- certaines bibliothèques Python compilées (*wheels*) sont prévues pour glibc et doivent être recompilées pour musl (ou ne fonctionnent pas) ;
- les scripts qui appellent des commandes du système peuvent aussi se comporter différemment.

**Q20.** Pour `monapp`, je choisis **`python:3.12-slim`** (179 MB), qui est un bon compromis :
- elle est beaucoup plus petite que `python:3.12` (1,64 GB) ;
- elle garde glibc et les outils Debian, donc il n'y a pas de risque d'incompatibilité comme avec Alpine. Alpine est plus petite (74,9 MB), mais elle est plus risquée pour les dépendances Python compilées.

**Q21.** Les deux identifiants sont **identiques** (`228d70de7ef7`). `docker tag` n'a pas copié l'image : il a seulement ajouté un second nom pointant vers la même image.

**Q22.** Docker Hub possédait déjà toutes les couches communes (l'image de base `python:3.12-slim`, `pip install`, le code). Une couche est identifiée par son contenu : seules les couches nouvelles sont envoyées.
- Pour le registry, il y a moins de stockage, car les couches sont partagées entre les versions.
- Pour les machines qui téléchargent l'image, le téléchargement est plus rapide : seules les couches qui leur manquent sont transférées.

**Q23.** Créer un tag `1.2` garde la version `1.1` intacte : si la `1.2` contient un bug, on peut revenir immédiatement à `1.1`. On sait aussi exactement quelle version tourne. `latest` change à chaque publication : en production, un redémarrage ou un nouveau serveur pourrait télécharger une version différente sans qu'on l'ait décidé. Le déploiement n'est alors plus reproductible, et le retour arrière est difficile.

---

## TP 2 — Conserver les données et connecter les conteneurs

### Valeurs « À noter »

| Élément | Valeur relevée |
|---|---|
| Numéro de visite après recréation de `web` | 3 |
| Ligne affichée par `web2` | `Conteneur 77468c34bab3 (version 2.0) : visite n° 4` |
| Valeur affichée par alpine | 4 |
| Texte affiché (bind mount) | `Version 2 de mon site` |
| Adresse IP de `a1` | 172.17.0.2 |
| Numéro de visite après recréation de `redis` | 3 |

### Questions

**Q1.** Le fichier `compteur.txt` est enregistré dans le volume **`compteur`**, branché sur `/data` avec `-v compteur:/data`. Un volume est un espace de stockage géré par Docker et indépendant des conteneurs : `docker rm` supprime le conteneur et sa couche d'écriture, mais pas le volume.

**Q2.** Non, le nom est différent (`77468c34bab3` pour `web2`, contre `2103303fac2e` pour `web`) : ce sont deux conteneurs distincts. Mais le numéro continue (visite n° 4), car les deux conteneurs sont branchés sur le **même volume** et lisent et écrivent donc le même fichier `compteur.txt`.

**Q3.** « Supprimer un conteneur ne supprime pas **le volume (ni ses données)**. Pour effacer définitivement le compteur, il faudrait taper la commande **`docker volume rm compteur`**. »

**Q4.** Avec un bind mount, il n'y a pas de copie : le dossier `site` de mon poste est directement branché sur `/usr/share/nginx/html`. nginx lit le fichier en direct sur le disque du poste. Toute modification enregistrée dans VS Code est donc visible immédiatement, sans rebuild ni relance.

**Q5.** « Avec `:ro`, le conteneur peut **lire** les fichiers du dossier, mais il ne peut pas **les modifier, en créer ou en supprimer**. C'est utile pour un serveur web, qui a seulement besoin de **lire** ses pages. »

**Q6.** Non, pas par son nom (`bad address 'a1'`). Oui, par son adresse IP (2 paquets reçus sur 2).

**Q7.** `tpnet` est un réseau créé avec `docker network create` : sur ce type de réseau, Docker fournit un **DNS** qui traduit le nom d'un conteneur en adresse IP. Il vaut mieux utiliser un nom, car l'adresse IP d'un conteneur peut changer quand on le supprime puis le recrée. Le nom, lui, reste stable.

**Q8.** L'option **`-e REDIS_HOST=redis`** donne à l'application le nom du conteneur de la base. Comme `web` et `redis` sont sur le même réseau `backnet`, le **DNS intégré de Docker** traduit le nom `redis` en adresse IP.

**Q9.** Les données de Redis sont dans le volume **`redis-data`**, branché sur `/data` et rempli grâce à `--appendonly yes`. Supprimer le conteneur `redis` ne supprime pas le volume. Le nouveau conteneur, branché sur le même volume, retrouve la valeur 2, et la visite suivante donne 3.

**Q10.** Seul le conteneur `web` a besoin de parler à Redis, à travers le réseau `backnet`. Mon poste n'en a pas besoin. Ne pas publier le port de la base réduit la surface d'attaque : personne en dehors du réseau Docker ne peut se connecter directement à Redis, qui n'a ici pas de mot de passe.

**Question bonus.**
- `web` est branché sur `frontnet` **et** sur `backnet`, alors que `redis` est seulement sur `backnet`.
- Un conteneur de `frontnet` ne voit donc que `web` : le DNS de `frontnet` ne connaît pas `redis`.
- Intérêt : on isole la base de données. Les clients ne passent que par l'application, et une machine compromise côté clients ne peut pas atteindre directement la base.
