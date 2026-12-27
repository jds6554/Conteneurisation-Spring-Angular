# Smart Home — Conteneurisation Spring Boot & Angular

Application **Smart Home** composée d'un backend **Spring Boot** (Java 17), d'un frontend **Angular** servi par **Nginx**, d'une base de données **MySQL** et de **phpMyAdmin**, le tout orchestré avec **Docker Compose**.

## Structure du projet

```text
.
├── Smart_Home_back/       # Backend Spring Boot (Java 17, Maven)
│   └── Dockerfile         # Build multi-stage (Maven + OpenJDK 17 Alpine)
├── smartHome-front/       # Frontend Angular
│   └── Dockerfile         # Build multi-stage (Node 14 Alpine + Nginx Alpine)
├── docker-compose.yml     # Orchestration des services (mysql, backend, frontend, phpmyadmin)
└── .env                   # Variables d'environnement MySQL
```

## Prérequis

- [Docker](https://www.docker.com/) et **Docker Compose** installés et démarrés.

## Lancement avec Docker

1. **Construire les images Docker :**
   ```bash
   docker-compose build
   ```

2. **Lancer les conteneurs :**
   ```bash
   docker-compose up -d
   ```

3. **Vérifier l'état des conteneurs :**
   ```bash
   docker-compose ps
   ```

4. **Arrêter les conteneurs :**
   ```bash
   docker-compose down
   ```

## Accès aux services

| Service | URL / Port | Identifiants |
| :--- | :--- | :--- |
| **Frontend (Angular)** | http://localhost | — |
| **Backend API (Spring Boot)** | http://localhost:8085 | — |
| **phpMyAdmin** | http://localhost:8081 | Utilisateur : `root` / Mot de passe : `root` |
| **MySQL** | `localhost:3306` | Base : `smart-house` / `root` : `root` |
