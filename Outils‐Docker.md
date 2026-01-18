# 🐳 Docker (OBLIGATOIRE)

Guide complet pour containeriser votre application ECF.

⚠️ **Docker est OBLIGATOIRE pour l'ECF** - Le jury attend que votre projet soit containerisé et documenté.

---

## 📋 Sommaire
- [Pourquoi Docker est obligatoire ?](#pourquoi-docker-est-obligatoire-)
- [Installation](#installation)
- [Concepts de base](#concepts-de-base)
- [Dockerfile PHP](#dockerfile-php)
- [Dockerfile Node.js](#dockerfile-nodejs)
- [Docker Compose (fullstack)](#docker-compose-fullstack)
- [Commandes essentielles](#commandes-essentielles)
- [Pour l'ECF Vite & Gourmand](#pour-lecf-vite--gourmand)
- [Ressources](#ressources)

---

## Pourquoi Docker est obligatoire ?

### Ce que le jury attend

✅ **Un projet qui se lance en une commande**
````bash
docker-compose up
````

✅ **Documentation claire dans le README**
- Prérequis (Docker installé)
- Commandes de lancement
- Ports utilisés

✅ **Environnement reproductible**
- Fonctionne sur n'importe quelle machine
- Pas de "ça marche sur mon PC"

### Avantages pour vous

- ✅ Environnement identique dev/prod
- ✅ Installation simplifiée (tout dans le conteneur)
- ✅ Isolation des services (PHP, MySQL, Node, MongoDB...)
- ✅ Valorise fortement votre projet

---

## Installation

### Windows

**Docker Desktop (recommandé)**
1. Télécharger : https://www.docker.com/products/docker-desktop/
2. Installer et redémarrer
3. Vérifier dans le terminal :
````bash
docker --version
docker-compose --version
````

### Linux (Ubuntu/Debian)
````bash
# Installer Docker
sudo apt update
sudo apt install docker.io docker-compose

# Démarrer le service
sudo systemctl start docker
sudo systemctl enable docker

# Ajouter votre user au groupe docker (évite sudo)
sudo usermod -aG docker $USER

# Se déconnecter/reconnecter pour appliquer
````

### macOS
````bash
# Via Homebrew
brew install --cask docker

# Ou télécharger Docker Desktop
# https://www.docker.com/products/docker-desktop/
````

**Vérifier l'installation :**
````bash
docker --version
# Docker version 24.0.0 ou supérieur

docker-compose --version
# Docker Compose version v2.0.0 ou supérieur
````

---

## Concepts de base

### Image vs Conteneur

**Image** = Template (comme une recette de cuisine)
- Créée depuis un Dockerfile
- Immuable (ne change pas)
- Exemple : `php:8.2-apache`, `node:20-alpine`

**Conteneur** = Instance en cours d'exécution (comme un plat cuisiné)
- Créé depuis une image
- Peut être démarré/arrêté
- Éphémère (données perdues à la suppression)

### Volume

**Volume** = Persistance des données
- Survit à la suppression du conteneur
- Essentiel pour les bases de données
````yaml
volumes:
  db_data:  # Les données MySQL persistent ici
````

### Réseau

Les conteneurs communiquent via un réseau Docker :
````yaml
services:
  backend:
    # Accessible depuis d'autres conteneurs via "backend:3000"
  db:
    # Accessible via "db:3306"
````

---

## Dockerfile PHP

### Dockerfile basique

**Dockerfile**
````dockerfile
# Image de base PHP 8.2 avec Apache
FROM php:8.2-apache

# Installer les extensions PHP nécessaires
RUN docker-php-ext-install pdo pdo_mysql mysqli

# Activer mod_rewrite pour les URLs propres
RUN a2enmod rewrite

# Définir le répertoire de travail
WORKDIR /var/www/html

# Copier le code source
COPY . /var/www/html/

# Permissions correctes
RUN chown -R www-data:www-data /var/www/html
RUN chmod -R 755 /var/www/html

# Exposer le port 80
EXPOSE 80

# Démarrer Apache
CMD ["apache2-foreground"]
````

### Construire et lancer
````bash
# Construire l'image
docker build -t vite-gourmand-php .

# Lancer le conteneur
docker run -d -p 8000:80 --name mon-app vite-gourmand-php

# Accéder à l'app
# http://localhost:8000
````

---

## Dockerfile Node.js

### Dockerfile optimisé

**Dockerfile**
````dockerfile
# Image légère Node.js
FROM node:20-alpine

# Créer le répertoire de l'app
WORKDIR /app

# Copier les fichiers de dépendances
COPY package*.json ./

# Installer UNIQUEMENT les dépendances de production
RUN npm ci --only=production

# Copier le reste du code
COPY . .

# Exposer le port
EXPOSE 3000

# Variable d'environnement
ENV NODE_ENV=production

# Démarrer l'application
CMD ["node", "src/server.js"]
````

### Avec nodemon (développement)

**Dockerfile.dev**
````dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install  # Inclut devDependencies

COPY . .

EXPOSE 3000

# Utiliser nodemon pour le hot-reload
CMD ["npm", "run", "dev"]
````

---

## Docker Compose (fullstack)

### Stack PHP + MySQL

**docker-compose.yml**
````yaml
version: '3.8'

services:
  # Backend PHP
  backend:
    build: ./backend
    container_name: vite-gourmand-backend
    ports:
      - "8000:80"
    environment:
      DB_HOST: db
      DB_NAME: vite_gourmand
      DB_USER: root
      DB_PASS: root_password
    depends_on:
      - db
    volumes:
      - ./backend:/var/www/html
    networks:
      - app-network

  # Base de données MySQL
  db:
    image: mysql:8.0
    container_name: vite-gourmand-db
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: vite_gourmand
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./backend/database.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network

  # Frontend React
  frontend:
    build: ./frontend
    container_name: vite-gourmand-frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend
    volumes:
      - ./frontend:/app
      - /app/node_modules
    networks:
      - app-network

volumes:
  db_data:

networks:
  app-network:
    driver: bridge
````

### Stack Node.js + MongoDB

**docker-compose.yml**
````yaml
version: '3.8'

services:
  # API Node.js
  api:
    build: ./backend
    container_name: vite-gourmand-api
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongo:27017/vite_gourmand
      JWT_SECRET: votre-secret-securise
    depends_on:
      - mongo
    volumes:
      - ./backend:/app
      - /app/node_modules
    networks:
      - app-network

  # MongoDB
  mongo:
    image: mongo:7
    container_name: vite-gourmand-mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    networks:
      - app-network

  # Frontend React
  frontend:
    build: ./frontend
    container_name: vite-gourmand-frontend
    ports:
      - "5173:5173"
    environment:
      VITE_API_URL: http://localhost:3000/api
    depends_on:
      - api
    volumes:
      - ./frontend:/app
      - /app/node_modules
    networks:
      - app-network

volumes:
  mongo_data:

networks:
  app-network:
    driver: bridge
````

---

## Commandes essentielles

### Gérer les conteneurs
````bash
# Démarrer tous les services
docker-compose up

# En arrière-plan (mode détaché)
docker-compose up -d

# Arrêter tous les services
docker-compose down

# Arrêter ET supprimer les volumes (⚠️ perte de données)
docker-compose down -v

# Reconstruire les images
docker-compose up --build

# Voir les logs
docker-compose logs
docker-compose logs -f  # En temps réel
docker-compose logs backend  # D'un service spécifique
````

### Accéder à un conteneur
````bash
# Bash dans le conteneur backend
docker-compose exec backend bash

# MySQL depuis le conteneur db
docker-compose exec db mysql -u root -p

# Node.js depuis le conteneur api
docker-compose exec api node

# Exécuter une commande ponctuelle
docker-compose exec api npm install nouvelle-dependance
````

### Débugger
````bash
# Voir les conteneurs actifs
docker ps

# Voir tous les conteneurs (même arrêtés)
docker ps -a

# Inspecter un conteneur
docker inspect nom-conteneur

# Voir l'utilisation des ressources
docker stats

# Nettoyer les conteneurs arrêtés
docker container prune

# Nettoyer les images non utilisées
docker image prune

# Nettoyer TOUT (⚠️ attention)
docker system prune -a --volumes
````

---

## Pour l'ECF Vite & Gourmand

### Structure de projet recommandée
````
vite-gourmand/
├── backend/
│   ├── Dockerfile
│   ├── src/
│   ├── public/
│   ├── composer.json (si PHP)
│   ├── package.json (si Node)
│   └── database.sql
├── frontend/
│   ├── Dockerfile
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
├── .dockerignore
└── README.md
````

### Fichier .dockerignore

**À la racine du projet :**
````
# Dépendances (seront installées dans le conteneur)
node_modules/
vendor/

# Environnement
.env
.env.local

# Git
.git/
.gitignore

# Logs
*.log
npm-debug.log*

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
````

### README.md - Section Docker

**Ajoutez cette section dans votre README :**
````markdown
## 🐳 Lancer le projet avec Docker

### Prérequis
- Docker Desktop installé
- Docker Compose v2+

### Installation

1. Cloner le projet
```bash
git clone https://github.com/votre-user/vite-gourmand.git
cd vite-gourmand
```

2. Copier le fichier d'environnement
```bash
cp .env.example .env
# Modifier .env avec vos valeurs
```

3. Lancer les conteneurs
```bash
docker-compose up -d
```

4. Accéder à l'application
- Frontend : http://localhost:5173
- Backend : http://localhost:8000 (PHP) ou http://localhost:3000 (Node)
- Base de données : localhost:3306 (MySQL) ou localhost:27017 (MongoDB)

### Commandes utiles
```bash
# Voir les logs
docker-compose logs -f

# Arrêter les conteneurs
docker-compose down

# Reconstruire après modification
docker-compose up --build
```
````

---

## Checklist pour l'ECF

Avant de rendre votre projet, vérifiez :

### ✅ Fichiers présents

- [ ] `docker-compose.yml` à la racine
- [ ] `Dockerfile` dans backend/
- [ ] `Dockerfile` dans frontend/
- [ ] `.dockerignore` à la racine
- [ ] Section Docker dans README.md

### ✅ Fonctionnement

- [ ] `docker-compose up` lance tout
- [ ] Application accessible aux ports indiqués
- [ ] Base de données créée automatiquement
- [ ] Pas d'erreur dans les logs

### ✅ Documentation

- [ ] README explique comment lancer avec Docker
- [ ] Ports utilisés documentés
- [ ] Variables d'environnement expliquées
- [ ] Commandes utiles listées

### ✅ Bonnes pratiques

- [ ] `.env` dans `.gitignore`
- [ ] Volumes pour la persistance BDD
- [ ] Images officielles utilisées
- [ ] Pas de secrets en dur dans docker-compose.yml

---

## Erreurs courantes

### Port déjà utilisé

**Erreur :**
````
Error: bind: address already in use
````

**Solutions :**
````bash
# 1. Changer le port dans docker-compose.yml
ports:
  - "8001:80"  # Au lieu de 8000

# 2. Arrêter le service qui utilise le port
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:8000 | xargs kill -9
````

### Permissions refusées (Linux)

**Erreur :**
````
Permission denied
````

**Solution :**
````bash
# Ajouter votre user au groupe docker
sudo usermod -aG docker $USER

# Se déconnecter/reconnecter
````

### Base de données non accessible

**Problème :** Backend ne se connecte pas à la BDD

**Solutions :**
````yaml
# 1. Vérifier le nom du service
environment:
  DB_HOST: db  # Nom du service, PAS localhost

# 2. Attendre que la BDD soit prête
depends_on:
  - db
````

---

## Ressources

**Documentation officielle :**
- Docker : https://docs.docker.com/
- Docker Compose : https://docs.docker.com/compose/
- Dockerfile reference : https://docs.docker.com/engine/reference/builder/

**Tutoriels :**
- Docker 101 : https://www.docker.com/101-tutorial/
- Docker pour les débutants : https://docker-curriculum.com/

**Images officielles :**
- PHP : https://hub.docker.com/_/php
- Node.js : https://hub.docker.com/_/node
- MySQL : https://hub.docker.com/_/mysql
- MongoDB : https://hub.docker.com/_/mongo

**Autres pages du wiki :**
- [Backend PHP](Backend-PHP)
- [Backend Node](Backend-Node)
- [Variables d'environnement](Deploiement-Env)
- [Git & GitHub](Outils-Git)

📖 [Retour à l'accueil](Home)