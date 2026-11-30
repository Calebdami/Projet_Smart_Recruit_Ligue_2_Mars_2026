# 🚀 SmartRecruit v2.0

**Écosystème de Recrutement Prédictif & Engagement Candidat**

SmartRecruit transforme la gestion classique des candidatures (ATS) en une plateforme d'intelligence décisionnelle réunissant un backend RESTful Node.js/Express et un frontend moderne Vue 3 dans un dépôt unique.

---

## 📁 Structure du Dépôt

```text
.
├── backend/                 # API RESTful Node.js / Express
│   ├── src/
│   │   ├── config/          # Configuration (PostgreSQL, Redis, env)
│   │   ├── controllers/     # Contrôleurs API
│   │   ├── database/        # Migrations & seeds Knex
│   │   ├── middleware/      # Authentification, RBAC, rate-limiting
│   │   ├── routes/          # Définition des routes API (/api/v1)
│   │   ├── utils/           # Cron jobs, email, parsing CV, scoring IA
│   │   └── index.js         # Point d'entrée du serveur
│   ├── knexfile.js          # Configuration Knex
│   ├── .env.example         # Exemple de variables d'environnement backend
│   └── package.json
├── frontend/                # Application SPA Vue 3 / Vite
│   ├── src/
│   │   ├── assets/          # Ressources statiques
│   │   ├── components/      # Composants Vue réutilisables
│   │   ├── composables/     # Logique réactive partagée
│   │   ├── config/          # Configuration frontend
│   │   ├── directives/      # Directives Vue personnalisées
│   │   ├── layouts/         # Mises en page (Auth, Main, etc.)
│   │   ├── pages/           # Pages principales
│   │   ├── router/          # Configuration Vue Router 4
│   │   ├── services/        # Appels API (Axios)
│   │   ├── stores/          # Stores Pinia
│   │   ├── utils/           # Fonctions utilitaires
│   │   ├── validators/      # Schémas de validation
│   │   ├── views/           # Vues applicatives
│   │   ├── App.vue
│   │   └── main.js
│   ├── .env.example         # Exemple de variables d'environnement frontend
│   └── package.json
├── Processus.md             # Organisation d'équipe et workflow Agile
├── .gitignore               # Configuration Git unifiée à la racine
└── README.md                # Documentation principale du projet
```

---

## 🛠️ Stack Technique

### Backend (`backend/`)
- **Runtime & Framework** : Node.js (18+, ESM) & Express.js
- **Base de données & Cache** : PostgreSQL (`pg`, `postgres`), Knex.js (migrations/seeds), Redis (`redis`, Bull queues)
- **Sécurité & Auth** : JWT (`jsonwebtoken`), bcrypt (`bcryptjs`), 2FA TOTP (`speakeasy`, `qrcode`), Helmet, CORS, `express-rate-limit`
- **Validation & Documentation** : Joi, `express-validator`, Swagger (`swagger-jsdoc`, `swagger-ui-express`)
- **Métier & Utilitaires** : Parsing CV (`pdf-parse`), scoring NLP (`natural`), upload (`multer`, `sharp`), emails (`nodemailer`), tâches planifiées (`node-cron`), logs (`winston`)
- **Tests & Qualité** : Jest, Supertest, ESLint

### Frontend (`frontend/`)
- **Framework** : Vue 3 (Composition API) & Vite 5
- **État & Routing** : Pinia, Vue Router 4
- **HTTP & Utilitaires** : Axios, `@vueuse/core`, `date-fns`, `lodash-es`, `qrcode`
- **UI & Style** : Tailwind CSS, `lucide-vue-next`
- **Tests & Qualité** : Vitest, `@vue/test-utils`, `jsdom`, ESLint, Prettier

---

## ✨ Fonctionnalités Principales

- **🔐 Authentification & Sécurité (RBAC)** : Connexion/inscription JWT avec refresh tokens, authentification à deux facteurs (2FA TOTP + QR code), gestion des rôles et permissions (Admin, Manager, Recruteur, Candidat), protection par guards et directives UI.
- **📋 Gestion du Recrutement (Core Recruiting)** : CRUD des offres d'emploi et des candidatures, suivi du pipeline de recrutement.
- **🧠 Talent Engine & Parsing CV** : Extraction et parsing automatique des CV, upload de fichiers, algorithme de scoring et matching compétences/postes.
- **🎥 Webinaires & Notifications** : Gestion de webinaires, rappels et notifications email via cron jobs et files Bull.
- **📊 Audit Trail & Profils** : Journalisation des actions utilisateurs, gestion des profils et interface d'administration.

