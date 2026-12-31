# TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

Implémentation complète et autonome du **TP 30 (Lab 273)** : mise en place d'une chaîne **CI/CD** bout en bout pour une application **Spring Boot** (`Point-of-sale`), de la compilation Maven jusqu'à la construction d'image Docker et au redéploiement automatique déclenché par **Webhook GitHub** via un tunnel HTTPS public.

- **Dépôt GitHub du TP** : https://github.com/nassim-lazaar/tp30-jenkins-cicd (branche `main`)
- **Projet de départ** : `https://github.com/lachgar/jenkins.git` (sous-dossier `POV-JAVA/`)

---

## Architecture du pipeline CI/CD

```text
GitHub (push sur main — nassim-lazaar/tp30-jenkins-cicd)
        │
        ▼ (Webhook HTTP POST -> /github-webhook/ | 200 OK)
Tunnel HTTPS public (ngrok / cloudflared -> localhost:8080)
        │
        ▼
Jenkins LTS 2.580.3 — Job Pipeline "my project"
        ├── 1. Git Clone           (clone de https://github.com/nassim-lazaar/tp30-jenkins-cicd.git)
        ├── 2. Build               (dir('POV-JAVA') -> mvn clean install avec Maven 3.9.6)
        ├── 3. Create Docker Image (dir('POV-JAVA') -> docker build -t lachgar/pos .)
        └── 4. Run                 (docker rm -f test-pos && docker run --name test-pos -d -p 8585:8282 lachgar/pos)
        │
        ▼
Conteneur Docker "test-pos" -> http://localhost:8585 (port interne 8282)
```

## Structure du dépôt

```text
.
├── .gitignore
├── Jenkinsfile
├── README.md
├── POV-JAVA/
│   ├── .gitignore
│   ├── Dockerfile
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/example/Point/of/sale/
│       │   │   ├── PointOfSaleApplication.java
│       │   │   └── controller/HelloController.java
│       │   └── resources/application.properties
│       └── test/
│           └── java/com/example/Point/of/sale/PointOfSaleApplicationTests.java
└── screenshots/
    ├── 01-jenkins-dashboard.png
    ├── 02-jenkins-maven-tool.png
    ├── 03-build-local-maven-docker.png
    ├── 04-pipeline-job-config.png
    ├── 05-pipeline-stage-view.png
    ├── 06-pipeline-console-output.png
    ├── 07-docker-container-running.png
    ├── 08-app-spring-boot-v1.png
    ├── 09-jenkins-github-plugin-url.png
    ├── 10-github-webhook-tunnel.png
    ├── 11-pipeline-webhook-build3.png
    └── 12-app-spring-boot-v2.png
```

## Environnement technique vérifié

| Composant | Version / Configuration |
| :--- | :--- |
| Système d'exploitation | Windows (Jenkins exécuté nativement + Docker Desktop Linux engine) |
| JDK | Eclipse Adoptium OpenJDK `21.0.13.1` LTS (bytecode cible Java `17`) |
| Spring Boot | `3.2.1` (`com.example:Point-of-sale:0.0.1-SNAPSHOT`) |
| Maven | `3.9.9` en local & outil Jenkins `maven` (`3.9.6`, installation automatique) |
| Docker Engine | `29.10.1` (`desktop-linux`, image de base `eclipse-temurin:17-jre`) |
| Jenkins | LTS `2.580.3` sur `http://localhost:8080/` (`80/80` plugins actifs) |
| Tunnel HTTPS Webhook | Commandes `ngrok` documentées + tunnel HTTPS `cloudflared` utilisé en direct (`trycloudflare.com`) |

---

## Partie A — Installation et démarrage de Jenkins

Jenkins LTS (`2.580.3`) est lancé nativement sous Windows avec OpenJDK 21 sur le port `8080` (`http://localhost:8080/`), ce qui permet au pipeline d'exécuter directement les commandes `bat`, `git` et `docker` de l'hôte.

- Compte administrateur configuré (aucun identifiant ni mot de passe exposé dans le dépôt).
- **80/80 plugins** actifs (`0` échec), incluant :
  - `workflow-aggregator` (Pipeline)
  - `git` & `github`
  - `pipeline-stage-view` (Stage View)
  - `github-pullrequest` `0.7.5` (*GitHub Integration*)

![Dashboard Jenkins](screenshots/01-jenkins-dashboard.png)

---

## Partie B — Configuration de l'outil Maven dans Jenkins

Dans **Manage Jenkins → Tools → Maven installations** :

- **Name** : `maven`
- **Install automatically** : coché
- **Version** : `3.9.6`

Lors du premier build (`#1`), Jenkins a automatiquement téléchargé et extrait `apache-maven-3.9.6-bin.zip` dans l'étape `Declarative: Tool Install`.

