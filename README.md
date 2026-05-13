# CIEL / Maths – Première
**Supports pédagogiques progressifs et participatifs**
Éric MORMIN · EKM Conseils · La Salle Saint-Nicolas, Issy-les-Moulineaux

---

## 📚 Contenu du projet

| Module | Thème | Éléments |
|--------|-------|----------|
| 01 | Logique et conditions | Cours 5 étapes · checks interactifs · 3 exercices · QCM 20 q. |
| 02 | Boucles et répétitions | Cours 5 étapes · checks interactifs · 3 exercices · QCM 20 q. |
| 03 | Tableaux et données | Cours 5 étapes · checks interactifs · 3 exercices · QCM 20 q. |
| 04 | Réseaux et décision | Cours 5 étapes · checks interactifs · 3 exercices · QCM 20 q. |
| QCM | QCM Synthèse 40 questions | 10 questions par module · correction auto |
| DS | Devoir Surveillé 1h30 | 4 exercices · 20 pts · corrigé conditionnel |

## 🚀 Déploiement GitHub + Netlify

### Étape 1 – Préparer le repo GitHub

```bash
cd ciel-maths
git init
git add .
git commit -m "feat: project init – v2 enrichi"

# Créer le repo sur github.com, puis :
git remote add origin https://github.com/VOTRE-COMPTE/ciel-maths-premiere.git
git push -u origin main

# Créer la branche prof
git checkout -b prof
git push -u origin prof
git checkout main
```

### Étape 2 – Site ÉLÈVE (branche main)

1. Sur [app.netlify.com](https://app.netlify.com), cliquer **Add new site → Import from Git**
2. Choisir le repo `ciel-maths-premiere`, branche **main**
3. Build command : `npm run build` · Publish directory : `dist`
4. Aucune variable d'environnement
5. Déployer → donner l'URL aux élèves

### Étape 3 – Site PROFESSEUR (branche prof)

1. Créer un second site Netlify depuis le même repo, branche **prof**
2. Build command : `npm run build` · Publish directory : `dist`
3. Ajouter la variable d'environnement : `PUBLIC_PROF_MODE` = `1`
4. Activer **Site protection → Password** dans Site settings
5. Réserver l'URL et le mot de passe au professeur

> ℹ️ Le fichier `netlify.toml` configure automatiquement `PUBLIC_PROF_MODE=1` pour la branche `prof`.

## 🛠️ Développement local

```bash
npm install
npm run dev        # serveur de développement http://localhost:4321

# Tester le mode prof en local :
PUBLIC_PROF_MODE=1 npm run dev
```

## 📁 Structure du projet

```
ciel-maths/
├── public/
│   ├── styles/global.css          ← Design system v2
│   └── assets/img/                ← Logo La Salle (à ajouter)
├── src/
│   ├── layouts/Layout.astro       ← Gabarit avec navigation
│   └── pages/
│       ├── index.astro            ← Accueil
│       ├── logique-et-conditions/ ← Module 1
│       ├── boucles-et-repetitions/← Module 2
│       ├── tableaux-et-donnees/   ← Module 3
│       ├── reseaux-et-decision/   ← Module 4
│       └── evaluations/
│           ├── qcm-synthese/      ← QCM 40 questions
│           └── devoir-surveille/  ← DS 20 pts
├── astro.config.mjs
├── netlify.toml
└── package.json
```

## 🖼️ Logo

Placer le logo dans `public/assets/img/logo-lasalle-st-nicolas.png`.
Si absent, l'en-tête s'affiche sans logo (graceful degradation).

## ⚙️ Mode professeur

La variable `PUBLIC_PROF_MODE=1` active :
- Solutions des exercices affichées directement
- Notes professeur visibles
- Explications QCM affichées après correction
- Corrigés et barème du DS visibles
- Bannière violette "VERSION PROFESSEUR"
- `<meta name="robots" content="noindex">` (non indexé par Google)

---
© 2026 Éric MORMIN – EKM Conseils – Tous droits réservés
