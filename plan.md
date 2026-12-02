# Plan pour tout terminer

**Hypothèse :** 1 à 2 développeurs à plein temps. Avec 2 personnes, compte environ **8 à 9 mois**. Seul, compte plutôt **14 à 18 mois**. Les durées ci-dessous sont pour 2 personnes ; double-les si tu es seul. Les phases sont dans cet ordre parce que chacune dépend de la précédente.

## Phase 0 : Préparation (3 à 4 jours)

- Faire tourner tous les secrets (Redis, SMTP, JWT) et ne plus partager `backend/.env`. Créer un vrai `.env.example` sans valeurs.
- Fusionner la branche responsive dans `develop` et uniformiser `.gitignore` et README.
- Supprimer le code mort : `applications_fixed.js`, les ~149 fichiers vides, `views/` en doublon, les 3 implémentations de l'Audit Trail en trop, la migration `009_` en double.
- Choisir la stack manquante une fois pour toutes : stockage S3 ou Supabase Storage, LLM/embeddings, fournisseur visio, SMS/WhatsApp, bibliothèque de graphiques, i18n.
- Mettre en place les branches (`main`, `develop`, une branche par fonctionnalité) et un tableau de suivi tiré du backlog.

## Phase 1 : Stabiliser (semaines 1 à 4)

**Objectif :** une application qui ne plante pas et qu'on peut déployer sans risque.

| Semaine | Contenu |
|---|---|
| 1 | Failles critiques : inscription en `admin`, `require()` ESM, tokens avec `crypto`, secrets dans les réponses API, `helmet` activé, erreurs masquées en production, mass-assignment, tri SQL |
| 2 | Auth complète : refresh avec rotation et révocation, logout réel, 2FA correcte (back et front), codes de secours, mot de passe oublié, vérification email, verrouillage après échecs |
| 3 | Erreurs runtime (enum notifications, préférences, slug webinaire, `setNX`, audit), synchronisation front ↔ back (statuts, endpoints, un seul client Axios), guards de rôles, toasts unifiés |
| 4 | Docker Compose (Node, PostgreSQL, Redis), CI GitHub Actions (lint, tests, build), ESLint/Prettier réels, premiers tests Jest/Supertest sur auth, offres, candidatures |

**Critère de sortie :** `docker compose up` lance tout. Les parcours inscription, connexion, candidature, changement de statut passent en test automatisé. Plus aucune erreur 500 connue.

## Phase 2 : Cœur ATS complet (semaines 5 à 12)

**Objectif :** un ATS utilisable en production par une vraie équipe.

- **Semaines 5-6, pipeline et collaboration :**
  - Pipeline configurable par offre (étapes personnalisées).
  - Historique des transitions via `interactions`, notes avec @mentions, tâches.
  - Équipe de recrutement par offre et portail hiring manager.
  - Remplissage des dates de suivi.
- **Semaines 7-8, entretiens :**
  - Table `interviews`, créneaux, prise de rendez-vous par le candidat.
  - Google/Outlook Calendar, invitations `.ics`, visio intégrée, rappels.
  - Scorecards, retours structurés, relances automatiques.
