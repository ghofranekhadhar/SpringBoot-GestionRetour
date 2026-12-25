# Gestion des retours de produits

Application web full-stack de gestion des retours de produits, développée avec **Spring Boot, Angular, PostgreSQL et Docker**. Elle permet de gérer les demandes de retour, de contrôler leur validation et de suivre les modifications du stock.

## Fonctionnalités

- 🔐 **Authentification sécurisée** avec JWT.
- 👥 **Gestion des rôles** : client, employé, administrateur et qualité.
- 📦 **Gestion des retours** : création, validation et refus des demandes.
- 📊 **Tableau de bord** pour suivre l'activité.
- 🏷️ **Mise à jour du stock** après le traitement des retours.
- 📝 **Historique des opérations** pour assurer la traçabilité.
- 📖 **Documentation de l'API** avec Swagger.
- 🐳 **Déploiement avec Docker Compose**.

## Technologies utilisées

| Partie | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3 |
| Sécurité | Spring Security, JWT |
| Frontend | Angular 17, TypeScript, HTML, CSS |
| Base de données | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| API | REST, Swagger / OpenAPI |
| Déploiement | Docker, Docker Compose, Nginx |

## Rôles des utilisateurs

- **CLIENT** : crée et suit ses demandes de retour.
- **EMPLOYÉ** : traite les demandes de retour.
- **ADMIN** : gère l'administration de l'application.
- **QUALITÉ** : participe au contrôle des retours.

## Architecture du projet

```text
SpringBoot-GestionRetour/
├── backend/          # API Spring Boot
├── frontend/         # Application Angular
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Installation et lancement

### Prérequis

- Git
- Docker et Docker Compose

### 1. Cloner le projet

```bash
git clone https://github.com/ghofranekhadhar/SpringBoot-GestionRetour.git
cd SpringBoot-GestionRetour
```

### 2. Lancer l'application

```bash
docker-compose up -d --build
```

Cette commande construit et démarre les services configurés dans Docker Compose.

### 3. Accéder à l'application

- **Frontend** : `http://localhost:4200`
- **Backend** : `http://localhost:8081`
- **Documentation Swagger** : `http://localhost:8081/api/swagger-ui/index.html`

Les adresses peuvent varier selon la configuration des ports dans le fichier `docker-compose.yml`.

## Objectifs du projet

Ce projet met en pratique le développement d'une application full-stack, la création d'API REST, la sécurisation des accès, la gestion d'une base de données relationnelle et la conteneurisation avec Docker.

## Auteur

**Ghofrane Khadhar**

- GitHub : [ghofranekhadhar](https://github.com/ghofranekhadhar)
