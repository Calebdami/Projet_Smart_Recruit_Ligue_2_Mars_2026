Je commence par lire la méthode pour ouvrir l'archive, puis j'explore le projet.

Le projet contient déjà un `bilan.md`. Je vérifie ses affirmations dans le code réel plutôt que de les reprendre telles quelles.

J'ai lu le code, pas seulement le `bilan.md`. Son contenu est exact : j'ai recoupé ses points principaux dans le code (inscription en `admin`, `require()` dans un projet ESM, `Math.random()` pour les tokens, cron vide, Settings mocké, absence de tests ou Docker). En revanche il ne parle que de l'existant. Il ne couvre pas ce qu'un ATS complet doit offrir.

**Hypothèse sur « surveillance » :** je l'ai prise dans les deux sens : le suivi et l'observabilité du processus, et la télésurveillance (proctoring) des tests et entretiens. Dis-moi si tu pensais à autre chose.

## 0. État réel du projet

C'est un **prototype avancé**, pas encore un MVP fiable.

- **149 fichiers sur 354 sont vides (0 octet)** : hooks, validators, services, composants `talent/`, `engagement/`, `identity/`, vues.
- **Ce qui fonctionne en grande partie :** auth de base, offres, candidatures, pipeline à 9 statuts, kanban, notifications, audit, WebSocket, webinaires de base.
- **Dépendances absentes de `package.json` :** aucune bibliothèque de graphiques, d'OCR, de lecture DOCX, de génération PDF, de calendrier `.ics`, de SDK S3, de SMS/push, de LLM, d'i18n ni d'éditeur riche.
- **Secrets :** `backend/.env` est dans le zip, avec une `REDIS_URL` de 126 caractères (probablement un vrai identifiant) et un `JWT_SECRET` de 8 caractères seulement. Fais tourner ces secrets et ne partage plus cette archive. Le README mentionne un `.env.example` qui n'est pas dans l'archive.

## A. Terminer et corriger l'existant (tout ce qui est cassé, mocké ou partiel)