- **Semaines 9-10, communication :**
  - Templates d'emails persistés avec variables et éditeur, moteur d'automatisation sur Bull + Redis.
  - Emails de refus, vrai cron (expiration d'offres, purge, rappels).
  - Contact, Settings réels avec table dédiée.
- **Semaine 11, stockage et fichiers :**
  - Stockage objet S3, antivirus, nettoyage des anciens avatars.
  - WebSocket multi-onglets avec heartbeat, notifications temps réel fiables.
- **Semaine 12, analytics :**
  - Métriques réelles : entonnoir, time-to-hire, sources, filtrage par rôle.
  - Graphiques branchés, export CSV/PDF.

**Critère de sortie :** une offre peut aller de la création à l'embauche sans sortir de la plateforme, avec entretien planifié et emails automatiques.

## Phase 3 : Intelligence et engagement (semaines 13 à 20)

- **Semaines 13-15, parsing et matching :**
  - Parsing PDF, DOCX et images (OCR), extraction des expériences, formations, langues.
  - Matching sémantique avec explication du score, pondérations par offre, `smart_score` persisté.
  - Dédoublonnage et fusion de candidats.
- **Semaines 16-17, vivier et sourcing :**
  - Vivier de talents avec tags et listes, recherche avancée et plein texte, import en masse.
  - Cooptation, alertes emploi, réengagement.
- **Semaines 18-19, candidature et portail candidat :**
  - Candidature mobile simplifiée, pré-remplissage, brouillons, questions éliminatoires, connexion Google/LinkedIn.
  - Portail candidat complet (statut, documents, rendez-vous).
- **Semaine 20, webinaires bout en bout :**
  - CRUD, capacité, présence, live intégré, replay, certificats PDF, rapports.

**Critère de sortie :** les CV sont lus et classés automatiquement avec un score explicable, et le candidat suit tout depuis son espace.

## Phase 4 : Différenciants et surveillance (semaines 21 à 28)

- **Semaines 21-23, évaluation :**
  - Bibliothèque de tests (QCM, logique, personnalité), tests de codage avec exécution en sandbox, correction automatique.
  - Entretien vidéo différé.
  - CV anonymisé (blind hiring).
- **Semaines 24-25, proctoring :**
  - Détection de changement d'onglet et de plein écran, captures webcam périodiques, vérification d'identité, détection de plagiat de code.
  - Journal d'incidents avec relecture humaine.
  - Consentement explicite et durée de conservation limitée, c'est un prérequis légal avant de livrer ce module.
- **Semaine 26, offre et embauche :**
  - Lettres d'offre générées, circuit d'approbation, signature électronique.
  - Pré-embauche, vérification de références, export vers SIRH/paie.
- **Semaines 27-28, canaux et diffusion :**
  - SMS et WhatsApp, centre de messages bidirectionnel.
  - Page carrière personnalisable, SEO et JSON-LD Google for Jobs, multiposting, sondage de satisfaction candidat.

**Critère de sortie :** le parcours complet existe, du sourcing à l'embauche, avec tests surveillés et signature.

## Phase 5 : Conformité et entreprise (semaines 29 à 36)

- **Semaines 29-30, conformité :**
  - Droit à l'oubli et anonymisation, export des données personnelles, rétention et purge automatique.
  - Registre des consentements, audit des biais de l'IA, journalisation des accès sensibles.
  - Vérification APDP/RGPD avec un juriste avant la mise en production.
- **Semaines 31-33, plateforme :**
  - Multi-organisations avec isolation stricte des données (un test d'intrusion dédié).
  - Rôles personnalisables, SSO SAML/OIDC.
  - API publique documentée (Swagger), clés API, webhooks.
- **Semaine 34, ouverture :**
  - Intégrations Slack/Teams, champs personnalisés, i18n FR/EN, PWA.
- **Semaines 35-36, durcissement :**
  - Tests E2E Playwright sur tous les parcours, test de charge, audit OWASP, observabilité complète (Sentry, métriques, alertes), sauvegardes et plan de reprise, page de statut.

**Critère de sortie :** audit de sécurité passé, couverture de tests au seuil fixé, documentation complète, déploiement reproductible.

## Règles tout au long du projet

- **Définition de « terminé » :** une fonctionnalité n'est finie que si elle a des tests, une migration, une doc API, un état de chargement et d'erreur côté interface, une entrée d'audit et une vérification de permissions.
- **Feature flags** pour les modules à risque (proctoring, IA) afin de livrer sans exposer.
- **Une démo à la fin de chaque phase**, sur un environnement de staging avec des données réelles anonymisées.
- **Dette zéro nouvelle :** aucun fichier vide, aucun mock, aucun `TODO` en `console.log` ne rentre dans `develop`.

## Risques à surveiller

1. **La phase 4 est la plus risquée** : le proctoring touche à des données biométriques et à la vie privée. Prévois du temps juridique, pas seulement technique.
2. **Le multi-tenant est difficile à ajouter tard** : si tu vises le SaaS, ajoute la colonne `organization_id` dès la phase 2 plutôt qu'en phase 5.
3. **Les coûts récurrents** (LLM, SMS, visio, stockage) doivent être chiffrés avant la phase 3.

Je peux transformer ce plan en backlog détaillé (Markdown ou Excel, avec une ligne par tâche, effort et dépendances), ou commencer dès maintenant par la semaine 1 de la phase 1 sur le code.