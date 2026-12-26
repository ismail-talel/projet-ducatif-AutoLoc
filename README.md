# 🚗 AutoLoc

API REST de gestion d’une agence de location de véhicules, développée avec Spring Boot dans un cadre pédagogique (ESPRIT).

## Fonctionnalités

- Gestion des véhicules : ajout, consultation, modification, suppression, validation des données
- Gestion des agences, des clients et des réservations
- Affectation d’un véhicule ou d’un employé à une agence
- Affectation d’équipements aux véhicules
- Recherches par marque, modèle, catégorie, tarif, statut, ville et dates

## Technologies

- Java 17
- Spring Boot 4 (Web MVC, Data JPA, Validation)
- MySQL
- Lombok
- springdoc-openapi (Swagger UI)
- Maven (wrapper inclus)

## Architecture

```
src/main/java/tn/esprit/autoloc
├── Entities/         Entités JPA et énumérations
├── Repositories/     Interfaces Spring Data JPA
├── Services/         Logique métier
├── RestController/   Points d’entrée REST
├── Aspects/          Journalisation (à implémenter)
└── Scheduler/        Tâches planifiées (à implémenter)
```

## Modèle de données

| Entité | Relations |
|---|---|
| Agence | 1–N Véhicule, 1–N Employé |
| Véhicule | N–N Équipement |
| Client | 1–N Réservation |
| Réservation | N–1 Véhicule, 1–1 Contrat |
| Contrat | 1–N Paiement (côté Paiement) |
| Maintenance | N–1 Véhicule |

## Installation

### Prérequis

- JDK 17 ou supérieur
- MySQL en cours d’exécution

### 1. Cloner le dépôt

```bash
git clone https://github.com/<utilisateur>/<depot>.git
cd <depot>
```

### 2. Configurer la base de données

Exemple pour `src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/autoloc?createDatabaseIfNotExist=true
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 3. Lancer l’application

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Avec la configuration par défaut, l’API écoute sur `http://localhost:8080` et Swagger UI est disponible sur `http://localhost:8080/swagger-ui.html`.

## Points d’entrée de l’API

### Véhicules (`/api/Vehicule`)

| Méthode | URL | Description |
|---|---|---|
| POST | `/addVehicule` | Ajouter |
| GET | `/GetAll` | Lister |
| GET | `/GetById/{id}` | Consulter |
| PUT | `/PutById/{id}` | Modifier |
| DELETE | `/Delete/{id}` | Supprimer |
| PUT | `/affecterVehicule/{idVehicule}/{idAgence}` | Affecter à une agence |
| GET | `/marque/{marque}` | Par marque |
| GET | `/categorie/{categorie}` | Par catégorie |
| GET | `/disponibles` | Véhicules disponibles |
| GET | `/marque-contient/{s}` | Marque contenant une chaîne |
| GET | `/modele-commence/{s}` | Modèle commençant par une chaîne |
| GET | `/tarif-sup-100` | Tarif > 100 DT |
| GET | `/tarif-inf-50` | Tarif < 50 DT |
| GET | `/tarif-sup-egal-80` | Tarif ≥ 80 DT |
| GET | `/marque/{marque}/disponibles` | Disponibles d’une marque |
| GET | `/marque/{marque}/tarif-inf-100` | Marque et tarif < 100 DT |
| GET | `/suv-ou-berline` | SUV ou berlines |
| GET | `/disponibles/tarif-croissant` | Disponibles, tarif croissant |
| GET | `/tarif-decroissant` | Tous, tarif décroissant |

Exemple d’ajout :

```json
{
  "immatriculation": "200 TU 1234",
  "marque": "Peugeot",
  "modele": "208",
  "categorie": "CITADINE",
  "tarifJournalier": 90.00,
  "statut": "DISPONIBLE"
}
```

### Agences (`/api/agence`)

| Méthode | URL | Description |
|---|---|---|
| POST | `/addAgence` | Ajouter |
| GET | `/getAll`, `/getAllAgences` | Lister |
| PUT | `/updateAgence` | Modifier |
| DELETE | `/deleteAgenceById/{id}` | Supprimer |
| GET | `/ville/{ville}` | Par ville |
| GET | `/nom-finit-par/{chaine}` | Par fin de nom |

### Clients (`/api/Client`)

| Méthode | URL | Description |
|---|---|---|
| POST | `/AddClient` | Ajouter |
| GET | `/GetAll` | Lister |
| PUT | `/updateClient` | Modifier |
| DELETE | `/deleteClient/{idclient}` | Supprimer |

### Réservations (`/api/reservation`)

| Méthode | URL | Description |
|---|---|---|
| POST | `/addReservation` | Ajouter |
| GET | `/getAll`, `/getAllReservations` | Lister |
| PUT | `/updateReservation` | Modifier |
| DELETE | `/deleteReservationById/{id}` | Supprimer |
| GET | `/date-debut-apres?date=2026-01-01` | Début après une date |
| GET | `/date-fin-avant?date=2026-12-31` | Fin avant une date |

### Employés, équipements et maintenances

| Méthode | URL | Description |
|---|---|---|
| PUT | `/api/Employe/affecterEmploye/{idEmploye}/{idAgence}` | Affecter un employé |
| PUT | `/api/Employe/desaffecterEmploye/{idEmploye}` | Désaffecter un employé |
| PUT | `/api/Equipent/affecterEquipement/{idEquipement}/{idVehicule}` | Affecter un équipement |
| PUT | `/api/Equipent/desaffecterEquipement/{idEquipement}/{idVehicule}` | Retirer un équipement |
| GET | `/api/maintenance/date-fin-entre?dateDebut=2026-01-01&dateFin=2026-12-31` | Maintenances terminées entre deux dates |

## Pistes d’amélioration

- Implémenter la journalisation (AOP) et les tâches planifiées
- Exposer les contrats et les paiements
- Ajouter une gestion globale des exceptions et des DTO
- Écrire des tests
