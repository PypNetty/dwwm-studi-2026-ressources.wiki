# 🟡 Outils - Git & GitHub

Guide complet Git pour l'ECF DWWM.

---

## 📋 Sommaire
- [Installation](#installation)
- [Configuration initiale](#configuration-initiale)
- [Commandes essentielles](#commandes-essentielles)
- [Workflow recommandé](#workflow-recommandé)
- [Conventional Commits](#conventional-commits)
- [GitFlow pour l'ECF](#gitflow-pour-lecf)
- [Ressources](#ressources)

---

## Installation

### Windows
https://git-scm.com/download/win

### Linux
```bash
sudo apt install git
```

### macOS
```bash
brew install git
```

**Vérifier :**
```bash
git --version
```

---

## Configuration initiale

### Identité
```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
```

### Éditeur par défaut
```bash
git config --global core.editor "code --wait"
```

### Autres configurations utiles
```bash
# Couleurs dans le terminal
git config --global color.ui auto

# Nom de branche par défaut
git config --global init.defaultBranch main

# Afficher la config
git config --list
```

---

## Commandes essentielles

### Initialiser un repo
```bash
# Nouveau projet
git init

# Cloner un repo existant
git clone https://github.com/username/repo.git
```

### Branches
```bash
# Créer une branche
git branch nom-branche

# Changer de branche
git checkout nom-branche

# Créer + changer (raccourci)
git checkout -b nom-branche

# Lister les branches
git branch

# Supprimer une branche
git branch -d nom-branche
```

### Commits
```bash
# Ajouter des fichiers
git add .                    # Tout
git add fichier.js          # Un fichier
git add src/                # Un dossier

# Commiter
git commit -m "feat: add login feature"

# Modifier le dernier commit
git commit --amend
```

### Synchronisation
```bash
# Récupérer les changements
git pull origin main

# Envoyer les commits
git push origin main

# Première fois (créer la branche distante)
git push -u origin main
```

### Statut & Historique
```bash
# Voir l'état actuel
git status

# Voir l'historique
git log
git log --oneline           # Version courte
git log --graph             # Version graphique

# Voir les différences
git diff                    # Changements non ajoutés
git diff --staged           # Changements ajoutés
```

---

## Workflow recommandé

### Démarrer une nouvelle feature
```bash
# 1. Se placer sur main
git checkout main

# 2. Récupérer les derniers changements
git pull origin main

# 3. Créer une branche de feature
git checkout -b feature/authentification

# 4. Travailler...
# Modifier des fichiers

# 5. Commiter régulièrement
git add .
git commit -m "feat: add login form"

# 6. Pousser la branche
git push origin feature/authentification
```

### Fusionner dans main
```bash
# 1. Revenir sur main
git checkout main

# 2. Mettre à jour main
git pull origin main

# 3. Fusionner la feature
git merge feature/authentification

# 4. Pousser
git push origin main

# 5. Supprimer la branche (optionnel)
git branch -d feature/authentification
```

---

## Conventional Commits

### Format
```
<type>: <description courte>

[corps optionnel]

[footer optionnel]
```

### Types autorisés

| Type | Description | Exemple |
|------|-------------|---------|
| `feat` | Nouvelle fonctionnalité | `feat: add menu filter` |
| `fix` | Correction de bug | `fix: repair CORS error` |
| `docs` | Documentation | `docs: update README` |
| `style` | Formatage (pas de logique) | `style: format code` |
| `refactor` | Refactorisation | `refactor: simplify auth` |
| `test` | Ajout de tests | `test: add menu tests` |
| `chore` | Maintenance | `chore: update deps` |

### Exemples concrets
```bash
# ✅ BON
git commit -m "feat: add user registration"
git commit -m "fix: correct login validation"
git commit -m "docs: add API documentation"

# ❌ MAUVAIS
git commit -m "modifications"
git commit -m "test"
git commit -m "WIP"
```

---

## GitFlow pour l'ECF

### Structure de branches
```
main (production)
  └── develop (développement)
      ├── feature/menu-system
      ├── feature/authentication
      ├── feature/order-management
      └── feature/admin-panel
```

### Workflow complet

**1. Créer develop depuis main**
```bash
git checkout main
git checkout -b develop
git push -u origin develop
```

**2. Créer une feature**
```bash
git checkout develop
git checkout -b feature/menu-system

# Travailler...
git add .
git commit -m "feat: add menu CRUD"

git push origin feature/menu-system
```

**3. Fusionner dans develop**
```bash
git checkout develop
git merge feature/menu-system
git push origin develop
```

**4. Quand develop est stable → merge dans main**
```bash
git checkout main
git merge develop
git push origin main
```

---

## .gitignore essentiel

**.gitignore pour l'ECF :**
```
# Environnement
.env
.env.local
.env.*.local

# Dépendances
/node_modules/
/vendor/

# Logs
*.log
npm-debug.log*

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo

# Build
/dist/
/build/
```

---

## Connexion SSH à GitHub

### Générer une clé SSH
```bash
ssh-keygen -t ed25519 -C "votre.email@example.com"
# Appuyer sur Entrée 3 fois (passphrase optionnelle)
```

### Ajouter à GitHub
```bash
# Copier la clé publique
cat ~/.ssh/id_ed25519.pub

# Aller sur GitHub :
# Settings → SSH and GPG keys → New SSH key
# Coller la clé
```

### Tester la connexion
```bash
ssh -T git@github.com
# Doit afficher : "Hi username! You've successfully authenticated"
```

### Utiliser SSH au lieu de HTTPS
```bash
# Changer l'URL du remote
git remote set-url origin git@github.com:username/repo.git
```

---

## Résoudre les conflits

### Quand un conflit survient
```bash
git merge feature-branch
# CONFLICT (content): Merge conflict in src/app.js
```

### Résolution

**1. Ouvrir le fichier en conflit**
```javascript
<<<<<<< HEAD
const port = 3000;
=======
const port = 8000;
>>>>>>> feature-branch
```

**2. Choisir la version à garder**
```javascript
const port = 3000;
```

**3. Marquer comme résolu**
```bash
git add src/app.js
git commit -m "fix: resolve port conflict"
```

---

## Commandes de secours

### Annuler des changements
```bash
# Annuler modifications non commitées
git restore fichier.js
git restore .                # Tout annuler

# Annuler un commit (garder les changements)
git reset --soft HEAD~1

# Annuler un commit (supprimer les changements)
git reset --hard HEAD~1

# Annuler un commit public (créer un nouveau commit)
git revert HEAD
```

### Changer de branche avec des modifs en cours
```bash
# Mettre de côté temporairement
git stash

# Changer de branche...
git checkout autre-branche

# Revenir et récupérer
git checkout ma-branche
git stash pop
```

---

## Ressources

**Documentation :**
- Git : https://git-scm.com/doc
- GitHub : https://docs.github.com/

**Apprendre Git :**
- Learn Git Branching : https://learngitbranching.js.org/
- Oh My Git! (jeu) : https://ohmygit.org/

**Cheatsheet :**
- https://education.github.com/git-cheat-sheet-education.pdf

**Autres pages :**
- [VSCode](Outils-VSCode)
- [Gestion de projet](Gestion-Agile)

📖 [Retour à l'accueil](Home)