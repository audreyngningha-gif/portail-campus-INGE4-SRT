PROJET DOCKER COMPOSE : DÉPLOIEMENT D’UN PORTAIL CAMPUS ET TEST DES PANNES

Groupe : 11
Filière : INGE4 SRT

Membres du groupe :

- PAMENI Michel Durand
- MACHEU Sandra
- NGNINGHA Audrey

---

1. Présentation du projet

Ce projet consiste à déployer un portail web de campus à l’aide de Docker Compose et à tester le comportement de l’architecture lorsqu’une panne survient sur certains services.

L’objectif est de mettre en place une architecture composée de plusieurs conteneurs Docker qui communiquent entre eux à travers des réseaux isolés.

Le projet permet notamment de comprendre :

- La conteneurisation avec Docker.
- L’orchestration de plusieurs services avec Docker Compose.
- L’utilisation d’un reverse proxy Nginx.
- La répartition de charge entre deux serveurs web.
- L’isolation des services à travers plusieurs réseaux.
- La gestion d’une base de données persistante.
- La simulation et la gestion des pannes.

2. Architecture du projet

L’architecture repose sur cinq services principaux :

1. Gateway : reverse proxy Nginx qui reçoit les requêtes des utilisateurs et les redirige vers les services appropriés.
2. Web-a : premier serveur web du portail campus.
3. Web-b : deuxième serveur web utilisant la même image Docker que Web-a.
4. Adminer : interface web permettant d’administrer la base de données.
5. DB : serveur de base de données MariaDB.

Schéma logique de l’architecture

                    UTILISATEUR
                         |
                         |
                 localhost:8080
                         |
                         |
                   +-----------+
                   |  GATEWAY  |
                   |   NGINX   |
                   +-----------+
                     /       \
                    /         \
                   /           \
             WEB_NET          ADMIN_NET
              /   \               |
             /     \              |
        +-------+ +-------+   +---------+
        | WEB-A | | WEB-B |   | ADMINER |
        +-------+ +-------+   +---------+
                                  |
                                  |
                               DATA_NET
                                  |
                             +----------+
                             |    DB    |
                             | MARIADB  |
                             +----------+
                                  |
                              DB_DATA
                           (Volume Docker)

Les réseaux Docker

Trois réseaux sont utilisés pour isoler les communications :

- web_net : relie le gateway, web-a et web-b.
- admin_net : relie le gateway et Adminer.
- data_net : relie Adminer et la base de données.

Cette organisation permet de limiter les communications entre les différents services.

Le gateway et la base de données ne partagent aucun réseau directement.

3. Description des services

Service| Image / Construction| Rôle
gateway| nginx:1.27.3-alpine| Reverse proxy
web-a| portail-campus:1.0| Serveur web 1
web-b| portail-campus:1.0| Serveur web 2
adminer| adminer:4.8.1| Administration de la base
db| mariadb:11.4.5| Base de données

Les deux serveurs web utilisent la même image Docker : "portail-campus:1.0".

Le fichier "X-Served-By" permet d'identifier le serveur qui a répondu à une requête.

4. Accès aux services

Après le démarrage du projet, les adresses suivantes sont utilisées :

- Portail campus : http://localhost:8080/
- Interface Adminer : http://db.localhost:8080/
- Endpoint de santé : http://localhost:8080/sante

Seul le service gateway expose un port sur la machine hôte :

"127.0.0.1:8080:80"

Les autres services ne publient pas directement leurs ports sur la machine hôte.

5. Structure du projet

portail-campus-INGE4-SRT/
│
├── compose.yaml
├── .env.example
├── .gitignore
├── README.md
│
├── portail/
│   ├── Dockerfile
│   ├── index.html
│   └── default.conf
│
└── proxy/
    └── default.conf

Description des fichiers

- "compose.yaml" : définit les services, les réseaux, les volumes et les paramètres de démarrage.
- ".env.example" : contient un exemple des variables d’environnement nécessaires à MariaDB.
- ".gitignore" : empêche notamment l’envoi du fichier ".env" sur GitHub.
- "portail/Dockerfile" : permet de construire l’image des serveurs web.
- "portail/index.html" : contient la page d’accueil du portail.
- "portail/default.conf" : configure Nginx sur les serveurs web.
- "proxy/default.conf" : configure le reverse proxy et la répartition de charge.

6. Installation et démarrage du projet

Prérequis

- Docker Desktop installé et fonctionnel.
- Docker Compose disponible.
- Git installé.
- Une connexion Internet pour récupérer les images Docker.

Étape 1 : Récupération du projet

Cloner le dépôt GitHub :

git clone https://github.com/audreyngningha-gif/portail-campus-INGE4-SRT.git

