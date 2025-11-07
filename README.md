Voici le `README.md` et `.gitignore` pour ton projet :

## 📄 **README.md**

```markdown
# Knights and Knaves Puzzle Solver

Ce projet résout des puzzles logiques de type "Chevaliers et Gredins" en utilisant la logique propositionnelle et la vérification de modèles en Python.

## 🧠 Contexte

Les puzzles "Chevaliers et Gredins" ont été popularisés par le logicien Raymond Smullyan :
- **Chevaliers** : disent toujours la vérité
- **Gredins** : mentent toujours
- Chaque personnage est soit un chevalier, soit un gredin, mais pas les deux

## 📁 Structure du projet

```
knights/
├── logic.py          # Classes pour la logique propositionnelle
├── puzzle.py         # Implémentation des puzzles
├── __pycache__/      # Cache Python (ignoré par Git)
└── README.md         # Ce fichier
```

## 🧩 Puzzles résolus

### Puzzle 0
- **Personnage** : A
- **Déclaration** : "Je suis à la fois un chevalier et un gredin."

### Puzzle 1
- **Personnages** : A, B
- **Déclarations** : A dit "Nous sommes tous les deux des gredins."

### Puzzle 2
- **Personnages** : A, B
- **Déclarations** : 
  - A dit "Nous sommes de la même espèce."
  - B dit "Nous sommes d'espèces différentes."

### Puzzle 3
- **Personnages** : A, B, C
- **Déclarations** :
  - A dit soit "Je suis un chevalier" soit "Je suis un gredin"
  - B dit "A a dit 'Je suis un gredin'" et "C est un gredin"
  - C dit "A est un chevalier"

## 🚀 Utilisation

1. Exécuter le programme :
```bash
python puzzle.py
```

2. Vérifier la correction :
```bash
check50 ai50/projects/2024/x/knights
```

3. Vérifier le style :
```bash
style50 puzzle.py
```

## 🛠 Dépendances

- Python 3.12
- Modules standards Python uniquement

## 📝 Auteur

Projet réalisé dans le cadre du cours AMA (Académie des Mathématiques Appliquées).

## ⚠️ Note

Ne modifiez pas le fichier `logic.py`. Toute la logique des puzzles doit être implémentée dans `puzzle.py`.
```

## 🔧 **.gitignore**

```gitignore
# Fichiers Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Environnements virtuels
.env
.venv
env/
venv/
ENV/

# IDE
.vscode/
.idea/
*.swp
*.swo

# Système
.DS_Store
Thumbs.db

# Fichiers temporaires
*.tmp
*.temp

# Logs
*.log

# Fichiers de configuration personnels
config.py
settings.py
```

## 📋 **Instructions d'utilisation**

1. **Crée les fichiers** :
```bash
touch README.md .gitignore
```

2. **Copie le contenu** dans chaque fichier

3. **Initialise Git** (si ce n'est pas déjà fait) :
```bash
git init
git add README.md .gitignore logic.py puzzle.py
git commit -m "Initial commit: Knights and Knaves puzzle solver"
```

4. **Structure finale** :
```
knights/
├── logic.py
├── puzzle.py
├── README.md
├── .gitignore
└── __pycache__/
    └── logic.cpython-312.pyc
```

