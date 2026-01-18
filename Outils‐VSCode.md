# 🟡 Outils - VSCode

Extensions et configuration VSCode pour le DWWM.

---

## 📋 Extensions essentielles

### ✅ Obligatoires

**ESLint**
- Détection d'erreurs JavaScript/TypeScript
- ID : `dbaeumer.vscode-eslint`

**Prettier - Code formatter**
- Formatage automatique
- ID : `esbenp.prettier-vscode`

**PHP Intelephense**
- Autocomplétion PHP puissante
- ID : `bmewburn.vscode-intelephense`

**GitLens**
- Historique Git enrichi
- ID : `eamodio.gitlens`

**Auto Rename Tag**
- Renomme les balises HTML/JSX automatiquement
- ID : `formulahendry.auto-rename-tag`

### 💡 Très utiles

**Thunder Client**
- Tester les API (alternative Postman)
- ID : `rangav.vscode-thunder-client`

**Live Server**
- Serveur local avec rechargement auto
- ID : `ritwickdey.liveserver`

**Error Lens**
- Affiche les erreurs inline
- ID : `usernamehw.errorlens`

**ES7+ React/Redux snippets**
- Raccourcis React
- ID : `dsznajder.es7-react-js-snippets`

**Tailwind CSS IntelliSense**
- Autocomplétion Tailwind
- ID : `bradlc.vscode-tailwindcss`

---

## ⚙️ Configuration

### settings.json

**Fichier → Préférences → Paramètres → {} (en haut à droite)**
```json
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    },
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    
    "emmet.includeLanguages": {
        "javascript": "javascriptreact"
    },
    
    "[php]": {
        "editor.defaultFormatter": "bmewburn.vscode-intelephense"
    },
    
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    }
}
```

---

## 🎨 Thèmes recommandés

- **One Dark Pro** : `zhuangtongfa.material-theme`
- **Dracula** : `dracula-theme.theme-dracula`
- **Night Owl** : `sdras.night-owl`

---

## ⌨️ Raccourcis utiles

| Action | Windows/Linux | Mac |
|--------|---------------|-----|
| Palette de commandes | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Rechercher fichier | `Ctrl+P` | `Cmd+P` |
| Terminal intégré | `Ctrl+` ` | `Cmd+` ` |
| Commentaire | `Ctrl+/` | `Cmd+/` |
| Formater document | `Shift+Alt+F` | `Shift+Option+F` |
| Renommer symbole | `F2` | `F2` |
| Aller à définition | `F12` | `F12` |

---

## 📖 Ressources

- VSCode Docs : https://code.visualstudio.com/docs
- Marketplace : https://marketplace.visualstudio.com/

**Autres pages :**
- [Git & GitHub](Outils-Git)
- [Postman](Outils-API)

📖 [Retour à l'accueil](Home)