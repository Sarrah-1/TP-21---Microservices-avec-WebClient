# TP 21 - Microservices avec WebClient

Prérequis : Java 17+, Maven, MySQL (3306, root, mot de passe vide), Postman ou curl.
Importer chaque dossier comme projet Maven (IntelliJ / Eclipse).

## Ordre de lancement
1. eureka-server (8761)  -> http://localhost:8761
2. service-client (8081)
3. service-car (8082)
(ligne de commande : mvn spring-boot:run dans chaque dossier)

## Scénario de test
POST http://localhost:8081/api/clients   {"nom":"Salma","age":22}
GET  http://localhost:8081/api/clients
GET  http://localhost:8082/api/test/client/1
POST http://localhost:8082/api/cars      {"marque":"Toyota","modele":"Yaris","clientId":1}
GET  http://localhost:8082/api/cars
GET  http://localhost:8082/api/cars/byClient/1

## ScreenShots
<img width="515" height="230" alt="Capture d&#39;écran 2026-12-20 015552" src="https://github.com/user-attachments/assets/48ab94b4-0dab-425c-802f-ab16c1b9144c" />
