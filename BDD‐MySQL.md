# 🟢 Base de données - MySQL

Guide complet pour MySQL dans l'ECF Vite & Gourmand.

---

## 📋 Sommaire
- [Installation](#installation)
- [Créer la base de données](#créer-la-base-de-données)
- [Importer/Exporter](#importerexporter)
- [Outils GUI](#outils-gui)
- [Bonnes pratiques](#bonnes-pratiques)
- [Ressources](#ressources)

---

## Installation

### Windows
```powershell
choco install mysql
```
Ou : https://dev.mysql.com/downloads/installer/

### Linux
```bash
sudo apt update
sudo apt install mysql-server

# Sécuriser l'installation
sudo mysql_secure_installation

# Démarrer le service
sudo systemctl start mysql
sudo systemctl enable mysql
```

### macOS
```bash
brew install mysql
brew services start mysql
mysql_secure_installation
```

**Vérifier :**
```bash
mysql --version
```

---

## Créer la base de données

### Se connecter
```bash
mysql -u root -p
```

### Créer la base
```sql
CREATE DATABASE vite_gourmand 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;
```

### Créer un utilisateur dédié
```sql
CREATE USER 'vite_user'@'localhost' 
IDENTIFIED BY 'mot_de_passe_fort';

GRANT ALL PRIVILEGES ON vite_gourmand.* 
TO 'vite_user'@'localhost';

FLUSH PRIVILEGES;
```

### Utiliser la base
```sql
USE vite_gourmand;
SHOW TABLES;
EXIT;
```

---

## Importer/Exporter

### Importer un fichier SQL
```bash
# Depuis le terminal
mysql -u root -p vite_gourmand < database.sql

# Depuis MySQL
mysql> USE vite_gourmand;
mysql> SOURCE /chemin/vers/database.sql;
```

### Exporter la base
```bash
# Export complet
mysqldump -u root -p vite_gourmand > backup.sql

# Export structure uniquement
mysqldump -u root -p --no-data vite_gourmand > structure.sql

# Export données uniquement
mysqldump -u root -p --no-create-info vite_gourmand > data.sql
```

---

## Outils GUI

### MySQL Workbench (officiel)
https://dev.mysql.com/downloads/workbench/

**Connexion :**
- Hostname : `localhost`
- Port : `3306`
- Username : `root` ou `vite_user`
- Password : votre mot de passe

### DBeaver (multi-BDD)
https://dbeaver.io/

**Avantages :**
- Gratuit et open source
- Support MySQL, PostgreSQL, MongoDB...
- Interface moderne

### TablePlus (payant mais excellent)
https://tableplus.com/

### HeidiSQL (Windows uniquement)
https://www.heidisql.com/

---

## Bonnes pratiques

### ✅ À FAIRE

**1. Utiliser des requêtes préparées**
```php
// PHP PDO
$stmt = $pdo->prepare("SELECT * FROM menus WHERE id = ?");
$stmt->execute([$id]);
```
```javascript
// Node.js mysql2
const [rows] = await pool.query(
    'SELECT * FROM menus WHERE id = ?', 
    [id]
);
```

**2. Nommer les contraintes**
```sql
ALTER TABLE commandes
ADD CONSTRAINT fk_commandes_users
FOREIGN KEY (user_id) REFERENCES users(id)
ON DELETE CASCADE;
```

**3. Indexer les colonnes recherchées**
```sql
CREATE INDEX idx_menus_theme ON menus(theme);
CREATE INDEX idx_commandes_user ON commandes(user_id);
```

**4. Utiliser ENUM pour les statuts**
```sql
ALTER TABLE commandes
ADD COLUMN statut ENUM('en_attente', 'accepte', 'en_preparation', 'livre', 'termine')
DEFAULT 'en_attente';
```

### ❌ À ÉVITER

**1. Concaténation directe (injection SQL)**
```php
// ❌ DANGEREUX
$query = "SELECT * FROM users WHERE email = '" . $_POST['email'] . "'";
```

**2. SELECT * systématique**
```sql
-- ❌ Lourd
SELECT * FROM menus;

-- ✅ Mieux
SELECT id, titre, prix FROM menus;
```

**3. Pas de sauvegarde régulière**
Automatisez les backups quotidiens !

---

## Configuration pour l'ECF

### Fichier .env
```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=vite_gourmand
DB_USER=vite_user
DB_PASS=votre_mot_de_passe
```

### Structure minimale ECF

**Tables principales :**
```sql
-- Users (authentification)
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nom VARCHAR(100),
    prenom VARCHAR(100),
    email VARCHAR(255) UNIQUE,
    password VARCHAR(255),
    role ENUM('utilisateur', 'employe', 'admin') DEFAULT 'utilisateur',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Menus
CREATE TABLE menus (
    id INT PRIMARY KEY AUTO_INCREMENT,
    titre VARCHAR(255),
    description TEXT,
    prix DECIMAL(10,2),
    nb_personnes_min INT,
    theme VARCHAR(50),
    regime VARCHAR(50),
    stock INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Commandes
CREATE TABLE commandes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    menu_id INT,
    nb_personnes INT,
    date_prestation DATE,
    statut ENUM('en_attente', 'accepte', 'livre', 'termine'),
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (menu_id) REFERENCES menus(id)
);
```

---

## Ressources

**Documentation :**
- MySQL : https://dev.mysql.com/doc/
- Tutoriel SQL : https://sql.sh/

**Autres pages :**
- [Backend PHP](Backend-PHP)
- [Backend Node](Backend-Node)
- [Déploiement](Deploiement-Env)

📖 [Retour à l'accueil](Home)