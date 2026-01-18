# 🚀 Déploiement - Variables d'environnement

Guide complet sur les fichiers .env pour l'ECF.

---

## 📋 Sommaire
- [Qu'est-ce qu'un fichier .env ?](#quest-ce-quun-fichier-env-)
- [Template PHP](#template-php)
- [Template Node.js](#template-nodejs)
- [Charger les variables](#charger-les-variables)
- [Sécurité](#sécurité)
- [Ressources](#ressources)

---

## Qu'est-ce qu'un fichier .env ?

Un fichier `.env` contient les **variables d'environnement** :
- Credentials de base de données
- Clés API secrètes
- URLs de services
- Configuration selon l'environnement (dev, prod)

**Pourquoi ?**
- ✅ Séparer les secrets du code
- ✅ Différentes configs (dev/prod) sans changer le code
- ✅ Sécurité : ne jamais commit le .env

---

## Template PHP

### Fichier .env
```env
# Base de données
DB_HOST=localhost
DB_PORT=3306
DB_NAME=vite_gourmand
DB_USER=root
DB_PASS=

# SMTP (envoi emails)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=votre.email@gmail.com
SMTP_PASS=votre-mot-de-passe-app

# Sécurité
JWT_SECRET=changez-moi-par-un-secret-tres-long-et-securise
JWT_EXPIRE=7d

# Application
APP_ENV=development
APP_URL=http://localhost:8000
```

### Fichier .env.example (à commiter)
```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=nom_de_votre_bdd
DB_USER=votre_user
DB_PASS=votre_mot_de_passe

SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=

JWT_SECRET=
APP_ENV=development
```

---

## Template Node.js

### Fichier .env
```env
# Serveur
PORT=3000
NODE_ENV=development

# Base de données MySQL
DB_HOST=localhost
DB_PORT=3306
DB_NAME=vite_gourmand
DB_USER=root
DB_PASS=

# OU MongoDB
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/vite_gourmand

# JWT
JWT_SECRET=votre-secret-ultra-securise-minimum-32-caracteres
JWT_EXPIRE=7d

# SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=votre.email@gmail.com
SMTP_PASS=votre-mot-de-passe-app

# Frontend URL (CORS)
FRONTEND_URL=http://localhost:5173
```

---

## Charger les variables

### PHP (avec vlucas/phpdotenv)

**Installation :**
```bash
composer require vlucas/phpdotenv
```

**Utilisation :**
```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

// Accès aux variables
$host = $_ENV['DB_HOST'];
$dbname = $_ENV['DB_NAME'];
$user = $_ENV['DB_USER'];
$pass = $_ENV['DB_PASS'];

// Avec valeur par défaut
$port = $_ENV['PORT'] ?? 8000;
```

### Node.js (avec dotenv)

**Installation :**
```bash
npm install dotenv
```

**Utilisation :**
```javascript
// En haut de server.js ou app.js
require('dotenv').config();

// Accès aux variables
const port = process.env.PORT || 3000;
const dbHost = process.env.DB_HOST;
const jwtSecret = process.env.JWT_SECRET;
```

### React (Vite)

**Fichier .env**
```env
# Préfixe VITE_ obligatoire !
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=Vite & Gourmand
```

**Utilisation :**
```javascript
const apiUrl = import.meta.env.VITE_API_URL;
const appName = import.meta.env.VITE_APP_NAME;
```

---

## Sécurité

### ⚠️ RÈGLES CRITIQUES

**1. Ne JAMAIS commit le .env**

**.gitignore obligatoire :**
```
.env
.env.local
.env.*.local
```

**Vérifier :**
```bash
git status
# Le .env ne doit PAS apparaître
```

**2. Commit .env.example à la place**
```bash
# Créer le template
cp .env .env.example

# Vider les valeurs sensibles dans .env.example
# Puis commit
git add .env.example
git commit -m "docs: add .env.example"
```

**3. Valeurs fortes pour JWT_SECRET**
```bash
# Générer un secret aléatoire
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Ou
openssl rand -hex 32
```

**4. Mots de passe d'application pour SMTP**

Ne jamais utiliser votre mot de passe Gmail directement !

**Gmail :**
1. Activer la validation en 2 étapes
2. Générer un "mot de passe d'application"
3. Utiliser ce mot de passe dans .env

---

## Environnements multiples

### Développement local

**.env (local)**
```env
APP_ENV=development
DB_HOST=localhost
FRONTEND_URL=http://localhost:5173
```

### Production

**.env (serveur)**
```env
APP_ENV=production
DB_HOST=db.example.com
FRONTEND_URL=https://vite-gourmand.com
```

---

## Déploiement

### Sur Fly.io / Heroku / Vercel

**Ne pas uploader le .env !**

Configurer les variables via le dashboard :

**Fly.io :**
```bash
fly secrets set DB_HOST=xxx
fly secrets set DB_PASS=xxx
fly secrets set JWT_SECRET=xxx
```

**Heroku :**
```bash
heroku config:set DB_HOST=xxx
heroku config:set DB_PASS=xxx
```

**Vercel :**
Settings → Environment Variables → Ajouter manuellement

---

## Checklist sécurité

Avant de déployer :

- [ ] `.env` dans `.gitignore`
- [ ] `.env.example` créé et commité
- [ ] JWT_SECRET fort (32+ caractères aléatoires)
- [ ] Mots de passe complexes
- [ ] Pas de credentials en dur dans le code
- [ ] Variables configurées sur la plateforme de déploiement

---

## Ressources

**Documentation :**
- PHP dotenv : https://github.com/vlucas/phpdotenv
- Node.js dotenv : https://www.npmjs.com/package/dotenv
- Vite env : https://vitejs.dev/guide/env-and-mode.html

**Autres pages :**
- [Backend PHP](Backend-PHP)
- [Backend Node](Backend-Node)
- [Sécurité Web](Securite-Web)

📖 [Retour à l'accueil](Home)