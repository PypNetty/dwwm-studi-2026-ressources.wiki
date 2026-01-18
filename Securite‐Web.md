# 🔐 Sécurité Web

Guide complet sécurité pour l'ECF (XSS, CSRF, Injections SQL).

---

## 📋 Sommaire
- [Injections SQL](#injections-sql)
- [XSS (Cross-Site Scripting)](#xss-cross-site-scripting)
- [CSRF (Cross-Site Request Forgery)](#csrf-cross-site-request-forgery)
- [Mots de passe](#mots-de-passe)
- [HTTPS](#https)
- [Checklist sécurité ECF](#checklist-sécurité-ecf)

---

## Injections SQL

### ❌ Vulnérable
```php
// PHP - NE JAMAIS FAIRE
$id = $_GET['id'];
$query = "SELECT * FROM users WHERE id = $id";
$result = $pdo->query($query);

// Attaque possible : ?id=1 OR 1=1
```
```javascript
// Node.js - NE JAMAIS FAIRE
const id = req.params.id;
const query = `SELECT * FROM users WHERE id = ${id}`;
connection.query(query);
```

### ✅ Sécurisé

**PHP PDO :**
```php
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$_GET['id']]);
$user = $stmt->fetch();

// Ou avec paramètres nommés
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = :id");
$stmt->execute(['id' => $_GET['id']]);
```

**Node.js mysql2 :**
```javascript
const [rows] = await pool.query(
    'SELECT * FROM users WHERE id = ?',
    [req.params.id]
);
```

**Mongoose (NoSQL) :**
```javascript
// Déjà sécurisé par défaut
const user = await User.findById(req.params.id);
```

---

## XSS (Cross-Site Scripting)

### ❌ Vulnérable
```php
// Affichage direct sans échappement
echo "<p>Bienvenue " . $_GET['name'] . "</p>";

// Attaque : ?name=<script>alert('XSS')</script>
```
```javascript
// React - Dangereux
<div dangerouslySetInnerHTML={{__html: userInput}} />
```

### ✅ Sécurisé

**PHP :**
```php
// Échapper avec htmlspecialchars
echo "<p>Bienvenue " . htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8') . "</p>";

// Dans une vue
<?= htmlspecialchars($user->nom) ?>
```

**React :**
```jsx
// Par défaut, React échappe automatiquement
<p>Bienvenue {userName}</p>

// Si HTML nécessaire, utiliser DOMPurify
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{
    __html: DOMPurify.sanitize(userInput)
}} />
```

**Node.js (templates) :**
```javascript
// EJS échappe par défaut avec <%=
<p>Bienvenue <%= user.nom %></p>

// HTML brut (dangereux)
<p><%- htmlBrut %></p>
```

---

## CSRF (Cross-Site Request Forgery)

### Qu'est-ce que c'est ?

Un attaquant force un utilisateur authentifié à exécuter une action non voulue.

### ✅ Protection PHP

**Générer un token :**
```php
session_start();

// Générer le token
if (!isset($_SESSION['csrf_token'])) {
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
}

// Dans le formulaire
echo '<input type="hidden" name="csrf_token" value="' . $_SESSION['csrf_token'] . '">';
```

**Vérifier le token :**
```php
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die('CSRF token invalide');
}

// Traiter le formulaire...
```

### ✅ Protection Node.js (avec csurf)
```bash
npm install csurf cookie-parser
```
```javascript
const csrf = require('csurf');
const cookieParser = require('cookie-parser');

app.use(cookieParser());
app.use(csrf({ cookie: true }));

// Envoyer le token au client
app.get('/form', (req, res) => {
    res.render('form', { csrfToken: req.csrfToken() });
});

// Vérification automatique sur POST
app.post('/submit', (req, res) => {
    // Si le token est invalide, erreur 403 automatique
    res.send('OK');
});
```

---

## Mots de passe

### ❌ Jamais en clair
```php
// NE JAMAIS FAIRE
$password = $_POST['password'];
$query = "INSERT INTO users (password) VALUES ('$password')";
```

### ✅ Hasher avec bcrypt

**PHP :**
```php
// Lors de l'inscription
$password = $_POST['password'];
$hash = password_hash($password, PASSWORD_BCRYPT);

$stmt = $pdo->prepare("INSERT INTO users (email, password) VALUES (?, ?)");
$stmt->execute([$email, $hash]);

// Lors de la connexion
$stmt = $pdo->prepare("SELECT * FROM users WHERE email = ?");
$stmt->execute([$email]);
$user = $stmt->fetch();

if ($user && password_verify($_POST['password'], $user['password'])) {
    // Connexion réussie
} else {
    // Échec
}
```

**Node.js :**
```bash
npm install bcrypt
```
```javascript
const bcrypt = require('bcrypt');

// Inscription
const hash = await bcrypt.hash(password, 10);
await User.create({ email, password: hash });

// Connexion
const user = await User.findOne({ email });
const isValid = await bcrypt.compare(password, user.password);

if (isValid) {
    // Connexion réussie
}
```

### Politique de mot de passe
```javascript
// Validation côté serveur
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{10,}$/;

if (!passwordRegex.test(password)) {
    return res.status(400).json({
        error: 'Mot de passe : min 10 caractères, 1 maj, 1 min, 1 chiffre, 1 spécial'
    });
}
```

---

## HTTPS

### Pourquoi ?

- ✅ Chiffrement des données
- ✅ Protection contre l'interception
- ✅ Obligatoire pour les cookies sécurisés

### En développement local

Pas nécessaire (HTTP suffit)

### En production

**Obligatoire !** Les plateformes comme Fly.io, Vercel, Heroku fournissent HTTPS automatiquement.

**Configuration cookies sécurisés :**
```javascript
// Node.js
app.use(session({
    secret: process.env.SESSION_SECRET,
    cookie: {
        secure: process.env.NODE_ENV === 'production', // HTTPS uniquement
        httpOnly: true, // Pas accessible via JavaScript
        sameSite: 'strict' // Protection CSRF
    }
}));
```

---

## Checklist sécurité ECF

### Backend

- [ ] **Requêtes préparées** (PDO/mysql2/Mongoose)
- [ ] **Mots de passe hashés** (bcrypt)
- [ ] **Validation des inputs** (serveur + client)
- [ ] **Protection CSRF** (tokens)
- [ ] **Échappement HTML** (htmlspecialchars/DOMPurify)
- [ ] **Variables d'environnement** (.env sécurisé)
- [ ] **JWT avec secret fort** (32+ caractères)
- [ ] **HTTPS en production**

### Frontend

- [ ] **Pas de données sensibles** dans le code source
- [ ] **Validation des inputs** côté client
- [ ] **DOMPurify** si HTML brut nécessaire
- [ ] **HTTPS** pour les appels API

### Base de données

- [ ] **Utilisateur dédié** (pas root)
- [ ] **Droits minimaux** (GRANT spécifiques)
- [ ] **Pas de mot de passe faible**

### Git

- [ ] **`.env` dans `.gitignore`**
- [ ] **Pas de credentials** commités
- [ ] **Historique vérifié** (git log)

---

## Ressources

**Documentation :**
- OWASP Top 10 : https://owasp.org/www-project-top-ten/
- OWASP Cheat Sheets : https://cheatsheetseries.owasp.org/

**Autres pages :**
- [RGPD](Securite-RGPD)
- [JWT](Securite-JWT)
- [Variables d'environnement](Deploiement-Env)

📖 [Retour à l'accueil](Home)