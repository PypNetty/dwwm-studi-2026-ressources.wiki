# 🔴 Backend - PHP

Guide complet pour développer en PHP pour l'ECF Vite & Gourmand.

---

## 📋 Sommaire
- [Installation](#installation)
- [Composer & Autoload PSR-4](#composer--autoload-psr-4)
- [Serveur de développement](#serveur-de-développement)
- [Connexion MySQL avec PDO](#connexion-mysql-avec-pdo)
- [Structure de projet](#structure-de-projet)
- [Requêtes sécurisées](#requêtes-sécurisées)
- [Ressources](#ressources)

---

## Installation

### Windows
```powershell
choco install php composer
```
Ou télécharger : https://windows.php.net/download/

### Linux
```bash
sudo apt install php php-cli php-mysql php-mbstring php-xml
```

### macOS
```bash
brew install php
```

**Vérifier l'installation :**
```bash
php -v
composer --version
```

---

## Composer & Autoload PSR-4

### Initialiser le projet
```bash
mkdir vite-gourmand
cd vite-gourmand
composer init
```

### Configuration autoload

**composer.json**
```json
{
    "name": "votre-nom/vite-gourmand",
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "require": {
        "vlucas/phpdotenv": "^5.5"
    }
}
```

**Installer les dépendances :**
```bash
composer install
composer dump-autoload
```

---

## Serveur de développement
```bash
# Depuis la racine du projet
php -S localhost:8000 -t public/

# Accès : http://localhost:8000
```

---

## Connexion MySQL avec PDO

### Classe Database

**src/Config/Database.php**
```php
<?php
namespace App\Config;

use PDO;
use PDOException;

class Database {
    private static $pdo = null;

    public static function get() {
        if (self::$pdo === null) {
            try {
                $dotenv = \Dotenv\Dotenv::createImmutable(__DIR__ . '/../..');
                $dotenv->load();

                self::$pdo = new PDO(
                    'mysql:host=' . $_ENV['DB_HOST'] . ';dbname=' . $_ENV['DB_NAME'] . ';charset=utf8mb4',
                    $_ENV['DB_USER'],
                    $_ENV['DB_PASS'],
                    [
                        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                        PDO::ATTR_EMULATE_PREPARES => false
                    ]
                );
            } catch (PDOException $e) {
                die("Erreur de connexion : " . $e->getMessage());
            }
        }
        return self::$pdo;
    }
}
```

### Utilisation

**public/index.php**
```php
<?php
require_once __DIR__ . '/../vendor/autoload.php';

use App\Config\Database;

$pdo = Database::get();

// Votre code ici
```

---

## Structure de projet
```
vite-gourmand/
├── public/
│   └── index.php          # Point d'entrée
├── src/
│   ├── Config/
│   │   └── Database.php   # Connexion BDD
│   ├── Controllers/
│   │   └── MenuController.php
│   ├── Models/
│   │   └── Menu.php
│   └── Views/
├── config/
│   └── database.sql       # Schéma SQL
├── .env                   # Variables (NE PAS COMMIT)
├── .gitignore
├── composer.json
└── README.md
```

---

## Requêtes sécurisées

### ✅ BON : Requêtes préparées
```php
// Avec paramètres nommés
$stmt = $pdo->prepare("SELECT * FROM menus WHERE id = :id");
$stmt->execute(['id' => $_GET['id']]);
$menu = $stmt->fetch();

// Avec paramètres positionnels
$stmt = $pdo->prepare("SELECT * FROM menus WHERE theme = ?");
$stmt->execute([$_GET['theme']]);
$menus = $stmt->fetchAll();

// INSERT sécurisé
$stmt = $pdo->prepare("INSERT INTO menus (titre, prix) VALUES (?, ?)");
$stmt->execute([$titre, $prix]);
```

### ❌ JAMAIS : Concaténation directe
```php
// ❌ INJECTION SQL GARANTIE
$menus = $pdo->query("SELECT * FROM menus WHERE id = " . $_GET['id']);

// ❌ TOUJOURS DANGEREUX
$query = "SELECT * FROM users WHERE email = '{$_POST['email']}'";
```

---

## Ressources complémentaires

**Documentation officielle :**
- PHP : https://www.php.net/manual/fr/
- PDO : https://www.php.net/manual/fr/book.pdo.php
- Composer : https://getcomposer.org/doc/
- PSR-4 : https://www.php-fig.org/psr/psr-4/

**Autres pages du wiki :**
- [MySQL](BDD-MySQL)
- [Variables d'environnement](Deploiement-Env)
- [VSCode](Outils-VSCode)
- [Git](Outils-Git)

📖 [Retour à l'accueil](Home)