![Configuration de l'outil Maven 3.9.6 dans Jenkins](screenshots/02-jenkins-maven-tool.png)

---

## Partie C — Projet Spring Boot, build local Maven et image Docker

Le projet Spring Boot issu de `lachgar/jenkins` (branche `main`) réside dans le sous-dossier `POV-JAVA/` :

- **`POV-JAVA/pom.xml`** : Spring Boot `3.2.1`, `<java.version>17</java.version>`, dépendances `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `postgresql`, `lombok`, `spring-boot-starter-test`.
- **`PointOfSaleApplication.java`** : exclut `DataSourceAutoConfiguration.class` afin de démarrer sans base de données externe.
- **`application.properties`** : `server.port=8282`.
- **`HelloController.java`** : expose `GET /` (initialement `"Hello from spring boot application :)"`), `GET /user` (`"Users"`) et `GET /presentation` (`"presentation"`).
- **`POV-JAVA/Dockerfile`** :

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /App
COPY target/*.jar app.jar
EXPOSE 8282
ENTRYPOINT ["java","-jar","app.jar"]
```

### Vérification locale (`mvn clean install` & `docker build`)

```powershell
cd POV-JAVA
mvn -B clean install
docker build -t lachgar/pos .
docker run --name test-pos -d -p 8585:8282 lachgar/pos
```

Résultats réels observés :
- **Compilation & Tests** : `Tests run: 1, Failures: 0, Errors: 0, Skipped: 0` (`PointOfSaleApplicationTests`, compilation cible Java 17 sous OpenJDK `21.0.13.1`).
- **Artefact** : `POV-JAVA/target/Point-of-sale-0.0.1-SNAPSHOT.jar` (`45.35 Mo`), `BUILD SUCCESS` en `27.732 s`.
- **Image Docker** : `docker.io/lachgar/pos:latest` construite sans erreur à partir de `eclipse-temurin:17-jre`.

![Build local Maven et construction de l'image Docker](screenshots/03-build-local-maven-docker.png)

### Publication sur le dépôt GitHub personnel (Tâche 6)

Le projet autonome a été initialisé sur la branche `main` et publié sur GitHub :
- Commit initial `86cc4df` : `Initial TP 30 Spring Boot project with Dockerfile and Jenkinsfile`
- Commit `00fe54c` : `Update Jenkinsfile Git Clone URL to nassim-lazaar/tp30-jenkins-cicd`
- Dépôt public créé et poussé : `https://github.com/nassim-lazaar/tp30-jenkins-cicd`

---

## Partie D — Création du Pipeline Jenkins (`my project`)

Le job Pipeline **`my project`** (description : `CI/CD Spring Boot + Docker`) est configuré avec :

- **GitHub project** : `https://github.com/nassim-lazaar/tp30-jenkins-cicd/`
- **Build Triggers** : `GitHub hook trigger for GITScm polling`
- **Pipeline (`Jenkinsfile`)** :

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/nassim-lazaar/tp30-jenkins-cicd.git'
            }
        }

        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker build -t lachgar/pos .'
                }
            }
        }

        stage('Run') {
            steps {
                bat 'docker rm -f test-pos 2>nul || exit /b 0'
                bat 'docker run --name test-pos -d -p 8585:8282 lachgar/pos'
            }
        }
    }
}
```

> **Points techniques importants** :
> - Le `pom.xml` et le `Dockerfile` étant placés dans `POV-JAVA/`, les étapes `Build` et `Create Docker Image` s'exécutent dans `dir('POV-JAVA')`.
> - L'étape `Run` exécute `docker rm -f test-pos 2>nul || exit /b 0` avant `docker run` afin de remplacer proprement le conteneur existant lors des redéploiements successifs.

![Configuration du job Pipeline my project](screenshots/04-pipeline-job-config.png)

---

## Partie E — Exécution manuelle du Pipeline et vérification du déploiement

### 1. Vue des étapes (*Stage View*)

Les exécutions manuelles **Build `#1`** (`4m 53s`, incluant le premier téléchargement automatique de Maven `3.9.6`) et **Build `#2`** (`1m 18s`, sur le dépôt personnel `nassim-lazaar/tp30-jenkins-cicd`, commit `00fe54c`) ainsi que le **Build `#3`** automatique (Partie F) passent toutes les 4 étapes au vert :

| Build | Déclencheur | Commit / Source | Durée totale | Statut |
| :--- | :--- | :--- | :--- | :--- |
| `#1` | Manuel (`Build Now`) | `lachgar/jenkins` (`main`) + install Maven `3.9.6` | `4m 53s` | `SUCCESS` |
| `#2` | Manuel (`Build Now`) | `nassim-lazaar/tp30-jenkins-cicd` (`00fe54c`) | `1m 18s` | `SUCCESS` |
| `#3` | **Automatique (Webhook GitHub)** | `nassim-lazaar/tp30-jenkins-cicd` (`5641af9`) | `1m 10s` | `SUCCESS` |

![Stage View du job my project](screenshots/05-pipeline-stage-view.png)

### 2. Sortie console (*Console Output*)