**Sécurité et auth (bloquant)**
- Inscription libre en `admin` : retirer `role` du body, forcer `candidate`, créer recruteurs et admins par invitation.
- `require()` en ESM : 3 crashs (resetPassword, refreshToken, requireTwoFactor).
- Tokens de vérification et de reset générés avec `Math.random()` : passer à `crypto.randomBytes`, avec expiration.
- Refresh token : vérifier `type === 'refresh'`, le faire tourner (rotation), le stocker et le révoquer. Le logout doit invalider la session.
- 2FA : stocker le secret côté serveur, ajouter des codes de secours, corriger le front (`setup2FA` et `disable2FA` n'existent pas dans le store) et ajouter la modale QR code.
- Réponses API qui fuient `two_factor_secret` et les tokens.
- `checkOwnership` cassé, `helmet` désactivé par défaut, `error.message` exposé en production.
- Mass-assignment (`...req.body` dans Knex) et `sort` injecté dans `orderBy`.
- Blocage de compte après échecs de connexion, vérification email obligatoire avant login, renvoi de l'email de vérification.
- Changement de mot de passe authentifié (`PUT /users/password`) et page « mot de passe oublié » (le lien mène en 404).
- Boutons OAuth Google et Facebook sans handler.

**Erreurs runtime**
- Types de notifications hors enum PostgreSQL : 500 garanti sur les notifications de candidature.
- `users.notification_preferences` n'existe pas.
- `getUserNotifications` renvoie toujours 0 (`NULL > now()`).
- Lookup de webinaire par slug : erreur `22P02`.
- `cache.setNX` incompatible avec `redis@4`.
- `JSON.parse` sur du jsonb déjà parsé dans `utils/audit.js`.
- Template email `notification` manquant, clé `webinar-reminder` dupliquée.
- Deux formules de score différentes (`apply` et `recalculate`).
- `smart_score` jamais calculé ni persisté.

**Modules absents ou mockés côté backend**
- Settings 100 % mocké, sans table.
- Automation, Email Templates et Contact : le front les appelle, le backend n'a rien.
- Webinaires : 4 routes seulement. Manquent modification, suppression, démarrage/fin, liste des inscrits, désinscription, présence, capacité maximale.
- Entretiens : `POST /applications/:id/interviews` n'existe pas.
- Table `interactions` jamais utilisée. Colonnes de dates jamais remplies (`first_contact_at`, `interview_date`, `offer_date`, `hired_date`).
- Analytics : `/metrics`, `/sources`, `/reports`, `/export` absents, `time-to-hire` mal calculé, recruteur non filtré.
- Cron de minuit vide, `bull` installé mais inutilisé, push et SMS en `console.log`.
- WebSocket : un seul socket par utilisateur (le 2ᵉ onglet écrase le 1ᵉʳ), pas de heartbeat.
- Swagger annoncé mais non monté.
- Fichiers stockés en local, sans S3 ni antivirus.

**Frontend**
- Statut d'offre `published` (front) contre `open` (back) : les listes publiques risquent d'être vides.
- Désynchronisations d'endpoints (liste dans le bilan), double client Axios, refresh cassé, double préfixe `/api/v1/api/v1`.
- Pages mockées : Analytics (graphiques placeholders), compteurs marketing codés en dur, prévisualisation d'email avec « Jean Dupont », bouton « Nouveau template » sans modale.
- Guards incohérents : `/analytics` et `/jobs/new` réservés à l'admin alors que le recruteur y a droit côté back, et `/candidates/:id` sans contrôle de rôle.
- Bugs d'affichage : compétences découpées lettre par lettre, salaires en `£`, carte en double, redirection avant `scanResults`.
- Sidebar incomplète, menu profil et `ThemeToggle` absents du template.
- Système de toasts fragmenté en trois implémentations. Responsive admin non fusionné dans `develop`.
- Ménage : `applications_fixed.js`, deux migrations `009_`, `views/` contre `pages/`, 4 implémentations de l'Audit Trail, `jsconfig` avec `react-jsx`.

## B. Fonctionnalités à construire, par étape du recrutement

**1. Besoin et ouverture de poste**
- Demande de recrutement (réquisition) avec workflow d'approbation, budget et effectif.
- Gabarits de postes réutilisables et pipeline configurable par offre (le pipeline actuel est un enum figé).
- Équipe de recrutement par offre (recruteur, hiring manager, interviewers) avec permissions dédiées.

**2. Offres et diffusion**
- Éditeur riche et assistant IA de rédaction, détection de langage biaisé.
- Page carrière personnalisable (marque, domaine propre), SEO, données structurées Google for Jobs (JSON-LD), flux XML pour les agrégateurs.
- Multiposting (LinkedIn, Indeed, job boards locaux), planification de publication et d'expiration, offres multilingues FR/EN, alertes emploi pour candidats.
- Clonage, archivage, duplication d'offre, lien de partage avec suivi de source (UTM).

**3. Sourcing**
- Vivier de talents (CRM) : tags, listes, recherche avancée et booléenne, recherche sémantique.
- Import en masse de CV, extension navigateur, détection et fusion des doublons (le hash sémantique existe, rien n'en est fait).
- Cooptation avec primes, portail agences, campagnes de réengagement des anciens candidats.

**4. Candidature**
- Candidature mobile en moins de 2 minutes, pré-remplissage depuis le CV parsé, candidature via LinkedIn ou Google, sauvegarde de brouillon.
- Questions éliminatoires (knock-out) avec règles, chatbot de pré-qualification, consentement RGPD journalisé, accusé de réception, suivi de statut côté candidat.
- Accessibilité WCAG, candidature sans compte, portail candidat complet (documents, rendez-vous, offres).

**5. Évaluation et sélection**
- Parsing multi-formats : DOCX, images avec OCR, extraction réelle des expériences, formations, langues et certifications.
- Matching sémantique (embeddings ou LLM) avec explication du score, pondérations par offre, classement explicable.
- Tests techniques (QCM, codage avec exécution sandbox), tests de personnalité et de logique, bibliothèque de tests, tests personnalisés, correction automatique.
- Entretien vidéo différé (le candidat enregistre ses réponses), CV anonymisé (blind hiring), grilles d'évaluation (scorecards) structurées.
- Vérification des références, vérification des diplômes et antécédents.

**6. Entretiens**
- Intégration Google/Outlook Calendar, créneaux, prise de rendez-vous par le candidat, gestion des fuseaux horaires.
- Visio intégrée (Jitsi, Daily, Meet ou Zoom), invitations `.ics`, rappels automatiques, panels multi-interviewers, relances automatiques sur les retours manquants.
- Enregistrement et transcription, résumé IA, comparaison de candidats côte à côte, décision collective.

**7. Collaboration**
- Commentaires avec @mentions, notes privées ou partagées, tâches et rappels, activité par candidat (fil complet issu d'`interactions`).
- Portail hiring manager : shortlist à valider, retours en un clic.
- Notifications Slack/Teams.

**8. Offre et embauche**
- Génération de lettres d'offre depuis des modèles, circuit d'approbation, signature électronique, contre-offres et suivi des négociations.
- Pré-embauche : collecte de documents, formulaires, checklist.
- Export vers SIRH/paie, passage candidat → employé, suivi de l'intégration.

**9. Communication candidat**
- Éditeur de templates persistés avec variables, séquences et automatisations (le moteur de règles doit tourner sur Bull + Redis), emails de refus avec retour constructif.
- SMS et WhatsApp (très pertinent au Bénin), centre de messages bidirectionnel candidat ↔ recruteur, préférences et désabonnement, sondage de satisfaction candidat (NPS).

**10. Analytics et pilotage**
- Entonnoir de conversion par étape, time-to-fill et time-to-hire corrects, coût par embauche, performance par source, qualité d'embauche, productivité par recruteur.
- Indicateurs de diversité, prévisions, tableaux de bord personnalisables, rapports planifiés, export CSV/PDF/Excel, filtres par date, offre et source.

**11. Webinaires et engagement (déjà amorcé)**
- CRUD complet, capacité, présence et absence, live intégré, replay, certificats PDF, rappels, questions-réponses, sondages, rapports.

**12. Surveillance et traçabilité**
- Suivi de bout en bout : audit exhaustif (les logs système sont aujourd'hui cachés par des `innerJoin`), export CSV propre, historique des transitions, alertes sur les candidatures bloquées (SLA par étape).
- Proctoring des tests : détection de changement d'onglet ou de plein écran, capture webcam périodique, vérification d'identité (pièce + selfie), détection de plagiat de code, journal d'incident, relecture par un humain. Il exige consentement explicite, minimisation des données et base légale claire, car ce sont des données sensibles.
- Piste d'audit des décisions automatisées (le score IA doit rester explicable et contestable).

**13. Conformité**
- Droit à l'oubli et anonymisation, export des données personnelles (JSON/ZIP), politique de rétention et purge automatique, registre des consentements, conformité APDP/RGPD.
- Transparence et audit des biais de l'IA de scoring (le recrutement est un usage à haut risque dans l'AI Act européen).
- CGU et pages légales réelles, journalisation des accès aux données sensibles.

**14. Plateforme et entreprise**
- Multi-organisations (multi-tenant) avec isolation des données, rôles personnalisables, SSO (SAML/OIDC), provisioning SCIM.
- API publique documentée avec clés et webhooks, intégrations (Slack, Teams, Zapier, calendriers), champs personnalisés.
- Facturation et plans si SaaS, marque blanche, recherche globale, import/export CSV, actions groupées, recherches sauvegardées.
- Internationalisation (FR/EN), PWA ou application mobile, mode hors-ligne partiel.

## C. Socle technique (non fonctionnel)

- **Tests :** 0 aujourd'hui. Il faut Jest et Supertest (back), Vitest (front), Playwright (E2E), avec un seuil de couverture.
- **Outillage :** ESLint et Prettier réels, hooks pre-commit, CI GitHub Actions (lint, tests, build, audit des dépendances).
- **Déploiement :** Dockerfiles, docker-compose (Node, PostgreSQL, Redis), environnements dev, staging et prod, migrations automatisées, sauvegardes et plan de reprise.
- **Performance :** pagination partout, index SQL, cache Redis, recherche plein texte PostgreSQL ou Elasticsearch, files de traitement (Bull) pour parsing, emails et exports, stockage objet avec CDN.
- **Observabilité :** Sentry (la variable existe), logs structurés (Winston est installé), métriques, traçage, alertes, page de statut.
- **Sécurité :** scan antivirus des fichiers, validation stricte des uploads, rate limiting par utilisateur, CSRF, CSP, rotation des secrets, gestionnaire de secrets, audit OWASP et test d'intrusion.
- **Documentation :** Swagger, README à jour, guide de contribution.

## D. Ordre réaliste

« Imbattable » face à Greenhouse, Lever, Workable ou Teamtailor représente des années de travail pour une grande équipe. Pour avancer sans te disperser :

1. **Stabiliser (priorité absolue) :** section A sécurité et erreurs runtime, tests, Docker et CI. Rien d'autre ne tient sans ça.
2. **Cœur ATS complet :** entretiens et calendrier, templates et automatisations, analytics réels, parsing multi-formats, portail candidat, RGPD.
3. **Différenciants :** matching sémantique explicable, tests et proctoring, entretien vidéo différé, WhatsApp/SMS, page carrière et multiposting.
4. **Entreprise :** multi-tenant, SSO, API publique et webhooks.

Je peux te sortir ce backlog dans un fichier (Markdown ou Excel, avec priorité, effort et dépendances) ou attaquer directement le premier lot, c'est-à-dire les failles de sécurité et les crashs ESM sur `develop`.