# Architecture microservices Spring Boot / Spring Cloud : conteneurisation avec Docker

Réalisé par **Zeineb740** (Docker Hub : **zeineb561**)

## Objectif
Exécuter une architecture microservices Spring Boot / Spring Cloud, puis la conteneuriser et la déployer avec Docker et Docker Compose, en préparation d'un pipeline DevOps (Build → Test → Release → Deploy).

## Architecture

| Microservice | Rôle | Port |
|---|---|---|
| Eureka-Service | Serveur de découverte des services | 8761 |
| Caculatrice-Service | Calculs (somme), stockage dans MySQL | 8084 |
| CalculStatistique-Service | Calculs statistiques (moyenne) | 8083 |
| Gateway-Service | Point d'entrée unique (Spring Cloud Gateway) | 8181 |
| MySQL | Base de données `calculdb1` | 3306 |

Tous les conteneurs communiquent sur le réseau Docker `micro-net` (mode bridge) et se trouvent par leur nom (`eureka-server`, `mysql`).

## Travail réalisé

### 1. Build et test sans conteneur
- Génération des JAR avec Maven : `mvn clean package -DskipTests`
- Lancement des 4 services avec `java -jar` et vérification des URL et de l'enregistrement dans Eureka.

### 2. Conteneurisation : Dockerfiles
Chaque microservice possède un Dockerfile **multi-stage** :
- étape 1 (`maven:3.9-eclipse-temurin-17`) : compilation du projet dans Docker ;
- étape 2 (`eclipse-temurin:17-jre`) : image légère contenant uniquement le JAR ;
- ajout de `EXPOSE` avec le port de chaque service.

### 3. Lancement manuel des conteneurs (mode bridge)
```
docker network create micro-net
docker run -d --network micro-net --name eureka-server -p 8761:8761 eureka-service
docker run -d --network micro-net --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=calculdb1 mysql:8.0
docker run -d --network micro-net --name calculatrice-service -p 8084:8084 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/calculdb1?createDatabaseIfNotExist=true -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root calculatrice-service
docker run -d --network micro-net --name calculstatistique-service -p 8083:8083 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ calculstatistique-service
docker run -d --network micro-net --name gateway-service -p 8181:8181 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ gateway-service
```

### 4. Déploiement avec Docker Compose
Améliorations apportées au `docker-compose.yml` :
- images nommées et versionnées `zeineb561/<service>:1.0` ;
- `healthcheck` sur MySQL + `depends_on: condition: service_healthy` : la Calculatrice ne démarre que lorsque la base est prête ;
- `restart: on-failure` sur les microservices ;
- configuration par variables d'environnement (URL d'Eureka, connexion MySQL), sans modifier le code Java ;
- activation de l'endpoint Actuator `/actuator/gateway/routes` sur la Gateway.

### 5. Publication des images sur Docker Hub
```
docker login -u zeineb561
docker compose push eureka-server calculatrice-service calculstatistique-service gateway-service
```
Images disponibles : https://hub.docker.com/u/zeineb561

## Lancer le projet

Option 1 : construire les images à partir du code
```
docker compose up -d --build
```

Option 2 : utiliser les images publiées sur Docker Hub
```
docker compose pull
docker compose up -d
```

## Tests

| Test | URL |
|---|---|
| Eureka | http://localhost:8761 |
| Calculatrice | http://localhost:8084/api/calcul/somme?a=10&b=20 |
| Statistique | http://localhost:8083/api/stats/moyenne?a=10&b=20 |
| Gateway → Calculatrice | http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20 |
| Gateway → Statistique | http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20 |
| Routes de la Gateway | http://localhost:8181/actuator/gateway/routes |

Dans Eureka, les instances apparaissent avec l'identifiant de leur conteneur (ex. `35db191ca2ac:Calculatrice-Service:8084`), ce qui prouve qu'elles tournent dans Docker.

## Exploitation
```
docker compose ps
docker compose logs gateway-service
docker compose restart
docker compose stop
docker compose down
```

## Conclusion

Ce travail a permis de passer d'une architecture microservices exécutée en local à une architecture entièrement conteneurisée et déployable avec une seule commande.

- Les quatre microservices (Eureka, Calculatrice, Statistique, Gateway) et la base MySQL fonctionnent dans des conteneurs Docker qui communiquent sur un réseau commun (`micro-net`).
- La communication entre les services a été vérifiée, directement et via la Gateway, et l'enregistrement dans Eureka montre les identifiants des conteneurs.
- Le `docker-compose.yml` rend le déploiement fiable : MySQL est vérifié par un `healthcheck` avant le démarrage de la Calculatrice, et les services redémarrent automatiquement en cas d'échec.
- Les images, nommées et versionnées (`zeineb561/<service>:1.0`), sont publiées sur Docker Hub : le projet peut être relancé sur n'importe quelle machine disposant de Docker, sans installer Java, Maven ni MySQL.

Les étapes Build, Test, Release et Deploy, réalisées ici manuellement, constituent la base d'un pipeline CI/CD qui pourra être automatisé avec GitHub Actions (`mvn test → docker build → docker push → docker compose up`).
