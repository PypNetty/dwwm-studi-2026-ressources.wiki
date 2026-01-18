# 🔴 Backend - Node.js

Guide complet pour développer en Node.js + Express pour l'ECF.

---

## 📋 Sommaire
- [Installation Node.js](#installation-nodejs)
- [Créer un projet Express](#créer-un-projet-express)
- [Connexion MongoDB](#connexion-mongodb)
- [Connexion MySQL](#connexion-mysql)
- [Structure de projet](#structure-de-projet)
- [Routes & Middlewares](#routes--middlewares)
- [Ressources](#ressources)

---

## Installation Node.js

### Via NVM (recommandé)

**Windows**
1. Télécharger nvm-windows : https://github.com/coreybutler/nvm-windows/releases
2. Installer `nvm-setup.exe`
3. Terminal :
```bash
nvm install 20
nvm use 20
node --version
```

**Linux/Mac**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
# Redémarrer le terminal
nvm install 20
nvm use 20
```

### Via installation directe
https://nodejs.org/ (version LTS)

---

## Créer un projet Express
```bash
mkdir vite-gourmand-api
cd vite-gourmand-api
npm init -y
npm install express dotenv cors
npm install -D nodemon
```

### Serveur de base

**src/server.js**
```javascript
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middlewares
app.use(cors());
app.use(express.json());

// Routes
app.get('/', (req, res) => {
    res.json({ message: 'API Vite & Gourmand' });
});

app.get('/api/menus', (req, res) => {
    // Votre logique ici
    res.json({ menus: [] });
});

// Démarrage
app.listen(PORT, () => {
    console.log(`✅ Serveur sur http://localhost:${PORT}`);
});
```

### Scripts package.json
```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

**Lancer :**
```bash
npm run dev
```

---

## Connexion MongoDB
```bash
npm install mongoose
```

**src/config/database.js**
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MONGODB_URI);
        console.log('✅ MongoDB connecté');
    } catch (error) {
        console.error('❌ Erreur MongoDB:', error);
        process.exit(1);
    }
};

module.exports = connectDB;
```

**Dans server.js :**
```javascript
const connectDB = require('./config/database');
connectDB();
```

---

## Connexion MySQL
```bash
npm install mysql2
```

**src/config/database.js**
```javascript
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASS,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10
});

module.exports = pool;
```

**Utilisation :**
```javascript
const pool = require('./config/database');

app.get('/api/menus', async (req, res) => {
    try {
        const [rows] = await pool.query('SELECT * FROM menus');
        res.json(rows);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});
```

---

## Structure de projet
```
vite-gourmand-api/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   └── menuController.js
│   ├── models/
│   │   └── Menu.js
│   ├── routes/
│   │   └── menuRoutes.js
│   ├── middlewares/
│   │   └── auth.js
│   └── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

---

## Routes & Middlewares

### Router modulaire

**src/routes/menuRoutes.js**
```javascript
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.json({ menus: [] });
});

router.get('/:id', (req, res) => {
    res.json({ menu: {} });
});

router.post('/', (req, res) => {
    res.json({ message: 'Menu créé' });
});

module.exports = router;
```

**Dans server.js :**
```javascript
const menuRoutes = require('./routes/menuRoutes');
app.use('/api/menus', menuRoutes);
```

### Middleware d'authentification

**src/middlewares/auth.js**
```javascript
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'Token manquant' });
    }

    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(401).json({ error: 'Token invalide' });
    }
};

module.exports = auth;
```

---

## Ressources

**Documentation :**
- Node.js : https://nodejs.org/docs/
- Express : https://expressjs.com/
- Mongoose : https://mongoosejs.com/
- mysql2 : https://github.com/sidorares/node-mysql2

**Autres pages :**
- [MongoDB](BDD-MongoDB)
- [MySQL](BDD-MySQL)
- [Variables d'environnement](Deploiement-Env)
- [JWT](Securite-JWT)

📖 [Retour à l'accueil](Home)