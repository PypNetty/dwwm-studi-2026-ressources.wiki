# 🟢 Base de données - MongoDB Atlas

Guide complet pour MongoDB Atlas (cloud gratuit) dans l'ECF.

---

## 📋 Sommaire
- [Créer un cluster gratuit](#créer-un-cluster-gratuit)
- [Configuration accès](#configuration-accès)
- [Connection String](#connection-string)
- [Connexion depuis Node.js](#connexion-depuis-nodejs)
- [Modèles Mongoose](#modèles-mongoose)
- [Opérations CRUD](#opérations-crud)
- [Ressources](#ressources)

---

## Créer un cluster gratuit

### Étape 1 : Inscription
https://www.mongodb.com/cloud/atlas/register

### Étape 2 : Créer un cluster M0 (gratuit)

**Paramètres recommandés :**
- **Provider** : AWS
- **Region** : Europe (Paris ou Frankfurt)
- **Cluster Name** : `vite-gourmand`
- **Tier** : M0 Sandbox (FREE)

**Cliquer sur "Create"** (attendre 3-5 minutes)

---

## Configuration accès

### Database Access (utilisateur)

1. Onglet "Database Access"
2. "Add New Database User"
3. **Username** : `admin`
4. **Password** : Générer un mot de passe fort (le copier !)
5. **Database User Privileges** : Read and write to any database
6. "Add User"

### Network Access (IP)

1. Onglet "Network Access"
2. "Add IP Address"
3. **Pour le développement** : Allow Access from Anywhere (`0.0.0.0/0`)
4. **⚠️ Pour la production** : Limitez aux IPs spécifiques

---

## Connection String

1. Onglet "Database" → "Connect"
2. "Drivers"
3. **Driver** : Node.js
4. **Version** : 5.5 or later
5. Copier la chaîne de connexion :
```
mongodb+srv://admin:<password>@vite-gourmand.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

**⚠️ Remplacer `<password>` par votre vrai mot de passe**

---

## Connexion depuis Node.js

### Installation
```bash
npm install mongoose
```

### Configuration

**src/config/database.js**
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MONGODB_URI);
        console.log('✅ MongoDB Atlas connecté');
    } catch (error) {
        console.error('❌ Erreur MongoDB:', error.message);
        process.exit(1);
    }
};

module.exports = connectDB;
```

**Dans server.js :**
```javascript
const connectDB = require('./config/database');

// Connecter à MongoDB
connectDB();

const app = express();
// ... reste du code
```

**Fichier .env :**
```env
MONGODB_URI=mongodb+srv://admin:MOT_DE_PASSE@vite-gourmand.xxxxx.mongodb.net/vite_gourmand
```

---

## Modèles Mongoose

### Exemple : Menu

**src/models/Menu.js**
```javascript
const mongoose = require('mongoose');

const menuSchema = new mongoose.Schema({
    titre: {
        type: String,
        required: true,
        trim: true
    },
    description: {
        type: String,
        required: true
    },
    prix: {
        type: Number,
        required: true,
        min: 0
    },
    nb_personnes_min: {
        type: Number,
        required: true,
        min: 1
    },
    theme: {
        type: String,
        enum: ['noel', 'paques', 'classique', 'evenement'],
        required: true
    },
    regime: {
        type: String,
        enum: ['vegetarien', 'vegan', 'classique'],
        default: 'classique'
    },
    stock: {
        type: Number,
        default: 0
    }
}, {
    timestamps: true // createdAt, updatedAt automatiques
});

module.exports = mongoose.model('Menu', menuSchema);
```

### Exemple : User

**src/models/User.js**
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const userSchema = new mongoose.Schema({
    nom: { type: String, required: true },
    prenom: { type: String, required: true },
    email: { 
        type: String, 
        required: true, 
        unique: true,
        lowercase: true
    },
    password: { type: String, required: true },
    role: {
        type: String,
        enum: ['utilisateur', 'employe', 'admin'],
        default: 'utilisateur'
    }
}, { timestamps: true });

// Hash password avant sauvegarde
userSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    this.password = await bcrypt.hash(this.password, 10);
    next();
});

module.exports = mongoose.model('User', userSchema);
```

---

## Opérations CRUD

### Create (Créer)
```javascript
const Menu = require('./models/Menu');

// Créer un menu
const menu = await Menu.create({
    titre: 'Menu Noël',
    description: 'Menu festif',
    prix: 45,
    nb_personnes_min: 4,
    theme: 'noel'
});
```

### Read (Lire)
```javascript
// Tous les menus
const menus = await Menu.find();

// Un menu par ID
const menu = await Menu.findById(id);

// Recherche avec filtre
const menusNoel = await Menu.find({ theme: 'noel' });

// Avec limite et tri
const menus = await Menu.find()
    .sort({ prix: 1 })  // 1 = croissant, -1 = décroissant
    .limit(10);
```

### Update (Modifier)
```javascript
// Mettre à jour
const menu = await Menu.findByIdAndUpdate(
    id,
    { prix: 50, stock: 10 },
    { new: true } // Retourner le document modifié
);

// Incrémenter
await Menu.findByIdAndUpdate(id, { $inc: { stock: -1 } });
```

### Delete (Supprimer)
```javascript
// Supprimer un
await Menu.findByIdAndDelete(id);

// Supprimer plusieurs
await Menu.deleteMany({ theme: 'noel' });
```

---

## Bonnes pratiques

### ✅ À FAIRE

**1. Valider les données avec Mongoose**
```javascript
const menuSchema = new mongoose.Schema({
    email: {
        type: String,
        required: [true, 'Email obligatoire'],
        match: [/^\S+@\S+\.\S+$/, 'Email invalide']
    }
});
```

**2. Indexer les champs recherchés**
```javascript
menuSchema.index({ theme: 1 });
menuSchema.index({ prix: 1 });
```

**3. Utiliser lean() pour lecture seule**
```javascript
// Plus rapide (retourne objet JS simple)
const menus = await Menu.find().lean();
```

**4. Gérer les erreurs**
```javascript
try {
    const menu = await Menu.findById(id);
    if (!menu) {
        return res.status(404).json({ error: 'Menu introuvable' });
    }
} catch (error) {
    res.status(500).json({ error: error.message });
}
```

### ❌ À ÉVITER

**1. Ne pas valider les ObjectId**
```javascript
// ❌ Crash si ID invalide
const menu = await Menu.findById(req.params.id);

// ✅ Vérifier d'abord
const mongoose = require('mongoose');
if (!mongoose.Types.ObjectId.isValid(id)) {
    return res.status(400).json({ error: 'ID invalide' });
}
```

**2. Oublier les indexes**
Sans index, les recherches sont lentes sur de gros volumes.

---

## Ressources

**Documentation :**
- MongoDB Atlas : https://www.mongodb.com/docs/atlas/
- Mongoose : https://mongoosejs.com/docs/
- MongoDB University (gratuit) : https://university.mongodb.com/

**Autres pages :**
- [Backend Node](Backend-Node)
- [Déploiement](Deploiement-Env)

📖 [Retour à l'accueil](Home)