Entrer dans le dossier :

cd portail-campus-INGE4-SRT

Étape 2 : Configuration des variables d’environnement

Créer le fichier ".env" à partir du modèle :

Sous Linux :

cp .env.example .env

Sous Windows PowerShell :

Copy-Item .env.example .env

Modifier ensuite les mots de passe dans le fichier ".env".

Important : le fichier ".env" contient les informations sensibles et ne doit pas être publié sur GitHub.

Étape 3 : Construction et démarrage

Construire l’image et démarrer les services :

docker compose up -d --build

Étape 4 : Vérification des conteneurs

docker compose ps

Pour consulter les journaux :

docker compose logs -f

Pour consulter les journaux du gateway :

docker compose logs gateway

7. Noms des conteneurs générés

Le projet utilise le nom Compose "portail-campus".

Les noms réels des conteneurs générés sont donc :

Service| Nom du conteneur
gateway| portail-campus-gateway-1
web-a| portail-campus-web-a-1
web-b| portail-campus-web-b-1
adminer| portail-campus-adminer-1
db| portail-campus-db-1

Les commandes Docker Compose utilisent les noms des services ("gateway", "web-a", "web-b", "adminer", "db") et non les noms complets des conteneurs.

8. Tests de validation

Les tests suivants permettent de vérifier le fonctionnement de l’architecture.

Remarque : les tests doivent être exécutés et les résultats réels ajoutés avant de déclarer leur validation.

Test A : Démarrage des services

Objectif : vérifier que les cinq services démarrent correctement.

Commande :

docker compose up -d --build

Vérification :

docker compose ps

Résultats attendus :

- Les cinq services sont démarrés.
- MariaDB devient healthy.
- Le portail est accessible.
- Adminer est accessible.
- Web-a et Web-b utilisent la même image.

Pour comparer les identifiants des images :

docker inspect portail-campus-web-a-1 --format '{{.Image}}'

docker inspect portail-campus-web-b-1 --format '{{.Image}}'

Les deux identifiants d’image doivent être identiques.

Preuve du test A : à ajouter.

Test B : Répartition de charge

Objectif : vérifier que les requêtes sont réparties entre web-a et web-b.

Sous Windows PowerShell, exécuter plusieurs fois :

