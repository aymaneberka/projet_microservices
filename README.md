# Projet microservices e-commerce

Ce dépôt contient un ensemble de microservices Spring Boot (Java 17) et une interface Angular pour un exemple de plateforme e-commerce. L'architecture repose sur Spring Cloud (Eureka, Gateway, Config Server) et un serveur de configuration local (`config-repo`).

## Modules
- **eureka-server** : serveur de découverte (port 8761).
- **config-server** : serveur de configuration Spring Cloud (port 8888) pointant vers le dossier `config-repo`.
- **api-gateway** : passerelle Spring Cloud Gateway exposant les routes vers les microservices (port 8080).
- **product-service** : gestion des produits, base H2 en mémoire (port 8081).
- **payment-service** : service de paiement (port 8082).
- **notification-service** : notifications par e-mail (port 8083). Les identifiants SMTP présents dans `config-repo/notification-service.properties` ne sont qu'un exemple et doivent être remplacés par des valeurs sûres.
- **order-service** : gestion des commandes avec circuit breaker vers le paiement (port 8084).
- **front-service** : front-end Spring MVC consommant les autres services (port 8085).
- **frontend** : application Angular consommant l'API Gateway via un proxy (`proxy.conf.json`).

## Prérequis
- Java 17 + Maven 3.9+
- Node.js 18+ et npm pour l'application Angular

## Démarrage rapide
1. **Positionner le dossier de configuration** : le `config-server` utilise un backend "native". Assurez-vous que `spring.cloud.config.server.native.search-locations` pointe vers le chemin absolu du dossier `config-repo` de ce projet, par exemple :
   ```bash
   export SPRING_CLOUD_CONFIG_SERVER_NATIVE_SEARCH_LOCATIONS=file:///workspace/projet_microservices/config-repo
   ```
2. **Lancer le serveur de configuration** :
   ```bash
   mvn -pl config-server spring-boot:run
   ```
3. **Lancer le serveur Eureka** :
   ```bash
   mvn -pl eureka-server spring-boot:run
   ```
4. **Démarrer les microservices et la passerelle** (chaque commande dans un terminal dédié) :
   ```bash
   mvn -pl product-service spring-boot:run
   mvn -pl payment-service spring-boot:run
   mvn -pl notification-service spring-boot:run
   mvn -pl order-service spring-boot:run
   mvn -pl api-gateway spring-boot:run
   mvn -pl front-service spring-boot:run
   ```
5. **Frontend Angular (optionnel)** :
   ```bash
   cd frontend
   npm install
   npm start   # ou ng serve --proxy-config proxy.conf.json
   ```

## URLs utiles
- Eureka Dashboard : http://localhost:8761/
- API Gateway : http://localhost:8080/
- Console H2 produits : http://localhost:8081/h2-console
- Console H2 commandes : http://localhost:8084/h2-console
- Front-service (Thymeleaf) : http://localhost:8085/
- Frontend Angular : http://localhost:4200/

## Développement
- Chaque service est un module Maven indépendant. Utilisez `mvn test` ou `mvn spring-boot:run` dans le module concerné.
- Les configurations centralisées se trouvent dans `config-repo/*.properties` ; toute modification nécessite un redémarrage du `config-server` et du service concerné.

