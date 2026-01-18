# 💻 INSTALLATION & CONFIGURATION

Guide complet pour installer votre environnement de développement.

## 📋 Sommaire

- [Backend PHP](#backend-php)
- [Backend Node.js](#backend-nodejs)
- [Bases de données](#bases-de-données)
- [Outils essentiels](#outils-essentiels)

---

## 🔴 Backend PHP

### Installation

**Windows**
```powershell
choco install php composer
```

**Linux**
```bash
sudo apt install php php-cli php-mysql php-mbstring
```

**Mac**
```bash
brew install php
```

Vérifier : `php -v`

### Composer
https://getcomposer.org/

### Autoload PSR-4

**composer.json**
```json
{
    "autoload": {
        "psr-4": {"App\\": "src/"}
    },
    "require": {
        "vlucas/phpdotenv": "^5.5"
    }
}
```
```bash
composer dump-autoload
```

### Serveur dev
```bash
php -S localhost:8000 -t public/
```

### Connexion MySQL

**src/Config/Database.php**
```php
<?php
namespace App\Config;
use PDO;

class Database {
    private static $pdo = null;

    public static function get() {
        if (!self::$pdo) {
            $dotenv = \Dotenv\Dotenv::createImmutable(__DIR__ . '/../..');
            $dotenv->load();

            self::$pdo = new PDO(
                'mysql:host=' . $_ENV['DB_HOST'] . ';dbname=' . $_ENV['DB_NAME'],
                $_ENV['DB_USER'],
                $_ENV['DB_PASS'],
                [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
            );
        }
        return self::$pdo;
    }
}
```

### Requêtes sécurisées
```php
// ✅ BON
$stmt = $pdo->prepare("SELECT * FROM menus WHERE id = ?");
$stmt->execute([$id]);

// ❌ JAMAIS
$pdo->query("SELECT * FROM menus WHERE id = $id");
```

📖 https://www.php.net/pdo

---

## 🔴 Backend Node.js

### Installation

**Windows**
```bash
# Via NVM
nvm install 20
nvm use 20
```

**Linux/Mac**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
```

### Setup Express
```bash
mkdir mon-api && cd mon-api
npm init -y
npm install express dotenv cors
```

**server.js**
```javascript
const express = require('express');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

app.get('/', (req, res) => {
    res.json({ message: 'API Vite & Gourmand' });
});

app.listen(PORT, () => {
    console.log(`Serveur sur http://localhost:${PORT}`);
});
```

📖 https://expressjs.com/

---

## 🟢 Bases de données

### MySQL

**Installation**

**Windows**
```powershell
choco install mysql
```

**Linux**
```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```

**Mac**
```bash
brew install mysql
brew services start mysql
```

**Créer la base**
```sql
CREATE DATABASE vite_gourmand CHARSET utf8mb4;
CREATE USER 'vite_user'@'localhost' IDENTIFIED BY 'pass';
GRANT ALL ON vite_gourmand.* TO 'vite_user'@'localhost';
```

**Outils GUI**
- MySQL Workbench : https://dev.mysql.com/downloads/workbench/
- DBeaver : https://dbeaver.io/

### MongoDB Atlas

**1. Créer un compte**
https://www.mongodb.com/cloud/atlas/register

**2. Créer cluster M0 gratuit**
- Provider : AWS
- Region : Paris
- Name : vite-gourmand

**3. Database Access**
- Add User → admin / [mot de passe]
- Role : Read and Write

**4. Network Access**
- Add IP → 0.0.0.0/0 (dev uniquement)

**5. Connection String**
```
mongodb+srv://admin:<pass>@cluster.mongodb.net/vite_gourmand
```

**Connexion Node.js**
```bash
npm install mongoose
```
```javascript
const mongoose = require('mongoose');
mongoose.connect(process.env.MONGODB_URI)
    .then(() => console.log('✅ MongoDB connecté'))
    .catch(err => console.error('❌', err));
```

📖 https://www.mongodb.com/docs/atlas/

---

## 🟡 Outils essentiels

### VSCode Extensions

**Essentielles**
- ESLint
- Prettier
- PHP Intelephense
- GitLens
- Auto Rename Tag

**Utiles**
- Thunder Client (tester API)
- Live Server
- Tailwind CSS IntelliSense

### Git Configuration
```bash
git config --global user.name "Votre Nom"
git config --global user.email "email@example.com"
git config --global core.editor "code --wait"
```

### Variables d'environnement

**.env**
```env
DB_HOST=localhost
DB_NAME=vite_gourmand
DB_USER=root
DB_PASS=

MONGODB_URI=mongodb+srv://...

JWT_SECRET=votre-secret-securise
```

**.gitignore**
```
.env
/vendor/
/node_modules/
```

📖 [Retour à l'accueil](Home)