

# Architecture Microservices et Préparation du Pipeline DevOps
## Objectif
préparer la mise en place d'un pipeline DevOps à travers le déploiement et l'exécution d'une architecture microservices basée sur Spring Boot et Spring Cloud (vue en MPI1)
Cette activité permettra aux étudiants de (d') :
Utiliser Git et GitHub pour la gestion du code source.
Se rappeler du fonctionnement d'une architecture microservices et 
Se rappeler de la mise en œuvre un serveur de découverte de services avec Eureka.
Se rappeler de la configuration d'une passerelle d'accès avec Spring Cloud Gateway.
Construire des applications Java avec Maven.
Générer les fichiers exécutables JAR.
Vérifier la communication entre les différents microservices.
Préparer les étapes du pipeline DevOps : Build, Test, Package et Déploiement.
Préparer l'intégration future de Docker et des outils CI/CD.
Cette activité constitue la première étape vers la mise en œuvre d'une chaîne d'intégration et de déploiement continus (CI/CD).

### Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- Java JDK 17 ou version supérieure
- Apache Maven 3.9 ou version supérieure
- Git
- IntelliJ IDEA ou Visual Studio Code

# CODE
Développement des microservices :
Eureka-Service
Calculatrice-Service
CalculStatistique-Service
Gateway-Service

Dans votre cas, vous les avez développés l'année dernière.

Je vous les repartage via ce dépôt GitHub afin que vous puissiez les conserver dans votre espace, au cas où le travail réalisé l'année dernière aurait été perdu.


Avec IntelliJ IDEA : Ouvrir le projet puis exécuter la classe principale du microservice à l'aide du bouton Run.

Avec VS Code : installez les extensions suivantes : Extension Pack for Java ; Spring Boot Extension Pack ; Maven for Java

Sans IDE :

### Linux / macOS	
    ./mvnw clean install
    chmod +x mvnw ./mvnw spring-boot:run

  
### Windows (CMD)	
    mvnw.cmd clean install
    mvnw.cmd spring-boot:run
    
# BUILD
    mvn clean package
 Chaque étudiant construire le fichier JAR pour chaque microservice
des fichiers JAR seront créer
Par exemple : Calculatrice-Service-0.0.1-SNAPSHOT.jar
    
# TEST
   ## Lancer sans utilisation de conteneur
      Eureka-Service
        http://localhost:8761
                http://localhost:8084/api/calcul/somme?a=10&b=20
                
      Calculatrice-Service  
        Rappel : en local activer mysql et si le tableau /calculdb1 existe effacer le a chaque test
        http://localhost:8084/api/calcul/somme?a=10&b=20
        
    CalculStatistique-Service
        http://localhost:8083/api/stats/moyenne?a=10&b=20
    Gateway-Service
        http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20


# RELEASE
Chaque microservice doit contenir :

Le fichier JAR généré précédemment sera utilisé pour conteneuriser et déployer l'application à l'aide de Docker.
Créer un Dockerfile pour chaque microservice au même niveau que le pom.xml


   ## Lancer avec utilisation de conteneur
    Remarque :il faut activer docker   
   
   Il faut buileder les images, il faut utiliser Dockerfile

#### Exemple Dockerfile
    FROM eclipse-temurin:17-jdk
    WORKDIR /app
    COPY target/*.jar app.jar
    EXPOSE 8080
    ENTRYPOINT ["java","-jar","app.jar"]

#### Construction de l'image Docker
       docker build -t calculatrice-service .
       
#### Vérification de l'image
    docker images

### Mode Bridge
   
        docker network ls
        docker network create micro-net
        docker run -d --network micro-net --name eureka-server -p 8761:8761 eureka-service
    
   ####  Eureka-Service
        http://localhost:8761
   #### Calculatrice-Service   
      
    docker run -d --network micro-net --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=calculdb1 mysql:8.0
    
    docker run -d --network micro-net --name calculatrice-service -p 8084:8084 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/calculdb1?createDatabaseIfNotExist=true -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root calculatrice-service
      
        http://localhost:8084/api/calcul/somme?a=10&b=20
        
   #### CalculStatistique-Service
    docker run -d --network micro-net --name calculstatistique-service -p 8083:8083 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ calculstatistique-service
    
        http://localhost:8083/api/stats/moyenne?a=10&b=20
  ####  Gateway-Service

        docker run -d --network micro-net --name gateway-service -p 8181:8181 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ gateway-service
        
        http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20

        
        docker inspect gateway-service | findstr EUREKA  
        
        docker exec -it gateway-service printenv
        
        ajouter dans dockerfile de gateway
 ####
    eureka:
      client:
        service-url:
          defaultZone: http://localhost:8761/eureka/
        
        docker rm -f gateway-service
        docker ps -a
        docker rmi -f gateway-service
        docker image ls
       
       cd ga*
       mvn clean package -DskipTests
       dir target
       docker build -t gateway-service .
       docker image ls
    

        docker run -d --network micro-net --name gateway-service -p 8181:8181 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ gateway-service

        docker logs -f gateway-service

        http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20
        http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20

        http://localhost:8181/actuator/gateway/routes

#### Arrêter les conteneurs lancés manuellement
    docker rm -f gateway-service calculstatistique-service calculatrice-service mysql eureka-server
    


# DEPLOY
Le fichier docker-compose.yml est unique et placé à la racine.

## Exemple docker-compose.yml
    docker compose up -d
    
les conteneurs seront réellement lancés.

## d'autres cmd
    docker restart calculatrice-service
    docker exec -it gateway-service printenv
    docker compose logs gateway-service
    docker logs gateway-service
    docker compose build --no-cache gateway-service
    docker compose stop  
    docker compose down  



# PIPLINE CI/CD

# GitHub Actions permet d'automatiser les étapes précédentes : Build, Test, Release, Déploiement
## Remarque
À partir du pipeline DevOps

Dans GitHub Actions, GitLab CI ou Jenkins, le pipeline peut générer automatiquement :

la version du JAR
l'image Docker créée
les commandes de déploiement
les rapports de tests

et publier ces informations sous forme d'artefacts ou de pages web.


mvn test
→ docker build
→ docker push
→ docker compose up

# Deploy : docker-compose.yml à créer sur votre machine
    services:
        mysql:
            image: mysql:8.0
            container_name: mysql
        ports:
          - "3306:3306"
        environment:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: calculdb1

      eureka-server:
        image: zayanifss/eureka-service:latest
        container_name: eureka-server
        ports:
          - "8761:8761"

      calculatrice-service:
        image: zayanifss/calculatrice-service:latest
        container_name: calculatrice-service
        ports:
          - "8084:8084"
        depends_on:
          - mysql
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
          SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/calculdb1?createDatabaseIfNotExist=true
          SPRING_DATASOURCE_USERNAME: root
          SPRING_DATASOURCE_PASSWORD: root

      calculstatistique-service:
        image: zayanifss/calculstatistique-service:latest
        container_name: calculstatistique-service
        ports:
          - "8083:8083"
        depends_on:
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/

      gateway-service:
        image: zayanifss/gateway-service:latest
        container_name: gateway-service
        ports:
          - "8181:8181"
        depends_on:
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/

docker compose up -d

OU BIEN 

a tester 
Eureka : http://localhost:8761
http://localhost:8084/api/calcul/somme?a=125&b=100)
http://localhost:8083/api/stats/moyenne?a=15&b=16


# OPERATE
Une fois l'application déployée, il faut l'exploiter :
démarrage
arrêt
redémarrage
consultation des logs

## Exemples :
    docker compose ps
    docker compose logs
    docker compose restart

# MONITOR
Actuator fournit les métriques et informations de santé nécessaires au monitoring et à l'exploitation DevOps.


===========================================
/actuator/info

Permet de savoir :

quelle version est déployée ;
quel service est exécuté ;
quelle équipe en est responsable.


================================
/actuator/health

/actuator/metrics

métriques techniques


http://localhost:8083/actuator/prometheus


et stocke les métriques dans une base de séries temporelles.

Pour cela, on ajoute généralement :

dans les 2 pom.xml
<dependency>
<groupId>io.micrometer</groupId>
<artifactId>micrometer-registry-prometheus</artifactId>
</dependency>


http://localhost:8083/actuator/prometheus

Prometheus joue le rôle d'observateur :

Rôle de Grafana

Grafana se connecte à Prometheus et affiche :

Configurer prometheus.yml

Vous devez ajouter vos microservices dans la section scrape_configs.


scrape_configs:

  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9091"]

  - job_name: "statistique-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["localhost:8083"]

  - job_name: "calculatrice-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["localhost:8084"]


C:\Users\Corinne_Amel_Zayani\outils\prometheus-3.16.0.windows-amd64>.\prometheus.exe --web.listen-address=:9091

http://localhost:9091/query
http://localhost:9091/targets


http://localhost:9092/graph


Dans la zone Expression, tapez :up


oU

prometheus.exe --config.file=prometheus.yml
==========================================


Installation de Grafana

https://grafana.com/grafana/download?platform=windows

Téléchargez Grafana Windows.
Décompressez-le ou installez-le.
Lancez : grafana-server.exe



J ai pas installer Grafana je vais utilise docker
======================

Par défaut Grafana écoute sur : http://localhost:3000

Connexion :

user : admin
password : admin

passwordNew :adminNew



========================


Vous n'installez ni Prometheus ni Grafana sur Windows.

Shell
docker run -d --name prometheus -p 9091:9090 prom/prometheus
Shell
docker run -d --name grafana -p 3000:3000 grafana/grafana

http://localhost:3000
http://localhost:3000


=================

Étape 4 : Ajouter Prometheus dans Grafana

Dans votre écran Grafana :

Connections
Add new connection
Rechercher Prometheus
Add new data source


 

si Grafana est installé directement sur Windows.


http://localhost:9091



si Grafana est dans Docker.

http://host.docker.internal:9091



==============

Étape 5 : Créer un Dashboard
Dashboards → Create Dashboard

Cliquez sur le grand cadre à droite contenant un + bleu :

Panel
Drag or click to add a panel
Add Visualization
Choisir Prometheus

Cliquez sur Code (en bas à droite de la zone de requête).
Une zone de texte va apparaître.
Saisissez : up

==================


Remplacez :
New panel

par :
Disponibilité des microservices

Puis cliquez sur Save.

==================================
Cliquez sur :

Back

puis :
add panel

Add visualization

requête / jvm_memory_used_bytes

Titre : Mémoire JVM utilisée


=========================

Ajoutez un troisième panneau : Threads actifs
PromQL
jvm_threads_live_threads

Titre : Threads JVM

