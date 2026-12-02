Voici l’audit complet de l’état actuel du projet sur la branche **`develop`**, incluant à la fois les **fonctionnalités manquantes**, les **modules mockés/incomplets**, les **bugs critiques** et le **nettoyage architectural** nécessaires pour rendre SmartRecruit v2.0 solide et prêt pour la production.

---

### 1. Bugs critiques & failles de sécurité (à corriger en priorité)

#### Sécurité & Authentification
* **Escalade de privilèges à l’inscription** : `POST /api/v1/auth/register` ([`routes/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/routes/auth.js)) accepte `role` dans `['admin', 'recruiter', 'candidate']` — n’importe qui peut s’inscrire comme `admin`.
* **Crashs runtime ESM (`require is not defined`)** : Le backend est en `"type": "module"` ([`backend/package.json`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/package.json)), mais 3 endroits appellent encore `require('../utils/auth')` :
  * `AuthController.resetPassword` ([`controllers/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/auth.js))
  * `refreshToken` et `requireTwoFactor` ([`middleware/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/middleware/auth.js))
* **Fuite de secrets dans les réponses API** : `register` et `login` ne retirent que `password_hash` et renvoient `two_factor_secret`, `email_verification_token` et `password_reset_token`.
* **Logout factice & Refresh Token non sécurisé** :
  * `AuthController.logout` écrit seulement un log d’audit sans révoquer les tokens.
  * `verifyRefreshToken` ([`utils/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/auth.js)) réutilise `config.jwt.secret` sans vérifier `payload.type === 'refresh'` (un access token peut servir de refresh token).
* **2FA non sécurisée et cassée côté Front** :
  * Côté Back : `setupTwoFactor` ne stocke pas le secret en base ; `enableTwoFactor` fait confiance au `secret` envoyé par le client ; aucun code de récupération (*backup codes*).
  * Côté Front : [`ProfilePage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/ProfilePage.vue) appelle `authStore.setup2FA()` et `authStore.disable2FA('current-code')` qui n’existent pas sur `useAuthStore` (`TypeError`), n’a pas de modale QR Code et mélange `twoFactorEnabled` (camelCase) et `two_factor_enabled` (snake_case).
* **Vérification email & tokens faibles** :
  * `generateEmailVerificationToken`, `generatePasswordResetToken` et `generateSecureToken` ([`utils/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/auth.js)) utilisent `Math.random()` au lieu de `crypto.randomBytes()`.
  * `login` ne vérifie pas `email_verified`, `verifyEmail` n’a pas d’expiration de token, et il n’existe pas d’endpoint pour renvoyer l’email de vérification.
* **Middleware `checkOwnership` cassé** : `req.baseUrl.split('/')[1]` vaut `'api'` sur `/api/v1/...`, et la comparaison `applications.candidate_id === req.userId` mélange `candidates.id` et `users.id` ([`middleware/auth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/middleware/auth.js)).
* **Fuite de stack/messages & headers** : `helmet()` est désactivé par défaut (`HELMET_ENABLED=false`) et le handler global d’erreur ([`backend/src/index.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/index.js)) expose `error.message` même en production.
* **Secrets exposés dans le dépôt** : [`backend/.env.example`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/.env.example) contient des identifiants/URLs réels Supabase et Redis Upstash (à nettoyer et faire tourner).