La console Jenkins confirme l'exécution complète de `mvn clean install`, `docker build -t lachgar/pos .`, `docker run --name test-pos -d -p 8585:8282 lachgar/pos` et `Finished: SUCCESS`.

![Console Output du build réussi](screenshots/06-pipeline-console-output.png)

### 3. Vérification du conteneur Docker et des endpoints HTTP

Vérification via `docker ps` (`0.0.0.0:8585->8282/tcp`) et appels `curl` sur `http://localhost:8585/`, `/user` et `/presentation` :

![Conteneur Docker test-pos actif et tests curl](screenshots/07-docker-container-running.png)

### 4. Accès navigateur sur `http://localhost:8585` (version initiale v1)

![Application Spring Boot v1 sur http://localhost:8585](screenshots/08-app-spring-boot-v1.png)

---

## Partie F — Automatisation par Webhook GitHub et tunnel HTTPS

### 1. Exposition de Jenkins (`localhost:8080`) vers Internet

#### Commandes standard `ngrok` du TP 30

Pour exposer Jenkins avec **ngrok** (nécessite un compte ngrok et un `authtoken` personnel) :

```powershell
# Enregistrer le token ngrok en local (ne jamais committer ngrok.yml)
ngrok config add-authtoken <VOTRE_NGROK_AUTHTOKEN>

# Ouvrir le tunnel HTTPS vers Jenkins (port 8080)
ngrok http 8080
```

#### Tunnel HTTPS utilisé pour l'exécution en direct sur cette machine

Aucun `authtoken` ngrok n'étant configuré sur ce poste, le test en direct du Webhook GitHub a été réalisé de manière 100 % fonctionnelle et reproductible avec un tunnel HTTPS rapide **Cloudflare (`cloudflared`)** sans inscription, exécuté dans Docker :

```powershell
docker run -d --name tp30-tunnel cloudflare/cloudflared:latest tunnel --url http://host.docker.internal:8080
```

URL publique HTTPS obtenue en direct : `https://political-enable-beautifully-solved.trycloudflare.com` (redirigeant vers `http://localhost:8080`).

### 2. Plugin *GitHub Integration* & *Published Jenkins URL* (Tâches 15–16)

Dans **Manage Jenkins → System → GitHub Pull Requests** (plugin `github-pullrequest` `0.7.5`) :
- **Published Jenkins URL** : `https://political-enable-beautifully-solved.trycloudflare.com` (sans `/github-webhook/`).

![Configuration Published Jenkins URL dans Jenkins](screenshots/09-jenkins-github-plugin-url.png)

### 3. Configuration du Webhook GitHub (Tâche 14)

Webhook créé sur `nassim-lazaar/tp30-jenkins-cicd` (`id=732237949`) :
- **Payload URL** : `https://political-enable-beautifully-solved.trycloudflare.com/github-webhook/`
- **Content type** : `application/json`
- **Events** : `push` (`active: true`)
- **Livraisons vérifiées** :
  - Événement `ping` (delivery `3862728492344934400`) : **HTTP `200 OK`**
  - Événement `push` sur commit `5641af9` (delivery `3862729355639652352`) : **HTTP `200 OK`**

![Tunnel HTTPS actif et livraisons Webhook GitHub 200 OK](screenshots/10-github-webhook-tunnel.png)

### 4. Modification du code, push et déclenchement automatique (Tâches 17–18)

Modification de `POV-JAVA/src/main/java/com/example/Point/of/sale/controller/HelloController.java` :

```java
@GetMapping
public String hello(){
    return "Hello from New Test :)";
}
```

Commit et push sur `main` :
- Commit `5641af9` (`Update HelloController greeting to trigger Jenkins webhook (Tache 17)`) poussé sur `origin/main`.
- Le webhook GitHub a déclenché automatiquement le **Build `#3`** (`Started by GitHub push by nassim-lazaar`), terminé en **`1m 10s`** (`Finished: SUCCESS`) avec remplacement automatique du conteneur `test-pos` (`fe46ae94e427`).

![Build #3 déclenché automatiquement par GitHub push](screenshots/11-pipeline-webhook-build3.png)

### 5. Vérification de la nouvelle version déployée (v2)

Actualisation de `http://localhost:8585/` confirmant le déploiement automatique de la modification : **`Hello from New Test :)`**.

![Application Spring Boot v2 après redéploiement automatique](screenshots/12-app-spring-boot-v2.png)

---

## Sécurité et bonnes pratiques

- **Aucun secret versionné ni capturé** : aucun mot de passe Jenkins, token GitHub ou `authtoken` ngrok n'est présent dans les fichiers du dépôt ou les captures d'écran.
- **`.gitignore` propre** : exclut les répertoires de build (`target/`, `POV-JAVA/target/`), fichiers IDE, `.env`, `ngrok.yml` et clés privées.
- **Redéploiement idempotent** : l'étape `Run` supprime proprement toute instance précédente du conteneur `test-pos` avant de démarrer le nouveau conteneur sur le port `8585:8282`.
