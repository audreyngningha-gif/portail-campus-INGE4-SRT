# Portail Campus – Docker Compose

**Devoir pratique INGE4 SRT – Groupe 11**

## Membres
- PAMENI Michel Durand
- Sandra
- Audrey

## Présentation
Déploiement d'un portail campus avec cinq services : un reverse proxy Nginx (`gateway`), deux serveurs Web (`web-a`, `web-b`), Adminer et MariaDB. Le projet étudie la répartition de charge, l'isolation réseau, les pannes et la persistance des données.

## Architecture
```mermaid
flowchart TB
  U[Utilisateur] -->|localhost:8080| G[gateway Nginx]
  G --> A[web-a]
  G --> B[web-b]
  G --> AD[Adminer]
  AD --> DB[(MariaDB)]
  DB --- V[(Volume db_data)]
```

| Réseau | Services |
|---|---|
| web_net | gateway, web-a, web-b |
| admin_net | gateway, adminer |
| data_net | adminer, db |

`gateway` et `db` ne partagent aucun réseau. Seul `gateway` publie `127.0.0.1:8080:80`.

## Préparation et démarrage
Prérequis : Docker Desktop démarré et Docker Compose v2.

Créer le fichier local des secrets :
```powershell
Copy-Item .env.example .env
```
Modifier les mots de passe dans `.env`. Ne jamais publier `.env`.

```bash
docker compose config
docker compose build web-a
docker compose up -d
docker compose ps
docker compose exec gateway nginx -t
```

URLs :
- Portail : http://localhost:8080/
- Santé : http://localhost:8080/sante
- Adminer : http://db.localhost:8080/

## Tests à réaliser et preuves à insérer

> Ne pas déclarer les tests réussis avant de les avoir exécutés. Ajouter une capture pour chaque test et compléter le résultat observé.

### A — Construction et démarrage
```bash
docker compose config
docker compose build web-a
docker compose up -d
docker compose ps
docker inspect campus-web-a --format '{{.Image}}'
docker inspect campus-web-b --format '{{.Image}}'
```
Attendu : cinq services démarrés, MariaDB `healthy`, URLs fonctionnelles, même ID d'image pour web-a et web-b.
**Résultat :** À compléter. **Capture A :** À insérer.

### B — Répartition des requêtes
PowerShell :
```powershell
1..10 | ForEach-Object { curl.exe -s -D - http://localhost:8080/ -o NUL | Select-String "X-Served-By" }
```
```bash
docker compose logs gateway
```
Attendu : en-têtes `X-Served-By` montrant web-a et web-b ; journaux avec adresses amont.
**Résultat :** À compléter. **Capture B :** À insérer.

### C — Réseaux et ports
```bash
docker network ls
docker network inspect NOM_DU_RESEAU
docker port campus-gateway
docker port campus-db
```
Attendu : memberships conformes au tableau ; gateway et db sans réseau commun ; seul gateway publie le port hôte.
**Résultat :** À compléter. **Capture C :** À insérer.

### D — Panne de web-a
```bash
docker compose stop web-a
```
PowerShell :
```powershell
1..5 | ForEach-Object { curl.exe -s -D - http://localhost:8080/ -o NUL | Select-String "HTTP/|X-Served-By" }
```
Puis :
```bash
docker compose start web-a
```
Attendu : pendant l'arrêt de web-a, cinq réponses HTTP 200 avec `X-Served-By: web-b`; après redémarrage, les deux serveurs sont de nouveau utilisés.
**Résultat :** À compléter. **Capture D :** À insérer.

### E — Panne de MariaDB
```bash
docker compose stop db
```
Attendu : connexion Adminer à la base impossible ; portail et `/sante` restent accessibles.
```bash
curl.exe -i http://localhost:8080/
curl.exe -i http://localhost:8080/sante
docker compose start db
docker compose ps
```
Attendre le statut `healthy`, puis vérifier Adminer.
**Résultat :** À compléter. **Capture E :** À insérer.

### F — Persistance
Dans Adminer, se connecter avec le serveur `db`, la base `campus`, et les identifiants `MARIADB_USER` / `MARIADB_PASSWORD` du fichier `.env`. Exécuter :
```sql
CREATE TABLE verification (message VARCHAR(80));
INSERT INTO verification VALUES ('Groupe 11');
```
Puis :
```bash
docker compose down
docker compose up -d
```
Vérifier que la table et la ligne existent toujours.
**Résultat :** À compléter. **Capture F :** À insérer.

`docker compose down` conserve le volume nommé `db_data`. `docker compose down -v` supprime aussi les volumes du projet et donc les données persistées dans ce volume.

## Diagnostic
```bash
docker compose ps
docker compose logs --tail=100
docker compose logs gateway
docker compose logs db
docker compose exec gateway nginx -t
docker network ls
```

## Limites et amélioration
Le proxy `gateway` est un point de défaillance unique : s'il tombe, les deux interfaces ne sont plus accessibles par le point d'entrée. Une panne de l'hôte interrompt tous les services. Une amélioration serait de placer plusieurs proxys derrière un répartiteur externe, répartir les conteneurs sur plusieurs hôtes et organiser les sauvegardes de la base.

## Problème rencontré
À compléter avec un problème réellement rencontré, le symptôme, la commande de diagnostic, la cause et la solution. Ne pas inventer un incident.

## Répartition du travail proposée
- **Michel :** README, architecture, procédure de démarrage, preuves des tests, limites et coordination de la démonstration.
- **Sandra :** Compose, réseaux, MariaDB, variables d'environnement, volume, tests C/E/F.
- **Audrey :** Dockerfile, portail, reverse proxy, tests B/D.
Adapter cette répartition aux contributions réelles.

## Démonstration de 5 minutes
1. Présenter les cinq services et les trois réseaux.
2. Montrer le portail et les réponses `X-Served-By`.
3. Arrêter web-a et prouver que web-b répond.
4. Présenter Adminer et MariaDB.
5. Montrer la persistance après `down` puis `up -d`.
6. Chaque membre explique sa contribution réelle.

## État de validation
| Élément | État |
|---|---|
| Fichiers préparés | À relire par le groupe |
| Démarrage Docker | À exécuter |
| Tests A à F | À exécuter et documenter |
| Captures | À ajouter |
| Incident réel | À renseigner |
| Démonstration | À préparer |
