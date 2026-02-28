---
stepsCompleted:
  - step-e-01-discovery
  - step-e-02-review
  - step-e-03-edit
inputDocuments:
  - '{output_folder}/planning-artifacts/product-brief-prefilled-privatecloud.md'
workflowType: 'prd'
status: 'draft-editing'
classification:
  domain: general
  projectType: infrastructure
  complexity: medium
lastEdited: '2026-02-27'
editHistory:
  - date: '2026-02-27'
    changes: 'Post-validation rewrite: added User Journeys, rewrote FRs/NFRs to BMAD standards, removed architecture section, added metrics'
---

# Product Requirements Document - PrivateCloud

**Author:** ypenfornis
**Date:** 2026-02-27

## 1. Résumé exécutif
PrivateCloud est une plateforme de cloud privé communautaire auto-hébergée sur 3 sites physiques pour 6 utilisateurs. Souveraineté totale des données, sécurité prioritaire (MFA obligatoire, isolation stricte des accès), résilience face aux incidents majeurs (ransomware, compromission de compte, perte d'un site complet). Au-delà du stockage et du partage, la plateforme offre une gestion photo avec reconnaissance faciale locale et une cartographie auto-hébergée pour l'exploration de médias géolocalisés.

## 2. Problème à résoudre
Les services cloud publics imposent des compromis sur la souveraineté, la confidentialité et la maîtrise opérationnelle. Une solution équivalente en usage quotidien (sync, partage, accès multi-device) est nécessaire sans dépendance de stockage tiers, avec un niveau de sécurité et de résilience mesurable et vérifiable.

## 3. Objectifs produit
- Offrir un cloud privé utilisable au quotidien par 6 utilisateurs.
- Garantir l’isolation des données privées par utilisateur par défaut.
- Permettre des partages explicites, révocables et auditables.
- Assurer la continuité de service malgré la perte d’un site.
- Éviter la perte de données critiques via sauvegardes immuables et tests de restauration.
- Atteindre un coût total inférieur à une offre cloud commerciale équivalente à horizon 24 mois.- Proposer une gestion intelligente des photos et souvenirs (organisation, recherche faciale, cartographie) sans recours à un service cloud tiers.
- Permettre la récupération de versions antérieures des fichiers pour protéger contre les modifications ou suppressions accidentelles.
## 4. Hors périmètre (MVP)
- Marketplace d’applications tierces complexe.
- Collaboration temps réel avancée type suite bureautique complète.
- Fédération multi-organisations externes.

## 5. Utilisateurs et rôles

> **Comptage utilisateurs :** Les 6 utilisateurs finaux sont la base d'adoption mesurée par les KPIs (§11). Les administrateurs (1-2) et hôtes non techniques (1-2) sont des rôles supplémentaires, potentiellement cumulés avec un compte utilisateur final. Le nombre total de comptes plateforme est donc 6 à 10.

### Utilisateurs finaux (6 personnes — famille/amis)
- **Besoins :** stocker, synchroniser et partager des fichiers, photos et médias depuis tout appareil (web, desktop, mobile).
- **Motivations :** remplacer Google Drive/Photos/iCloud par une solution souveraine sans perte de confort.
- **Contraintes :** tolérance limitée à la complexité technique ; acceptent le MFA mais attendent une expérience fluide.

### Administrateurs techniques (1-2 personnes — sites experts)
- **Besoins :** superviser l'état de l'infrastructure, déployer les mises à jour, répondre aux incidents, gérer les sauvegardes et les restaurations.
- **Motivations :** assurer la fiabilité et la sécurité de la plateforme pour tous les utilisateurs.
- **Contraintes :** intervention souvent à distance ; doivent pouvoir agir depuis n'importe quel site connecté.
- **Note :** Un admin possède également un compte utilisateur final ; ses privilèges admin sont un rôle supplémentaire sur le même compte.

### Hôtes non techniques (1-2 personnes — sites non experts)
- **Besoins :** vérifier l'état de base du matériel sur leur site, effectuer un redémarrage physique si demandé par un admin.
- **Motivations :** contribuer au bon fonctionnement sans avoir besoin de compétences techniques.
- **Contraintes :** interface et procédures ultra-simplifiées obligatoires ; ne doivent jamais être exposés à la complexité système.
- **Note :** Un hôte peut également être un utilisateur final ; son rôle hôte est un rôle supplémentaire donnant accès à l'interface simplifiée de son site.

## 6. User Journeys

### UJ-1 : Synchronisation quotidienne multi-device (Utilisateur final)
**Contexte :** L'utilisateur travaille sur un document depuis son ordinateur portable, puis souhaite y accéder depuis son téléphone en déplacement.
**Flux :**
1. L'utilisateur enregistre un fichier dans son dossier synchronisé sur desktop.
2. Le client de synchronisation upload le fichier vers la plateforme (< 30s pour un fichier < 10 Mo en conditions normales).
4. L'utilisateur ouvre l'application mobile — sur un device de confiance enregistré (F1.4), la session est encore active et aucune ré-authentification n'est nécessaire.
5. Le fichier apparaît dans son espace, consultable et éditable.
**Critères de succès :** Fichier disponible sur le second device en < 2 minutes après enregistrement. Aucune perte de données ni conflit non signalé. Sur device de confiance, aucune ré-authentification requise pour cet accès courant.

### UJ-2 : Partage de fichiers/dossiers (Utilisateur final)
**Contexte :** Un utilisateur veut partager un dossier de photos de vacances avec 2 autres utilisateurs de la plateforme.
**Flux :**
1. L'utilisateur navigue vers le dossier dans l'interface web ou mobile.
2. Il sélectionne "Partager", choisit les destinataires, définit les droits (lecture seule ou lecture/écriture).
3. Les destinataires reçoivent une notification et voient le dossier dans leur espace "Partagés avec moi".
4. L'utilisateur peut révoquer l'accès à tout moment ; la révocation prend effet en < 30 secondes.
**Critères de succès :** Partage effectif en < 3 clics. Révocation immédiate. Action journalisée avec horodatage, acteur et cible.

### UJ-3 : Réponse à incident — compromission de compte (Administrateur technique)
**Contexte :** L'admin reçoit une alerte de connexion suspecte sur un compte utilisateur (géolocalisation anormale, tentatives multiples).
**Flux :**
1. L'admin consulte le tableau de bord d'alertes et identifie le compte concerné.
2. Il déclenche le confinement : révocation de toutes les sessions/tokens du compte (< 60s).
3. Le device/site suspect est mis en quarantaine.
4. Les écritures sensibles sont gelées ; les autres comptes conservent un accès en lecture.
5. Après investigation, l'admin décide : rotation des secrets, restauration depuis snapshot immuable si nécessaire.
6. Réouverture graduelle des services pour le compte rétabli.
**Critères de succès :** Confinement initial en < 60s (manuel en Phase 1, automatisé à partir de Phase 2). Zéro perte de données des comptes sains. Audit trail complet de chaque action.

### UJ-4 : Maintenance distante et supervision (Administrateur technique)
**Contexte :** L'admin vérifie l'état de santé de l'infrastructure depuis un site distant, puis applique une mise à jour de sécurité.
**Flux :**
1. L'admin se connecte au tableau de bord de supervision (MFA obligatoire).
2. Il visualise l'état de chaque nœud et service (CPU, RAM, stockage, santé des services) avec rafraîchissement < 1 minute.
3. Il identifie un correctif de sécurité à appliquer.
4. Il lance la mise à jour sur les nœuds concernés depuis l'interface distante.
5. Il vérifie le retour à la normale post-mise à jour.
**Critères de succès :** Visibilité complète sur tous les nœuds depuis n'importe quel site. Mise à jour applicable sans accès physique. Rollback disponible en cas d'échec.

### UJ-5 : Troubleshooting basique (Hôte non technique)
**Contexte :** L'hôte d'un site reçoit un message de l'admin lui demandant de vérifier l'état du matériel et potentiellement de redémarrer un équipement.
**Flux :**
1. L'hôte accède à une interface simplifiée dédiée (max 3 boutons/indicateurs).
2. Il voit un indicateur visuel clair : vert (OK), orange (attention), rouge (problème).
3. Si rouge : il suit une procédure affichée à l'écran (ex: "Appuyez sur le bouton de redémarrage et attendez 5 minutes").
4. Il confirme l'action effectuée via l'interface ; l'admin reçoit la notification dans le tableau de bord.
**Canal de communication :** L'admin envoie la demande d'intervention via la plateforme (notification in-app sur l'interface hôte). En cas d'urgence ou si l'hôte n'a pas vu la notification, un SMS de secours est envoyé.
**Critères de succès :** Aucune connaissance technique requise. Procédure complétée en < 5 minutes. Zéro risque de perte de données par action de l'hôte. Demande d'intervention traçable (horodatage, émetteur, action demandée, confirmation).

### UJ-6 : Initialisation de la reconnaissance faciale sur photos existantes (Utilisateur final)
**Contexte :** Un utilisateur ayant déjà uploadé plusieurs milliers de photos souhaite activer la reconnaissance faciale pour organiser sa bibliothèque par personnes.
**Flux :**
1. L'utilisateur accède aux paramètres de sa bibliothèque photo.
2. Il active l'option "Reconnaissance faciale" et lance l'analyse sur ses photos existantes.
3. Le système affiche une estimation du temps de traitement (ex: "~3h pour 5 000 photos") et lance l'analyse en arrière-plan.
4. L'utilisateur peut continuer à utiliser la plateforme normalement pendant le traitement.
5. Progressivement, des groupes de visages apparaissent dans l'interface photo.
6. L'utilisateur peut nommer les personnes reconnues et corriger les erreurs de regroupement.
**Critères de succès :** Analyse lancée en < 3 clics. Traitement en arrière-plan sans dégradation perceptible des autres services. Précision de regroupement >= 90% sur les visages identifiables. Aucune donnée faciale transmise à un service tiers.

### UJ-7 : Exploration cartographique des médias géolocalisés (Utilisateur final)
**Contexte :** Un utilisateur souhaite retrouver des photos de vacances en explorant une carte interactive plutôt qu'en cherchant par date ou album.
**Flux :**
1. L'utilisateur ouvre la section "Carte" depuis le menu principal de l'interface web ou mobile.
2. Une carte interactive s'affiche avec des marqueurs regroupés (clusters) aux emplacements où des médias géolocalisés existent.
3. L'utilisateur zoome sur une zone d'intérêt ; les clusters se désagrègent en marqueurs individuels.
4. Il clique sur un marqueur pour afficher un aperçu du média (photo/vidéo) avec ses métadonnées (date, lieu).
5. Il peut naviguer entre les médias proches via des flèches ou un carrousel.
6. Il peut ouvrir le média en plein écran ou l'ajouter à un album depuis la vue carte.
**Critères de succès :** Carte navigable chargée en < 5 secondes. Navigation carte → aperçu média en 1 clic. Affichage du média en < 3 secondes. Tous les médias géolocalisés de l'utilisateur sont représentés sur la carte.

### UJ-8 : Récupérer une version antérieure d'un fichier (Utilisateur final)
**Contexte :** Un utilisateur constate qu'un fichier a été modifié ou écrasé par erreur et souhaite revenir à une version précédente.
**Flux :**
1. L'utilisateur ouvre le fichier concerné dans l'interface web ou desktop et accède à l'option "Historique des versions".
2. La liste des versions disponibles s'affiche (date, taille, auteur de la modification).
3. L'utilisateur prévisualise une version antérieure pour vérifier son contenu.
4. Il sélectionne "Restaurer cette version" ; la version choisie remplace le fichier courant (la version actuelle est conservée dans l'historique).
**Critères de succès :** Restauration en ≤ 3 clics (cf. F3.2). Historique accessible depuis l'interface web et desktop. Au moins 10 versions ou 30 jours d'historique conservés.

## 7. Contraintes et hypothèses
### Contraintes
- 3 sites avec connectivité fibre domestique.
- Connectivité inter-sites : tunnel chiffré permanent entre les 3 sites via les connexions fibre domestiques. Bande passante utile inter-sites estimée ≥ 50 Mbps en upload. Latence inter-sites < 50 ms en conditions normales.
- Matériel faible bruit (≤ 35 dB à 1m), faible consommation (TDP ≤ 65W par nœud, budget énergétique ≤ 50€/mois/site), évolutif (ajout de disques/RAM sans remplacement du châssis).
- MFA systématique accepté.
- Priorité d'arbitrage: sécurité > disponibilité > confort. Le seuil de confort minimum acceptable est défini par F1.4 (politique de sessions par device) : un utilisateur quotidien ne doit pas se ré-authentifier plus d'une fois par semaine sur son device de confiance.
- Maintenance à distance obligatoire (pas d'accès physique systématique aux 3 sites).

### Hypothèses
- Au moins un site expert disponible pour opérations avancées.
- Les utilisateurs acceptent la friction sécurité (MFA au login initial, step-up MFA pour opérations sensibles, révocation possible) dans le cadre de la politique de sessions différenciées (F1.4).
- Les trois sites restent connectés Internet de manière stable la majorité du temps.

## 8. Exigences fonctionnelles

### F1. Gestion des comptes et accès [MVP — Phase 1]

> **Priorisation intra-Phase 1 :** Les FRs marqués ★ sont "MVP Day 1" (obligatoires pour le premier déploiement). Les autres FRs de Phase 1 sont "Phase 1 complete" (livrables dans les 3 mois mais pas nécessairement au lancement).

- **F1.1 ★ :** Les utilisateurs peuvent s'authentifier via un service d'identité centralisé supportant le SSO entre tous les services de la plateforme.
  - *Critère :* Authentification unique donnant accès à tous les services sans reconnexion pendant la durée de la session.
- **F1.2 ★ :** Les utilisateurs doivent s'authentifier avec un second facteur (MFA) pour toute connexion initiale (login). Le renouvellement automatique de session sur un device de confiance (F1.4) ne requiert pas de MFA, sauf pour les opérations sensibles (step-up MFA).
  - *Critère :* 100% des comptes actifs ont le MFA activé ; login initial sans MFA impossible. Renouvellement de session via refresh token sans MFA sur device de confiance enregistré.
- **F1.3 :** Les administrateurs peuvent gérer 4 rôles distincts (utilisateur, admin plateforme, opérateur incident, hôte non technique) avec des permissions séparées.
  - *Critère :* Un utilisateur standard ne peut accéder à aucune fonction d'administration ; un opérateur incident peut confiner sans accéder aux données utilisateur ; un hôte non technique ne peut accéder qu'à l'interface simplifiée de son site (F6.3) et aux notifications d'intervention (F6.4).
- **F1.4 ★ :** La plateforme applique des politiques de session différenciées selon le type de device et le niveau de confiance.
  - *Device de confiance enregistré* (mobile/desktop personnel avec biométrie ou verrouillage) : session longue (7 jours), renouvelée automatiquement si activité dans les dernières 48h. Ré-authentification MFA complète uniquement à l'expiration ou après 30 jours sans activité.
  - *Navigateur web connu* (cookie de confiance présent) : session de 72h, renouvelée si activité dans les dernières 24h.
  - *Device/navigateur inconnu* : session de 8h, MFA obligatoire à chaque nouvelle session.
  - *Step-up MFA :* Indépendamment de la session, un MFA supplémentaire est requis pour les opérations sensibles (modification de rôles, break glass, révocation de sessions, modification de partages).
  - *Critère :* Un utilisateur quotidien sur son device de confiance personnel ne doit pas se ré-authentifier plus d'une fois par semaine en usage normal. Nombre d'enregistrements de devices de confiance limité à 5 par utilisateur.

### F2. Espaces privés et partage [MVP — Phase 1]
- **F2.1 ★ :** Chaque utilisateur dispose d'un espace privé inaccessible aux autres utilisateurs par défaut, y compris les administrateurs en fonctionnement normal.
  - *Critère :* Aucun utilisateur (ni admin) ne peut lister ou lire les fichiers d'un autre utilisateur sans partage explicite.
  - *Modèle de confiance admin :* Les administrateurs peuvent effectuer des opérations de backup/restauration sur les données utilisateur via des processus automatisés (pas d'accès en lecture directe aux contenus). Toute opération admin sur un espace utilisateur est journalisée et auditable. L'accès admin en lecture directe aux contenus nécessite un mécanisme de "break glass" journalisé et réversible.
- **F2.2 ★ :** Les utilisateurs peuvent partager des fichiers ou dossiers avec d'autres utilisateurs en définissant les droits (lecture, lecture/écriture) et en révoquant l'accès à tout moment.
  - *Critère :* Partage effectif en ≤ 3 clics. Révocation effective en < 30 secondes. Droits granulaires par destinataire.
- **F2.3 :** Toutes les actions de partage et d'accès sont journalisées avec horodatage, acteur, cible et type d'action, consultables pendant 12 mois minimum.
  - *Critère :* Journal requêtable par admin ; chaque entrée contient timestamp, user_id, action, target_resource.
- **F2.4 :** Toutes les actions sensibles (connexions, échecs d'authentification, modifications de rôles, opérations admin sur des espaces utilisateur, accès "break glass", révocations de session) sont journalisées avec horodatage, acteur, cible et type d'action, consultables pendant 12 mois minimum.
  - *Critère :* Journal distinct ou complémentaire au journal de partage (F2.3). Chaque entrée contient timestamp, user_id, action, target_resource, source_ip. Alertes automatiques sur les événements "break glass" et les échecs d'authentification répétés.

### F3. Stockage et synchronisation [MVP — Phase 1]
- **F3.1 ★ :** Les utilisateurs peuvent synchroniser des fichiers depuis les clients web, desktop (macOS) et mobile (iOS). Les clients desktop Windows/Linux et mobile Android sont livrés en Phase 1 complete.
  - *Critère (sync locale, même site) :* Fichier disponible sur un second device connecté au même site en < 30 secondes après enregistrement (fichier < 10 Mo).
  - *Critère (réplication inter-sites) :* Fichier répliqué et disponible sur un device connecté à un autre site en < 2 minutes après enregistrement (fichier < 10 Mo, bande passante inter-sites ≥ 50 Mbps per §7).
  - *MVP Day 1 clients :* web + macOS desktop + iOS. *Phase 1 complete :* + Windows, Linux, Android.
- **F3.2 :** Les utilisateurs peuvent accéder aux versions précédentes d'un fichier modifié, avec conservation d'au moins 10 versions ou 30 jours (selon ce qui est atteint en premier).
  - *Critère :* Restauration d'une version antérieure en ≤ 3 clics. Versions accessibles depuis l'interface web et desktop.
- **F3.3 ★ :** La plateforme offre une capacité de stockage utile initiale de 12 To minimum (2 To par utilisateur).
  - *Critère :* 12 To utilisables après réplication et overhead système.

### F4. Photos et métadonnées [Phase 3]
- **F4.1 :** Les utilisateurs peuvent parcourir leur bibliothèque photo avec organisation automatique par date, lieu et métadonnées EXIF.
  - *Critère :* Photos classées par date et localisation dans l'interface ; temps de chargement d'une galerie de 100 photos < 5 secondes.
- **F4.2 :** Les utilisateurs peuvent rechercher leurs photos par visages reconnus, avec analyse entièrement locale (aucune donnée faciale transmise à un service externe).
  - *Critère :* Précision de regroupement des visages >= 90% sur les photos avec visages identifiables.
  - *Dataset de référence pour validation :* Jeu de test de ≥ 500 photos contenant ≥ 20 visages distincts, incluant des conditions variées (éclairage, angle, résolution). Baseline établie lors du déploiement Phase 3 et re-mesurée trimestriellement.
  - Analyse possible sur photos existantes en arrière-plan sans dégradation perceptible (< 10% d'impact CPU sur les services concurrents pendant l'analyse).
- **F4.3 :** Les utilisateurs peuvent créer, nommer et parcourir des albums, et corriger les regroupements de visages proposés par le système.
  - *Critère :* Création d'album en ≤ 3 clics. Correction de regroupement facial en ≤ 2 clics par photo.

### F5. Cartographie [Phase 3]
- **F5.1 :** Les utilisateurs peuvent visualiser une carte interactive auto-hébergée affichant leurs médias géolocalisés.
  - *Critère :* Carte navigable (zoom, déplacement) avec marqueurs cliquables vers les médias. Temps de chargement initial < 5 secondes.
- **F5.2 :** Les utilisateurs peuvent cliquer sur un marqueur de la carte pour afficher le média (photo/vidéo) associé à cette localisation.
  - *Critère :* Navigation carte → média en 1 clic. Affichage du média en < 3 secondes.

### F6. Exploitation distante [Phase 1-2]
- **F6.1a ★ [Phase 1] :** Les administrateurs peuvent superviser l'état de santé de base de tous les nœuds depuis n'importe quel site (CPU, RAM, stockage, état up/down des services).
  - *Critère :* Dashboard accessible depuis tout site, affichant l'état de chaque nœud avec rafraîchissement < 5 minutes.
- **F6.1b [Phase 2] :** Les administrateurs disposent d'une supervision complète avec seuils d'alerte configurables, historiques de métriques, et notifications proactives.
  - *Critère :* Rafraîchissement < 1 minute. Alertes envoyées dans les 2 minutes suivant le dépassement d'un seuil configurable. Historique des métriques consultable sur 30 jours minimum.
- **F6.2 :** Les administrateurs peuvent effectuer des opérations de maintenance à distance (redémarrage de services, application de mises à jour, récupération de logs, diagnostics) depuis n'importe quel site connecté.
  - *Critère :* Opérations exécutables sans accès physique au site cible. Rollback disponible en cas d'échec de mise à jour.
- **F6.3 :** Les hôtes non techniques disposent d'une interface simplifiée (≤ 3 indicateurs/boutons) pour vérifier l'état du matériel sur leur site et effectuer un redémarrage guidé.
  - *Critère :* Procédure complétée en < 5 minutes. Aucune connaissance technique requise. Zéro risque de perte de données par action de l'hôte.
- **F6.4 :** Les administrateurs peuvent envoyer une demande d'intervention traçable aux hôtes non techniques via la plateforme (notification in-app + SMS de secours).
  - *Critère :* Demande reçue par l'hôte en < 2 minutes. Chaque demande journalisée avec horodatage, émetteur, action demandée, et statut de confirmation. L'hôte peut confirmer ou signaler un problème depuis son interface.

## 9. Non-Functional Requirements

### N1. Security
- Role-based access control (RBAC) with least-privilege principle for all user and admin roles.
- Session/token revocation effective within < 5 seconds of triggering event. This single revocation mechanism applies to all contexts: user session revocation, admin break glass revocation (F2.1), incident quarantine (§10-2/3). The trigger differs but the technical execution and SLA are identical.
- Timestamped audit trail of all sensitive actions, retained for ≥ 12 months.
- Encryption in transit and at rest for all user data.
  - *Measurement:* RBAC misconfiguration rate = 0 in quarterly audit. Revocation latency measured per event across all trigger types. Audit log completeness verified monthly.

### N2. Resilience
- RPO ≤ 1 hour and RTO ≤ 4 hours for critical data (files, authentication state).
- Tolerance to the complete loss of any single site without data loss.
- Off-site immutable backup restoration success rate ≥ 95% on monthly DR tests.
  - *Measurement:* DR test reports with RPO/RTO achieved vs. target. Restoration success rate tracked per test.
  - *Data classification:*
    - **Critical data:** user files, photos/videos, authentication state (accounts, MFA config, sessions), sharing permissions, audit logs. RPO ≤ 1h / RTO ≤ 4h.
    - **Important data:** application configuration, user preferences, album/tag metadata, facial recognition models. RPO ≤ 4h / RTO ≤ 8h.
    - **Rebuildable data:** search indexes, thumbnail caches, map tile caches, temporary sync state. No backup required — rebuilt on recovery.

### N3. Continuity
- Initial incident confinement within < 60 seconds. Phase 1: manual confinement by admin (target < 60s from alert to action). Phase 2+: automated confinement triggers on strong compromise signals.
- During a confined incident affecting a subset of accounts, unaffected accounts retain read access with ≥ 95% availability and page-load latency < 5 seconds. Write operations may be queued with an accepted delay ≤ 15 minutes.
  - *Measurement:* Confinement latency measured per incident drill. Read-availability and latency for healthy accounts measured during each simulated incident (target: ≥ 95% reads served within SLA). Write-queue drain time logged per drill.

### N4. Operability
- 100% of deployments and updates reproducible from versioned configuration.
- All production alerts actionable: each alert links to a documented runbook entry.
  - *Measurement:* Deployment reproducibility verified per release. Alert-to-runbook coverage = 100%. Mean-time-to-acknowledge tracked.

### N5. Performance
- Web interface page load < 3 seconds on standard connection (10 Mbps+).
- File sync initiation < 30 seconds after change detection. Applies to MVP Day 1 clients (web, macOS desktop, iOS) from launch; extends to all supported clients (Windows, Linux, Android) from Phase 1 complete.
  - *Measurement:* Synthetic monitoring on key pages. Sync latency sampled weekly across active client types per phase.

### N6. Scalability
- Architecture supports growth from 6 to 12 users and from 12 To to 24 To of usable storage without full infrastructure refactoring.
- Addition of a new storage node operational within 1 business day.
- Addition of a new user account (with full sync, MFA, and quota) operational within 1 hour.
- Platform performance targets (N5) remain met at 2× current user and storage load.
- Note: Growth to 12 users targets the existing 3-site topology. Addition of a 4th site is out of scope for N6 and should be addressed as an open question (§14).
  - *Measurement:* Documented capacity growth procedure. Node-addition time tracked per event. User-addition time tracked. Load tests at 2× baseline run quarterly.

## 10. Exigences de sécurité incident (niveau A)
1. Kill-switch automatique sur signaux forts de compromission. [Phase 2 — automation ; Phase 1 = procédure manuelle admin]
2. Révocation immédiate sessions/tokens du compte suspect. [Phase 1 ★]
3. Quarantaine du device/site compromis. [Phase 1 ★]
4. Gel des écritures sensibles pendant confinement. [Phase 2]
5. Rotation forcée des secrets/tokens après compromission confirmée. [Phase 1]
6. Reprise uniquement depuis snapshots immuables validés. [Phase 1 ★]
7. Réouverture graduelle des services. [Phase 2]
8. Exercice mensuel de crise [Phase 2+] avec rotation des scénarios.
   - *Scénarios en rotation :* (a) site perdu + compte compromis, (b) perte de 2 nœuds de stockage simultanés, (c) restauration complète d'un site depuis zéro, (d) compromission admin (escalade de privilèges). Chaque scénario exécuté au moins 1×/trimestre.
   - *Types de restauration testés :* restauration partielle (un compte, un service) ET restauration complète (site entier) doivent être couvertes alternativement.
   - *Critères pass/fail de l'exercice :* PASS si confinement initial < 60s ET RPO/RTO respectés par classe de données (N2) ET 0 perte de données sur comptes sains ET audit trail complet de chaque action. FAIL si l'un de ces critères n'est pas atteint. Résultat documenté dans le rapport DR mensuel.

## 11. KPIs et critères d’acceptation
### KPIs souveraineté
- 100% des données utilisateur stockées exclusivement sur l'infrastructure auto-hébergée (0 dépendance stockage tiers).
- 0 donnée faciale ou métadonnée personnelle transmise à un service externe.

### KPIs sécurité/résilience
- 0 perte de données critiques lors des tests de restauration.
- 100% des comptes avec MFA actif.
- Taux de réussite des tests de restauration mensuels >= 95%.
- Temps de confinement initial incident <= 60 secondes (automations de base).

### KPIs produit
- Adoption active: 6/6 utilisateurs finaux actifs mensuels (voir définition §5 — hors rôles admin/hôte).
- Adoption qualitative: taux d'abandon au stade MFA/authentification < 5% des tentatives de connexion (mesuré par ratio sessions initiées vs. sessions abouties). Enquête de satisfaction trimestrielle (score cible ≥ 4/5 sur la facilité d'accès).
- Réussite sync multi-device: >= 99% des opérations standards.
- Disponibilité mesurée hors incidents majeurs: >= 99% (mesurée par uptime monitoring sur les endpoints principaux).

### KPI économique
- TCO cumulé 24 mois inférieur à l'alternative cloud commerciale équivalente (baseline : coût cumulé de Google Workspace Business + Google One 2 To x 6 utilisateurs).

## 12. Plan de livraison (phases)
### Phase 1 (0-3 mois) — MVP sécurisé
- Authentification centralisée + MFA
- Stockage distribué de base
- Cloud fichiers + partage contrôlé
- Sauvegardes immuables minimales

### Phase 2 (3-9 mois) — Durcissement
- Supervision complète et alerting
- Automations incident/reprise
- Tests DR mensuels industrialisés

### Phase 3 (9-18 mois) — Fonctionnel avancé
- Reconnaissance faciale locale stabilisée
- Cartographie auto-hébergée intégrée
- Optimisations UX/performance

### Phase 4 (18-24 mois) — Optimisation TCO
- Ajustements infra et politiques de données
- Gouvernance opérationnelle durable
- Revue comparative coûts vs cloud commercial

## 13. Risques majeurs et mitigations

### Risques prioritaires (alignés Brief §10)

| # | Scénario (Brief §10) | Risque PRD | Mitigation | Couverture PRD |
|---|---|---|---|---|
| R1 | Ransomware / exfiltration via compte compromis | Chiffrement ou exfiltration de données après compromission d'un compte utilisateur | Confinement < 60s (N3), sauvegardes immuables hors-site (N2), révocation session < 5s (N1), audit break glass (F2.4) | N1, N2, N3, F2.1, F2.4, §10 |
| R2 | Incendie d'un ou plusieurs sites | Perte physique complète d'un site (matériel + données locales) | Réplication multi-site (N2), RPO ≤ 1h / RTO ≤ 4h, aucun single point of failure, DR tests mensuels | N2, §10, F6.1a |
| R3 | Indisponibilité réseau partielle d'un site | Isolation réseau d'un site coupant la réplication et l'accès distant | Service continu pour comptes non affectés (N3 SLA ≥ 95% read), sync rattrapage automatique à la reconnexion, clients offline-capable | N3, N5, F3.1 |
| R4 | Erreur humaine administrateur | Mauvaise manipulation admin (suppression de données, erreur de configuration, révocation accidentelle) | Break glass réversible et journalisé (F2.1), audit systématique (F2.4), config versionnée avec rollback (N4), historique versions fichiers (F3.2) | F2.1, F2.4, N4, F3.2 |

### Risques secondaires
- **R5 — Dérive coûts énergie/matériel** → suivi TCO mensuel + politique de capacité (§7 contrainte ≤ 50€/mois par site).
- **R6 — Dette technique intégration stack** → architecture par domaines, backlog technique explicite (§15 Epic 6), déploiements reproductibles (N4).

## 14. Questions ouvertes
- Paramètres RPO/RTO cibles par classe de données (au-delà des valeurs par défaut fixées en N2).
- Modèle exact de chiffrement de bout en bout par type de contenu.
- Stratégie matérielle cible par site (RAM/CPU/disques) selon charge réelle.
- Politique de conservation et purge long terme des médias.
- Modèle de partage fin : règles d'expiration automatique des partages, audit périodique des accès partagés actifs, quotas de stockage par utilisateur.
- Stratégie de montée en charge au-delà de 12 utilisateurs (au-delà du seuil N6) : fédération, multi-instance, ou scaling horizontal ?
- Portée du chiffrement au repos : chiffrement disque complet, par fichier, ou par utilisateur (enveloppe de clé) ? Impact sur les performances de recherche et d'indexation.
- Budget compute Phase 3 : la reconnaissance faciale (F4.2) et la génération de tuiles cartographiques (F5) nécessitent-elles un profil matériel différent (GPU, RAM supplémentaire) par rapport aux contraintes §7 ? Si oui, sur quels sites ?

## 15. Backlog initial (epics)
- Epic 1: Fondation IAM et sécurité d’accès.
- Epic 2: Stockage distribué et protection des données.
- Epic 3: Expérience cloud utilisateur (sync, partage, clients).
- Epic 4: Résilience, observabilité et gestion incident.
- Epic 5: Fonctions photos (facial local) et cartographie.
- Epic 6: Industrialisation, gouvernance et optimisation des coûts.