1..10 | ForEach-Object { curl.exe -s -I http://localhost:8080/ | Select-String "X-Served-By" }

Résultats attendus :

- Certaines requêtes sont traitées par web-a.
- D’autres requêtes sont traitées par web-b.
- Les journaux du gateway permettent d'observer les serveurs sollicités.

Commande :

docker compose logs gateway

Preuve du test B : à ajouter.

Test C : Vérification de l’isolation réseau

Objectif : vérifier que les services communiquent uniquement à travers les réseaux prévus.

Afficher les réseaux :

docker network ls

Les réseaux générés sont :

- "portail-campus_web_net"
- "portail-campus_admin_net"
- "portail-campus_data_net"

Afficher les conteneurs associés à un réseau :

docker network inspect portail-campus_web_net

docker network inspect portail-campus_admin_net

docker network inspect portail-campus_data_net

Résultats attendus :

- Le gateway est connecté à web_net et admin_net.
- Web-a et web-b sont connectés à web_net.
- Adminer est connecté à admin_net et data_net.
- La base de données est connectée uniquement à data_net.
- Le gateway et la base de données ne partagent aucun réseau.

Vérifier les ports publiés :

docker compose ps

Seul le gateway doit publier le port 8080 sur la machine hôte.

Preuve du test C : à ajouter.

Test D : Simulation de panne du serveur Web

Objectif : vérifier que le portail reste accessible lorsqu’un serveur web tombe en panne.

Arrêter web-a :

docker compose stop web-a

Effectuer plusieurs requêtes :

1..5 | ForEach-Object { curl.exe -s -I http://localhost:8080/ | Select-String "HTTP/|X-Served-By" }

Résultat attendu :

- Le portail reste accessible.
- Les requêtes sont traitées par web-b si le mécanisme de reprise du proxy fonctionne comme prévu.

Redémarrer web-a :

docker compose start web-a

Vérifier de nouveau la répartition de charge.

Preuve du test D : à ajouter.

Test E : Simulation de panne de la base de données

Objectif : vérifier le comportement de l’architecture lorsque MariaDB est indisponible.

Arrêter la base de données :

docker compose stop db

Résultats attendus :

- La connexion à Adminer ne permet plus d'accéder à la base.
- Le portail web reste accessible.
- L'endpoint "/sante" reste accessible.

Tester l'endpoint :

curl.exe -i http://localhost:8080/sante

Redémarrer la base de données :

docker compose start db

Vérifier son état :

docker compose ps

Attendre que MariaDB redevienne healthy.

Preuve du test E : à ajouter.

Test F : Persistance des données

Objectif : vérifier que les données de la base sont conservées après un redémarrage des conteneurs.

1. Accéder à Adminer.
2. Se connecter à MariaDB avec les identifiants définis dans ".env".
3. Sélectionner la base de données "campus".
4. Créer une table de test.
5. Insérer une donnée contenant le texte "Groupe 11".
6. Arrêter les conteneurs :

docker compose down

7. Redémarrer le projet :

docker compose up -d

8. Retourner dans Adminer et vérifier que la table et les données sont toujours présentes.

Résultat attendu : les données restent disponibles grâce au volume Docker nommé "portail-campus_db_data".

Attention : la commande suivante supprime également les volumes associés au projet et donc les données persistantes :

docker compose down -v

Preuve du test F : à ajouter.

9. Gestion des volumes

Le projet utilise un volume Docker nommé :

"portail-campus_db_data"

Ce volume permet de conserver les données MariaDB même lorsque les conteneurs sont supprimés puis recréés.

Cela permet de séparer les données persistantes du cycle de vie des conteneurs.

10. Sécurité et bonnes pratiques

Quelques mesures de sécurité sont appliquées :

- Les mots de passe sont placés dans un fichier ".env".
- Le fichier ".env" est exclu du dépôt GitHub.
- Le fichier ".env.example" sert de modèle de configuration.
- Les services sont isolés dans différents réseaux.
- Seul le reverse proxy expose un port sur la machine hôte.
- Les fichiers de configuration montés dans le gateway sont en lecture seule.

Pour une utilisation en production, il serait nécessaire de renforcer davantage la sécurité, notamment en utilisant des mots de passe robustes, en protégeant les accès à Adminer et en mettant en place une gestion adaptée des secrets.

11. Limites du projet

Le projet présente certaines limites :

- Il s’agit d’une architecture de démonstration locale.
- Le reverse proxy et les services dépendent d’une même machine hôte.
- Une panne de la machine hôte peut rendre tous les services indisponibles.
- La base de données n’est pas répliquée.
- Les mécanismes de reprise doivent être vérifiés par des tests réels.
- Les mots de passe d’exemple doivent être remplacés avant toute utilisation réelle.

12. Difficultés rencontrées

Les principales difficultés pouvant être rencontrées pendant la réalisation sont :

- L’installation et la configuration de Docker.
- La création des réseaux et la communication entre les conteneurs.
- La configuration du reverse proxy Nginx.
- La configuration des variables d’environnement.
- La gestion de la persistance des données.
- La simulation des pannes et la vérification de la reprise des services.

Les difficultés effectivement rencontrées et les solutions apportées seront précisées après les tests.

13. Répartition du travail

La répartition proposée au sein du groupe est la suivante :

PAMENI Michel Durand

- Organisation et documentation du projet.
- Rédaction du README.
- Présentation de l’architecture.
- Préparation des démonstrations et des preuves de validation.

Sandra

- Configuration de Docker Compose.
- Mise en place des réseaux.
- Configuration de MariaDB et des variables d’environnement.
- Gestion des volumes et tests associés.

Audrey

- Création de l’image Docker du portail.
- Configuration des serveurs web.
- Configuration du reverse proxy Nginx.
- Participation aux tests de répartition de charge et de panne web.

La répartition finale doit correspondre au travail réellement effectué par chaque membre.

14. Plan de démonstration

Pendant la présentation, le groupe peut suivre les étapes suivantes :

1. Présenter l’architecture générale.
2. Présenter les cinq services Docker.
3. Démarrer les conteneurs avec Docker Compose.
4. Accéder au portail campus.
5. Montrer la répartition de charge entre web-a et web-b.
6. Arrêter web-a et vérifier la continuité du service.
7. Présenter l’isolation des réseaux.
8. Arrêter la base de données et observer les conséquences.
9. Présenter la persistance des données après redémarrage.

15. Conclusion

Ce projet permet de mettre en pratique les notions de virtualisation légère, de conteneurisation, d’orchestration de services et d’administration réseau.

Grâce à Docker Compose, plusieurs services peuvent être déployés et administrés à partir d’une configuration centralisée.

L’utilisation de Nginx comme reverse proxy permet de centraliser les accès et de répartir les requêtes entre deux serveurs web. La séparation des réseaux améliore l’isolation des services, tandis que le volume Docker garantit la persistance des données de la base de données.

Enfin, les tests de panne permettent d’évaluer le comportement de l’architecture et de mieux comprendre les mécanismes de disponibilité et de reprise de service.

Groupe 11 – INGE4 SRT
