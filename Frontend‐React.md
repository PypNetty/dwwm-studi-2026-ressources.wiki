# 🔵 Frontend - React

Guide complet pour développer en React + Vite pour l'ECF.

---

## 📋 Sommaire
- [Installation Vite + React](#installation-vite--react)
- [Structure de projet](#structure-de-projet)
- [Composants de base](#composants-de-base)
- [Hooks essentiels](#hooks-essentiels)
- [Appels API](#appels-api)
- [Routing](#routing)
- [Ressources](#ressources)

---

## Installation Vite + React
```bash
# Créer le projet
npm create vite@latest vite-gourmand-front -- --template react

# Entrer dans le dossier
cd vite-gourmand-front

# Installer les dépendances
npm install

# Lancer le serveur de dev
npm run dev
```

Accès : http://localhost:5173

### Dépendances utiles
```bash
# Routing
npm install react-router-dom

# API calls
npm install axios

# Gestion d'état (optionnel)
npm install zustand
```

---

## Structure de projet
```
vite-gourmand-front/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── MenuCard.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Menus.jsx
│   │   └── Login.jsx
│   ├── services/
│   │   └── api.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── .env
├── vite.config.js
└── package.json
```

---

## Composants de base

### Composant fonctionnel

**src/components/MenuCard.jsx**
```jsx
function MenuCard({ menu }) {
    return (
        <div className="menu-card">
            <h3>{menu.titre}</h3>
            <p>{menu.description}</p>
            <span>{menu.prix}€</span>
            <button>Commander</button>
        </div>
    );
}

export default MenuCard;
```

### Utilisation

**src/pages/Menus.jsx**
```jsx
import MenuCard from '../components/MenuCard';

function Menus() {
    const menus = [
        { id: 1, titre: 'Menu Noël', prix: 45 },
        { id: 2, titre: 'Menu Pâques', prix: 35 }
    ];

    return (
        <div>
            <h1>Nos Menus</h1>
            {menus.map(menu => (
                <MenuCard key={menu.id} menu={menu} />
            ))}
        </div>
    );
}

export default Menus;
```

---

## Hooks essentiels

### useState
```jsx
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Compteur : {count}</p>
            <button onClick={() => setCount(count + 1)}>
                +1
            </button>
        </div>
    );
}
```

### useEffect
```jsx
import { useState, useEffect } from 'react';

function Menus() {
    const [menus, setMenus] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Appelé au montage du composant
        fetch('http://localhost:3000/api/menus')
            .then(res => res.json())
            .then(data => {
                setMenus(data);
                setLoading(false);
            });
    }, []); // [] = une seule fois au montage

    if (loading) return <p>Chargement...</p>;

    return (
        <div>
            {menus.map(menu => (
                <MenuCard key={menu.id} menu={menu} />
            ))}
        </div>
    );
}
```

---

## Appels API

### Configuration Axios

**src/services/api.js**
```javascript
import axios from 'axios';

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3000/api',
    headers: {
        'Content-Type': 'application/json'
    }
});

// Intercepteur pour le token JWT
api.interceptors.request.use(config => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

export default api;
```

### Utilisation
```jsx
import { useState, useEffect } from 'react';
import api from '../services/api';

function Menus() {
    const [menus, setMenus] = useState([]);

    useEffect(() => {
        api.get('/menus')
            .then(res => setMenus(res.data))
            .catch(err => console.error(err));
    }, []);

    return (/* ... */);
}
```

---

## Routing
```bash
npm install react-router-dom
```

**src/App.jsx**
```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import Menus from './pages/Menus';
import Login from './pages/Login';

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/menus" element={<Menus />} />
                <Route path="/login" element={<Login />} />
            </Routes>
        </BrowserRouter>
    );
}

export default App;
```

### Navigation
```jsx
import { Link, useNavigate } from 'react-router-dom';

function Header() {
    const navigate = useNavigate();

    return (
        <nav>
            <Link to="/">Accueil</Link>
            <Link to="/menus">Menus</Link>
            <button onClick={() => navigate('/login')}>
                Connexion
            </button>
        </nav>
    );
}
```

---

## Ressources

**Documentation :**
- React : https://react.dev/
- Vite : https://vitejs.dev/
- React Router : https://reactrouter.com/
- Axios : https://axios-http.com/

**Autres pages :**
- [CSS : Tailwind & Bootstrap](Frontend-CSS)
- [Backend Node](Backend-Node)
- [Backend PHP](Backend-PHP)

📖 [Retour à l'accueil](Home)