#### Erreurs SQL & Runtime Backend
* **Erreurs 500 garanties sur les notifications de candidatures** : [`controllers/applications.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/applications.js) insère des types non autorisés par l’enum PostgreSQL de [`009_create_notifications_table.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/database/migrations/009_create_notifications_table.js) (`'application_updated'`, `'application_document'`, `'application_score'`, `'application_note'`).
* **Préférences de notifications cassées** : `NotificationController.updatePreferences` ([`controllers/notifications.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/notifications.js)) écrit dans la colonne inexistante `users.notification_preferences` (la table `users` a `preferences`).
* **`NotificationService.getUserNotifications` renvoie toujours 0** : filtre `expires_at > now()` alors que `expiresAt` vaut `null` par défaut (`NULL > now()` est faux en SQL).
* **Lookup de webinaire par slug cassé** : `WebinarController.getWebinar` ([`controllers/webinars.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/webinars.js)) fait `.where('id', identifier).orWhere('slug', identifier)` — tout slug non-UUID provoque une erreur Postgres `22P02`.
* **Redis `setNX` invalide** : `cache.setNX` ([`config/redis.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/config/redis.js)) passe 3 arguments à `redisClient.setNX`, incompatible avec `redis@4.6.10`.
* **Mass-assignment & JSONB** : `JobController` et `CandidateController.updateProfile` passent `...req.body` directement à Knex sans liste blanche ni `JSON.stringify` systématique pour les colonnes `jsonb`.
* **Validation & tri SQL non sécurisés** : `getApplications` / `getJobApplications` passent `req.query.sort` directement dans `orderBy()`, `usersListValidation` utilise `body()` sur une route `GET`, et aucune route `/:id` ne valide le format UUID.

---

### 2. Modules Backend inachevés, mockés ou absents

| Module | État actuel & Manques |
| :--- | :--- |
| **Settings (`/api/v1/settings`)** | **100 % mocké** ([`controllers/settings.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/settings.js)). Aucune table `settings` en BDD ; `updateSettings` n’enregistre rien et tente d’auditer `entity_id: 'global'` (échoue sur colonne `uuid`). |
| **Automation & Email Templates & Contact** | **Totalement absents côté Backend** : le front appelle `/automation/rules*`, `/email-templates*` et `/contact`, mais aucun routeur/contrôleur/table n’existe dans `backend/`. |
| **Webinaires** | Seulement 4 routes (`GET /`, `GET /:identifier`, `POST /register`, `POST /`). Manquent : modification, annulation/suppression, transitions de statut (`live`/`ended`), liste des inscrits, désinscription, **suivi de présence** (`attended_count`, `attended_at`), vérification de capacité (`max_attendees`), **intégration vidéo/streaming** (`config.webinar` inutilisé), **invitations calendrier (.ics)** et **génération PDF** (certificats/rapports). |
| **Talent Engine (Parsing CV & Scoring IA)** | - `POST /:id/parse-cv` (`CandidateController.parseCV`) est un **stub** qui renvoie les données déjà en base sans relire le fichier.<br>- `ResumeParser` ([`utils/resumeParser.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/resumeParser.js)) ne gère **que le PDF** (pas de DOCX/DOC/TXT ni d’OCR sur images), ignore `education`/`experience`/`certifications`/`languages`, et son heuristique d’années (`20xx`) ou de compétences (`includes('ai')`) génère des faux positifs.<br>- `ScoringEngine` ([`utils/scoringEngine.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/scoringEngine.js)) est purement déterministe (`config.ai` inutilisé), donne **100/100 à un profil vide** si l’offre a des champs vides, plante si `skills` n’est pas un tableau de strings, et `candidates.smart_score` n’est jamais calculé ni persisté. |
| **Stockage Fichiers (S3)** | `config.s3` inutilisé, aucun SDK S3 installé : tout est stocké localement dans `uploads/` sans nettoyage des anciens avatars ni scan antivirus. |
| **Applications / Pipeline** | - `recalculateApplicationScores` et `apply()` utilisent deux formules de score différentes.<br>- Les colonnes de suivi (`first_contact_at`, `interview_date`, `offer_date`, `hired_date`, `rejection_date`, etc.) ne sont jamais remplies ; la planification d’entretiens (`POST /applications/:id/interviews` appelé par le front) n’existe pas.<br>- Table `interactions` ([`007_create_interactions_table.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/database/migrations/007_create_interactions_table.js)) jamais utilisée. |
| **Notifications, Emails & Cron** | - Push et SMS sont des `// TODO console.log` ([`services/notifications.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/services/notifications.js)).<br>- Template email `'notification'` manquant (fait planter l’envoi mail) ; clé `'webinar-reminder'` définie en double dans [`utils/email.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/email.js).<br>- Tâche Cron de minuit ([`utils/cron.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/utils/cron.js)) est un stub vide (`cleanupExpiredNotifications`, clôture des offres expirées, rappels de candidatures jamais exécutés) ; `bull` (file async) est installé mais inutilisé. |
| **WebSocket** | Un seul socket stocké par `user.id` (ouvrir un 2e onglet écrase le 1er), pas de heartbeat/ping, `getStats()` lit `ws.connectedAt` jamais défini. |
| **Analytics & Audit** | - `AnalyticsController` ignore le rôle recruteur (montre les totaux globaux), calcule mal `time-to-hire` (`updated_at - created_at`), et manque les routes `/metrics`, `/sources`, `/reports`, `/export/:type` attendues par le front.<br>- `AuditController` utilise des `innerJoin` qui cachent les logs système (`user_id = NULL`), `utils/audit.js` fait `JSON.parse()` sur un `jsonb` déjà parsé (`SyntaxError`), et l’export CSV n’échappe pas les virgules/guillemets. |
| **RGPD & Gestion compte** | Pas de suppression/anonymisation de compte (**droit à l’oubli**), pas d’export de données personnelles, pas de route de changement de mot de passe authentifié (`PUT /users/password`). |
| **Documentation API (Swagger)** | `/api/v1/docs` est annoncé par `GET /api/v1` mais non monté ; `swaggerDef.js` et `docs/swagger.json` sont absents. |

---

### 3. Frontend : Intégrations cassées, pages mockées & UX incomplète

#### Désynchronisations Front ↔ Back (appels 404 ou cassés)
* **Statut des offres incohérent** : Le front (`LandingPage.vue`, `JobsPublicPage.vue`, `JobsListPage.vue`, `stores/jobs.js`) filtre par `status: 'published'`, alors que le backend utilise `'open'` (`draft`, `open`, `closed`, `paused`, `archived`) → les listes publiques risquent de revenir vides.
* **Endpoints appelés par le front mais absents du backend** :
  * [`automation.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/automation.service.js) (`/automation/rules*`)
  * [`emailTemplates.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/emailTemplates.service.js) (`/email-templates*`)
  * [`contact.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/contact.service.js) (`/contact`)
  * [`webinars.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/webinars.service.js) (`PUT/DELETE /webinars/:id`, `start`, `end`, `registrations`, `attended`)
  * [`analytics.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/analytics.service.js) (`/metrics`, `/sources`, `/reports`, `/export/:type`)
  * [`audit.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/audit.js) (`/audit/logs/:id`, `/audit/logs/search`, `/audit/statistics`)
  * [`applications.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/applications.service.js) (`POST /applications` au lieu de `/applications/apply`, `POST /applications/:id/interviews`)
  * [`user.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/user.service.js) (`DELETE /users/:id` au lieu de `/users/:id/deactivate`, `PUT /users/password`)
  * [`auth.service.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/services/auth.service.js) (chemins 2FA et payload `refreshToken` incorrects)
* **Double client Axios & refresh cassé** : [`main.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/main.js) et [`useAuth.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/composables/useAuth.js) déstructurent `response.data.data.tokens` (toujours `undefined`), et [`useAudit.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/composables/useAudit.js) appelle `/api/v1/audit/...` sur un Axios ayant déjà `/api/v1` en `baseURL` (double préfixe `/api/v1/api/v1/...`).

#### Pages mockées, contrôles morts & bugs UI
* **Pages avec données statiques / placeholders** :
  * [`AnalyticsPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/AnalyticsPage.vue) : les deux zones de graphiques sont des placeholders (*"Graphique à connecter à l’API"*).
  * [`LandingPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/LandingPage.vue) & [`HomePage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/HomePage.vue) : compteurs/statistiques marketing (`500+`, `+12 %`, etc.) codés en dur ; côté candidat, `HomePage` affiche `0` avec de faux pourcentages de progression.
  * [`EmailTemplatesPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/EmailTemplatesPage.vue) : prévisualisation avec `'Jean Dupont'` en dur et bouton `+ Nouveau template` sans modale.
* **Liens et boutons non fonctionnels** :
  * [`LoginPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/LoginPage.vue) & [`RegisterPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/RegisterPage.vue) : lien `/forgot-password` inexistant (mène en 404) ; boutons OAuth **Google / Facebook** sans aucun handler `@click`.
  * [`TheSidebar.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/components/common/TheSidebar.vue) : *Tableau de bord* pointe vers `/` (Landing publique) au lieu de `/home`, et plusieurs routes authentifiées (`/applications`, `/webinars`, `/automation`, `/emails/templates`, `/settings`, `/notifications`) manquent dans le menu.
  * [`MainLayout.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/layouts/MainLayout.vue) : menu déroulant profil et `ThemeToggle` importés/définis mais absents du template.
* **Guards & permissions incohérents** : [`router/index.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/router/index.js) bloque `/analytics`, `/jobs/new`, `/jobs/:id/edit` et `/webinars/new` en `admin` uniquement, alors que le backend et `config/roles.js` les autorisent aux recruteurs. À l’inverse, `/applications/:id`, `/candidates/:id` et `/candidates/:id/cv` n’ont aucun `requiresRole`.
* **Bugs divers d’affichage et de logique** :
  * [`ApplicationDetailPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/ApplicationDetailPage.vue) : carte *"Offre concernée"* dupliquée, bloc *"Modifier ma candidature"* visible pour les recruteurs, textes tronqués (`"Non "`, `" à ..."`), `application.cv_url` ignoré.
  * [`CandidateDetailPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/CandidateDetailPage.vue) : `Object.entries(skill)` découpe les chaînes de compétences lettre par lettre.
  * [`CandidateAssignmentPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/CandidateAssignmentPage.vue) : manipule des candidatures au lieu de candidats.
  * [`JobsPublicPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/JobsPublicPage.vue) : affiche les salaires en `£` + bug de précédence `||` / `&&`.
  * [`JobApplyPage.vue`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/src/pages/JobApplyPage.vue) : redirige immédiatement avant d’afficher `scanResults`.
  * **Système de toasts fragmenté** : `App.vue` n’affiche que `useToastStore`, ignorant `useUI()` et `useNotifications()` (et plusieurs composants appellent `useNotifications().showNotification` qui n’existe pas).
  * **Responsive incomplet** : le commit `respnsive admin 95%` est resté sur `origin/feature/talent_engine_and_files` (non fusionné dans `develop`).

---

### 4. Architecture, Dette technique, Tests & Outillage

* **Zéro test automatisé** :
  * `backend/` (`jest`, `supertest` installés) et `frontend/` (`vitest`, `@vue/test-utils`, `jsdom` installés) ne contiennent **aucun** fichier `*.test.*` / `*.spec.*`, aucune config Jest/Vitest et aucun test E2E (Playwright/Cypress).
* **Linting & Formatage non configurés** :
  * [`frontend/eslint.config.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/eslint.config.js) et [`frontend/prettier.config.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/prettier.config.js) font **0 octet**.
  * `backend/` lance `eslint src/**/*.js` sans aucun fichier de config ESLint.
  * [`frontend/jsconfig.json`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/frontend/jsconfig.json) contient `"jsx": "react-jsx"` dans un projet Vue 3.
* **Code mort & doublons à nettoyer** :
  * Backend : [`controllers/applications_fixed.js`](file:///c:/Users/caleb.kpanou/Documents/all/Projet_Smart_Recruit_Ligue_2_Mars_2026/backend/src/controllers/applications_fixed.js) inutilisé, préfixe de migration `009_` en double (`009_alter_audit_trail_entity_id_nullable.js` et `009_create_notifications_table.js`), helper `addSoftDelete` inutile (aucune table n’a `deleted_at`).
  * Frontend : coexistence confuse entre `pages/` (33 routes) et `views/` (wrappers inutilisés + une vingtaine de fichiers vides de 0 octet sous `views/core/`, `views/engagement/`, `views/identity/`, `views/talent/`), plus ~30 fichiers vides dans `components/`, `services/` (`services/index.js` exporte des fichiers de 0 octet !), `plugins/` (`permission.js` vs `permissions.js`) et 4 implémentations différentes de l’Audit Trail.
* **Uniformisation Git / Docs sur `develop`** :
  * L’uniformisation `.gitignore` + `README.md` réalisée précédemment se trouvait sur `main` — pensez à l’appliquer/fusionner aussi sur `develop` (et à supprimer `package-lock.json` orphelin à la racine).
* **CI/CD & Conteneurisation** : Aucun `Dockerfile`, `docker-compose.yml` (Node + PostgreSQL + Redis), ni pipeline GitHub Actions (lint + tests + build).

---

### 5. Ce qu’il faut ajouter/finaliser pour le rendre « imbattable »

En plus de corriger tous les points ci-dessus, voici ce qui fera vraiment la différence pour un ATS moderne :
1. **Vrai moteur IA & Parsing multi-formats** : supporter DOCX/DOC/images (OCR) en plus du PDF, extraire réellement expériences/formations/langues, implémenter un vrai matching pondéré/sémantique (ou via LLM/embeddings) avec explication détaillée du score et calcul automatique de `candidates.smart_score`.
2. **Pipeline Kanban complet & Entretiens** : drag & drop persistant avec historique des transitions (`interactions`), notes horodatées, planification d’entretiens avec créneaux, liens visio et génération `.ics`.
3. **Module Webinaires bout-en-bout** : CRUD complet, contrôle de capacité, suivi des présences (`attended` / `no_show`), intégration visio/live, rappels automatisés et génération de certificats/rapports PDF.
4. **Temps réel & Communication** : WebSocket multi-onglets fiable (notifications live, badge non-lus synchronisé), vrai éditeur de templates d’emails persistés en BDD, et moteur de règles d’automatisation exécuté via **Bull Queue + Redis**.
5. **Analytics visuels & Export** : brancher une librairie de graphiques (ex. Chart.js / ECharts) sur de vraies métriques filtrables par date/offre/source, avec export CSV/PDF propre.
6. **Conformité & Production** : Swagger UI fonctionnel (`/api/v1/docs`), stockage objet S3/Supabase Storage pour CV et avatars, RGPD complet (suppression/anonymisation + export JSON/ZIP), suite de tests Backend (Jest + Supertest) et Frontend (Vitest + Playwright) + Docker Compose pour lancer tout le projet en 1 commande.

Si vous le souhaitez, je peux vous proposer un **plan d’action priorisé par sprints** ou commencer directement à corriger les chantiers critiques sur `develop`.