---

## 🚀 Installation & Démarrage

### Prérequis
- **Node.js** `>= 18.0.0` et **npm** `>= 8.0.0`
- **PostgreSQL** (14+ recommandé)
- **Redis** (6+ recommandé)

### 1. Cloner le dépôt

```bash
git clone <repository-url>
cd Projet_Smart_Recruit_Ligue_2_Mars_2026
```

### 2. Configurer et lancer le Backend

```bash
cd backend
npm install
cp .env.example .env
# Éditer backend/.env avec vos identifiants PostgreSQL, Redis, JWT et SMTP
```

Exécuter les migrations (et optionnellement les seeds), puis démarrer le serveur :

```bash
npm run migrate
npm run seed        # optionnel
npm run dev         # serveur de développement (port 3000 par défaut)
```

En production :

```bash
npm start
```

### 3. Configurer et lancer le Frontend

Dans un second terminal, depuis la racine du projet :

```bash
cd frontend
npm install
cp .env.example .env
# Vérifier VITE_API_BASE_URL=http://localhost:3000/api dans frontend/.env
npm run dev         # serveur Vite (http://localhost:5173 par défaut)
```

Build de production et prévisualisation :

```bash
npm run build
npm run preview
```

---

## ⚙️ Variables d'Environnement

### Backend (`backend/.env`)
Référez-vous à `backend/.env.example` pour la liste complète. Variables principales :

| Variable | Description | Défaut / Exemple |
| :--- | :--- | :--- |
| `NODE_ENV` | Environnement d'exécution | `development` |
| `PORT` | Port du serveur Express | `3000` |
| `API_VERSION` | Préfixe de version de l'API | `v1` |
| `DB_URL` / `DB_HOST` | Connexion PostgreSQL | — |
| `REDIS_URL` | Connexion Redis | — |
| `JWT_SECRET` | Clé secrète JWT | — |
| `TWO_FACTOR_SECRET_BASE` | Clé de base pour le 2FA | — |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` | Configuration SMTP pour l'envoi d'emails | — |
| `CORS_ORIGIN` | Origines autorisées | `http://localhost:3000,http://localhost:3001` |

### Frontend (`frontend/.env`)
Référez-vous à `frontend/.env.example` :

| Variable | Description | Défaut |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | URL de base de l'API backend | `http://localhost:3000/api` |
| `VITE_APP_NAME` | Nom de l'application | `SmartRecruit` |
| `VITE_APP_VERSION` | Version affichée | `1.0.0` |
| `VITE_DEV_MODE` | Mode développement | `true` |

---

## 📚 Endpoints API Principaux

Base API : `http://localhost:3000/api/v1`

- `GET /health` : Vérification de l'état de l'API, PostgreSQL et Redis
- `GET /api/v1` : Informations et liste des endpoints de l'API
- `/api/v1/auth` : Authentification, inscription, refresh token, 2FA
- `/api/v1/users` : Gestion des utilisateurs et profils
- `/api/v1/candidates` : Gestion des candidats et CV
- `/api/v1/jobs` : Gestion des offres d'emploi
- `/api/v1/applications` : Gestion des candidatures et pipeline
- `/api/v1/webinars` : Gestion des webinaires
- `/api/v1/docs` : Documentation API (Swagger)

---

## 🧪 Tests & Qualité de Code

### Backend (`cd backend`)
```bash
npm test              # Lancer les tests Jest
npm run test:watch    # Mode watch
npm run test:coverage # Couverture de code
npm run lint          # Vérification ESLint
npm run lint:fix      # Correction ESLint
npm run docs          # Générer docs/swagger.json
```

### Frontend (`cd frontend`)
```bash
npm test              # Lancer les tests Vitest
npm run test:ui       # Interface Vitest
npm run test:coverage # Couverture de code
npm run lint          # Vérification ESLint
npm run lint:fix      # Correction ESLint
npm run format        # Formatage Prettier
```

---

## 🤝 Contribution

1. Créer une branche à partir de `develop` (`git checkout -b feature/ma-fonctionnalite`)
2. Effectuer vos modifications et vérifier le lint / les tests
3. Commiter vos changements et ouvrir une Pull Request vers `develop`

---

## 📝 Licence

Ce projet est distribué sous licence **MIT**.
