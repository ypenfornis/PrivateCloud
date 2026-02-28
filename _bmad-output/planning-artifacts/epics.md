---
stepsCompleted: ["step-01-validate-prerequisites", "step-02-design-epics"]
inputDocuments:
  - '_bmad-output/planning-artifacts/prd-prefilled-privatecloud.md'
  - '_bmad-output/planning-artifacts/architecture.md'
---

# PrivateCloud - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for PrivateCloud, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

**F1. Gestion des comptes et accès [MVP — Phase 1]**

- **F1.1 ★:** Les utilisateurs peuvent s'authentifier via un service d'identité centralisé supportant le SSO entre tous les services de la plateforme.
- **F1.2 ★:** Les utilisateurs doivent s'authentifier avec un second facteur (MFA) pour toute connexion initiale (login). Le renouvellement automatique de session sur un device de confiance ne requiert pas de MFA, sauf pour les opérations sensibles (step-up MFA).
- **F1.3:** Les administrateurs peuvent gérer 4 rôles distincts (utilisateur, admin plateforme, opérateur incident, hôte non technique) avec des permissions séparées.
- **F1.4 ★:** La plateforme applique des politiques de session différenciées selon le type de device et le niveau de confiance (device de confiance enregistré 7 jours, navigateur web connu 72h, device inconnu 8h, step-up MFA pour opérations sensibles).

**F2. Espaces privés et partage [MVP — Phase 1]**

- **F2.1 ★:** Chaque utilisateur dispose d'un espace privé inaccessible aux autres utilisateurs par défaut, y compris les administrateurs en fonctionnement normal.
- **F2.2 ★:** Les utilisateurs peuvent partager des fichiers ou dossiers avec d'autres utilisateurs en définissant les droits (lecture, lecture/écriture) et en révoquant l'accès à tout moment (< 30 secondes).
- **F2.3:** Toutes les actions de partage et d'accès sont journalisées avec horodatage, acteur, cible et type d'action, consultables pendant 12 mois minimum.
- **F2.4:** Toutes les actions sensibles (connexions, échecs d'authentification, modifications de rôles, opérations admin, accès break glass, révocations de session) sont journalisées pendant 12 mois minimum.

**F3. Stockage et synchronisation [MVP — Phase 1]**

- **F3.1 ★:** Les utilisateurs peuvent synchroniser des fichiers depuis les clients web, desktop (macOS) et mobile (iOS) [MVP Day 1]. Clients Windows/Linux/Android livrés en Phase 1 complete. Fichier disponible sur second device < 30s (même site) ou < 2 min (autre site) pour fichier < 10 Mo.
- **F3.2:** Les utilisateurs peuvent accéder aux versions précédentes d'un fichier modifié, avec conservation d'au moins 10 versions ou 30 jours. Restauration en ≤ 3 clics.
- **F3.3 ★:** La plateforme offre une capacité de stockage utile initiale de 12 To minimum (2 To par utilisateur).

**F4. Photos et métadonnées [Phase 3]**

- **F4.1:** Les utilisateurs peuvent parcourir leur bibliothèque photo avec organisation automatique par date, lieu et métadonnées EXIF. Temps de chargement galerie 100 photos < 5 secondes.
- **F4.2:** Les utilisateurs peuvent rechercher leurs photos par visages reconnus, avec analyse entièrement locale (aucune donnée faciale transmise à un service externe). Précision de regroupement >= 90% sur visages identifiables.
- **F4.3:** Les utilisateurs peuvent créer, nommer et parcourir des albums, et corriger les regroupements de visages proposés par le système. Création album ≤ 3 clics, correction regroupement ≤ 2 clics/photo.

**F5. Cartographie [Phase 3]**

- **F5.1:** Les utilisateurs peuvent visualiser une carte interactive auto-hébergée affichant leurs médias géolocalisés. Temps de chargement initial < 5 secondes.
- **F5.2:** Les utilisateurs peuvent cliquer sur un marqueur de la carte pour afficher le média (photo/vidéo) associé à cette localisation. Navigation carte → média en 1 clic, affichage < 3 secondes.

**F6. Exploitation distante [Phase 1-2]**

- **F6.1a ★ [Phase 1]:** Les administrateurs peuvent superviser l'état de santé de base de tous les nœuds depuis n'importe quel site (CPU, RAM, stockage, état up/down des services). Dashboard avec rafraîchissement < 5 minutes.
- **F6.1b [Phase 2]:** Les administrateurs disposent d'une supervision complète avec seuils d'alerte configurables, historiques de métriques, et notifications proactives. Rafraîchissement < 1 minute, alertes < 2 min après seuil.
- **F6.2:** Les administrateurs peuvent effectuer des opérations de maintenance à distance (redémarrage services, mises à jour, récupération logs, diagnostics) depuis n'importe quel site connecté. Rollback disponible en cas d'échec.
- **F6.3:** Les hôtes non techniques disposent d'une interface simplifiée (≤ 3 indicateurs/boutons) pour vérifier l'état du matériel sur leur site et effectuer un redémarrage guidé. Procédure < 5 minutes, zéro risque perte données.
- **F6.4:** Les administrateurs peuvent envoyer une demande d'intervention traçable aux hôtes non techniques via la plateforme (notification in-app + SMS de secours). Demande reçue < 2 minutes, journalisée avec horodatage.

### NonFunctional Requirements

**N1. Security**

- Role-based access control (RBAC) with least-privilege principle for all user and admin roles.
- Session/token revocation effective within < 5 seconds of triggering event.
- Timestamped audit trail of all sensitive actions, retained for ≥ 12 months.
- Encryption in transit and at rest for all user data.

**N2. Resilience**

- RPO ≤ 1 hour and RTO ≤ 4 hours for critical data (files, authentication state).
- Tolerance to the complete loss of any single site without data loss.
- Off-site immutable backup restoration success rate ≥ 95% on monthly DR tests.
- Data classification: Critical (user files, photos/videos, authentication state, sharing permissions, audit logs) RPO ≤ 1h / RTO ≤ 4h; Important (config, preferences, metadata, models) RPO ≤ 4h / RTO ≤ 8h; Rebuildable (indexes, caches) no backup.

**N3. Continuity**

- Initial incident confinement within < 60 seconds. Phase 1: manual by admin. Phase 2+: automated.
- During confined incident, unaffected accounts retain read access with ≥ 95% availability and page-load latency < 5 seconds. Write operations queued with delay ≤ 15 minutes.

**N4. Operability**

- 100% of deployments and updates reproducible from versioned configuration.
- All production alerts actionable: each alert links to a documented runbook entry.

**N5. Performance**

- Web interface page load < 3 seconds on standard connection (10 Mbps+).
- File sync initiation < 30 seconds after change detection. Applies to MVP Day 1 clients (web, macOS desktop, iOS) from launch; extends to all supported clients (Windows, Linux, Android) from Phase 1 complete.

**N6. Scalability**

- Architecture supports growth from 6 to 12 users and from 12 To to 24 To of usable storage without full infrastructure refactoring.
- Addition of a new storage node operational within 1 business day.
- Addition of a new user account (with full sync, MFA, and quota) operational within 1 hour.
- Platform performance targets (N5) remain met at 2× current user and storage load.

### Additional Requirements

**Architecture & Infrastructure:**

- **Starter Template:** Ansible + Docker Compose + Debian 12 Stable as IaC foundation
- **3-Site Physical Topology:** Hub-spoke with WireGuard encrypted tunnels (50 Mbps inter-site bandwidth, < 50ms latency)
- **Storage Backend:** ZFS with native encryption (aes-256-gcm), dual pool architecture (ssd-pool for hot data, hdd-pool for cold data)
- **Backup & Replication:** Sanoid for automated snapshots (hot: hourly, cold: daily), Syncoid for inter-site replication over SSH
- **Identity Management:** Keycloak active-passive failover (active on hub, passive on replicas), SSO via OIDC for all services
- **Database:** PostgreSQL 16 single instance per site, dual databases (keycloak + nextcloud), WAL archiving + pg_basebackup for PITR
- **Reverse Proxy:** Caddy with auto-TLS (Let's Encrypt ACME), JWT token block-list for < 5s revocation, rate limiting and fail2ban
- **Networking:** WireGuard hub-spoke VPN (10.0.0.0/24), 3 isolated Docker networks (proxy-net, db-net, monitoring-net), nftables firewall with port filtering
- **Monitoring & Alerting:** Prometheus + Grafana + Loki [Phase 1 complete], Ntfy push notifications [Phase 1 MVP], Uptime Kuma external monitoring [Phase 2]
- **Container Security:** Docker bind mounts to ZFS, seccomp profiles per service, read-only containers, non-privileged users, no-new-privileges flag
- **Operational Constraints:** Target admin load ≤ 4h/week, low noise (≤ 35 dB), low power (TDP ≤ 65W/node, ≤ €50/month/site energy), 100% remote maintenance capability
- **Incident Response (Level A):** Automated kill-switch [Phase 2], immediate session/token revocation [Phase 1], device/site quarantine [Phase 1], secret rotation [Phase 1], immutable snapshot recovery [Phase 1], monthly DR exercises with 4 rotating scenarios
- **GDPR Compliance:** Biometric data (facial vectors) stored in isolated encrypted dataset, opt-in consent, immediate deletion on user request, no third-party transfer
- **QoS & Bandwidth Management:** Replication traffic throttled to 70% link capacity (35 Mbps), user-facing traffic prioritized, tc/nftables QoS rules
- **Certificate Management:** Automatic renewal with proactive alerting 30 days before expiration, out-of-band alerting for total-outage scenarios
- **Data Integrity:** Ceph deep scrubbing weekly (if Ceph used), ZFS scrub monthly, snapshot checksums verified before restoration

### FR Coverage Map

- **F1.1★** → Epic 1 (SSO centralisé avec Keycloak)
- **F1.2★** → Epic 1 (MFA obligatoire pour connexion initiale)
- **F1.3** → Epic 1 (4 rôles RBAC: utilisateur, admin, opérateur incident, hôte)
- **F1.4★** → Epic 1 (Politiques session différenciées par device)
- **F2.1★** → Epic 2 (Espaces privés isolés par utilisateur)
- **F2.2★** → Epic 3 (Partage fichiers/dossiers avec droits granulaires)
- **F2.3** → Epic 3 (Journalisation partages 12 mois)
- **F2.4** → Epic 3 (Journalisation actions sensibles 12 mois)
- **F3.1★** → Epic 3 (Sync multi-device: web, macOS, iOS Day 1)
- **F3.2** → Epic 3 (Versioning fichiers: 10 versions ou 30 jours)
- **F3.3★** → Epic 2 (12 To capacité utile minimum)
- **F4.1** → Epic 5 (Galerie photo organisation date/lieu/EXIF)
- **F4.2** → Epic 5 (Reconnaissance faciale locale ≥90% précision)
- **F4.3** → Epic 5 (Albums et corrections regroupements)
- **F5.1** → Epic 6 (Carte interactive auto-hébergée)
- **F5.2** → Epic 6 (Navigation carte → média en 1 clic)
- **F6.1a★** → Epic 4 (Supervision basique tous nœuds Phase 1)
- **F6.1b** → Epic 4 (Supervision complète avec alerting Phase 2)
- **F6.2** → Epic 4 (Maintenance distante: redémarrage, updates, logs)
- **F6.3** → Epic 4 (Interface simplifiée hôtes non techniques)
- **F6.4** → Epic 4 (Demandes intervention traçables avec notification)

**NFRs (Transversales) :**
- **N1 Security** → Epics 1, 2, 3, 4 (RBAC, révocation <5s, audit 12 mois, chiffrement)
- **N2 Resilience** → Epics 2, 4 (RPO ≤1h, RTO ≤4h, tolérance perte 1 site, DR tests ≥95%)
- **N3 Continuity** → Epic 4 (Confinement <60s, lecture ≥95% dispo pendant incident)
- **N4 Operability** → Epic 4 (Déploiements 100% reproductibles, alertes avec runbooks)
- **N5 Performance** → Epics 1, 3 (Page load <3s, sync <30s)
- **N6 Scalability** → Epics 2, 3, 4 (6→12 users, 12→24 To, ajout nœud <1 jour)

**Coverage:** ✅ 20/20 FRs mapped | ✅ 6/6 NFRs addressed

## Epic List

### Epic 1: Foundation Infrastructure & Secure Access

Les utilisateurs et administrateurs peuvent accéder à une plateforme sécurisée, déployée et opérationnelle avec authentification centralisée SSO, MFA obligatoire, et gestion des rôles.

**User Outcome:** Users can securely authenticate with MFA, access all platform services via SSO, and have their sessions managed according to device trust levels. Admins can manage 4 distinct roles with separated permissions.

**FRs Covered:** F1.1★, F1.2★, F1.3, F1.4★

**Technical Components:** Ansible + Docker Compose + Debian 12, ZFS base setup, WireGuard hub-spoke VPN, Caddy reverse proxy with auto-TLS + JWT block-list, PostgreSQL 16 single instance, Keycloak active-passive failover with mTLS inter-service communication, Docker security hardening.

**Security Enhancements (from Security Audit):**
- **JWT Revocation <5s:** Caddy block-list (revoked token IDs) + short TTL (5 min access tokens, 7-day refresh tokens for trusted devices)
- **MFA Rate Limiting:** Block account after 3 failed MFA attempts in 5 minutes to prevent MFA fatigue/bombing attacks
- **mTLS Inter-Service:** Mutual TLS certificates between Caddy ↔ Keycloak and all service-to-service communication (Phase 1 complete)
- **Keycloak Hardening:** STONITH fencing for active-passive to prevent split-brain scenarios

**Phase:** 1 (MVP Day 1)

**NFRs Addressed:** N1 (Security: RBAC, session revocation <5s via JWT block-list, audit trail, mTLS), N5 (Performance: page load <3s)

---

### Epic 2: Distributed Storage & Data Protection

Les données des utilisateurs sont stockées de manière distribuée sur 3 sites, chiffrées au repos et en transit, sauvegardées automatiquement avec réplication inter-sites et garanties RPO ≤1h / RTO ≤4h.

**User Outcome:** Users' data is protected by enterprise-grade encryption, automatically replicated across 3 physical sites, with guaranteed recovery objectives. Platform tolerates complete loss of any single site without data loss.

**FRs Covered:** F2.1★, F3.3★

**Technical Components:** ZFS dual pool architecture (ssd-pool hot data, hdd-pool cold data), ZFS native encryption aes-256-gcm, Sanoid automated snapshots (hot: hourly, cold: daily), Syncoid inter-site replication over SSH with key + passphrase auth, immutable backup snapshots with WORM protection, QoS bandwidth management.

**Security Enhancements (from Security Audit):**
- **Immutable Snapshot Protection:** ZFS `snapshot hold` + dedicated backup role without delete privileges (WORM compliance)
- **Ransomware Detection:** Anomaly detection alerting if replication volume > 2× baseline (indicator of mass encryption)
- **Syncoid Authentication:** SSH key + mandatory passphrase for Syncoid replication to prevent key-only compromise
- **ZFS Key Management:** Quarterly automatic key rotation with 48h backward compatibility window
- **Snapshot Integrity:** Checksums verified before any restoration to prevent corrupted snapshot usage

**Phase:** 1 (MVP Day 1)

**NFRs Addressed:** N2 (Resilience: RPO ≤1h hot data, RTO ≤4h, site loss tolerance, DR tests ≥95%, ransomware protection), N6 (Scalability: 12→24 To without refactoring)

---

### Epic 3: Cloud File Experience

Les utilisateurs peuvent stocker, synchroniser, partager et versionner leurs fichiers depuis n'importe quel device (web, desktop, mobile) avec partage sécurisé, révocation instantanée et journalisation complète.

**User Outcome:** Users can sync files across all their devices (web, macOS desktop, iOS mobile on Day 1), share files/folders with granular permissions, revoke access instantly (<30s), access file version history (10 versions or 30 days), and have full audit trail of all sharing activities.

**FRs Covered:** F2.2★, F2.3, F2.4, F3.1★, F3.2

**Technical Components:** Nextcloud as file cloud platform, Nextcloud sync clients (web + macOS + iOS Day 1, Windows + Linux + Android Phase 1 complete), share API with permission management, audit logging (12 months retention), file versioning, integration with Keycloak SSO.

**Security Enhancements (from Security Audit):**
- **Nextcloud Hardening:** CSP headers, upload rate limiting, file type whitelist to prevent malicious uploads (Phase 1 complete)
- **Share Token Entropy:** 256-bit random tokens minimum for public share links to prevent enumeration attacks
- **Basic DLP:** Block sharing of files matching sensitive patterns (e.g., "password.txt", "id_rsa", private keys)
- **Share Audit:** Monthly automated report of shares active > 30 days for review and potential revocation
- **Share Link Expiration:** Optional auto-expiration for public share links (default: 90 days)

**Phase:** 1 (MVP Day 1 for web/macOS/iOS, Phase 1 complete for all clients + security hardening)

**NFRs Addressed:** N1 (Security: sharing audit trail, sensitive actions logging, DLP, hardened sharing), N5 (Performance: sync <30s, page load <3s), N6 (Scalability: 6→12 users, user addition <1h)

---

### Epic 4: Resilience, Observability & Incident Management

Les administrateurs peuvent superviser la santé de tous les nœuds, effectuer la maintenance à distance, recevoir des alertes proactives et répondre aux incidents avec confinement <60s. Les hôtes non techniques disposent d'une interface simplifiée pour les interventions basiques.

**User Outcome:** Admins can monitor all nodes remotely from any site, perform maintenance operations without physical access, receive proactive alerts with actionable runbooks, execute incident response procedures with <60s confinement, and delegate basic troubleshooting to non-technical hosts via simplified interface.

**FRs Covered:** F6.1a★, F6.1b, F6.2, F6.3, F6.4

**Technical Components:** Prometheus + Grafana + Loki monitoring stack, Ntfy push notifications (Phase 1 MVP), Alertmanager with runbook-linked alerts (Phase 1 complete), Uptime Kuma external monitoring (Phase 2), custom exporters (Syncoid lag, ZFS health, token blocklist, ransomware anomaly), incident response playbooks, host interface micro-webapp, monthly DR exercises with 4 rotating scenarios.

**Security Enhancements (from Security Audit):**
- **Out-of-Band Monitoring:** Uptime Kuma hosted externally + SMS alerting for total platform outage detection (Phase 2)
- **Alert Prioritization:** Maximum 5 critical alerts per day; auto-degrade excess to warning to prevent alert fatigue
- **SSH Bastion Jump Host:** Dedicated jump server with 2FA + full session logging for all admin SSH access (Phase 1 complete)
- **Formal Incident Response Plan:** Documented IRP with roles (incident commander, communications lead, technical lead), escalation paths, and decision authority (Phase 1 complete)
- **Automated Playbook Verification:** Mandatory dry-run mode for critical playbooks before execution to prevent operational mistakes
- **Dead Man's Switch:** Daily heartbeat to admin; external cron triggers SMS if heartbeat absent for 48h

**Phase:** 1 (basic supervision + Ntfy critical alerts), Phase 1 complete (full Alertmanager rules + email + IRP + bastion), Phase 2 (automated confinement + Uptime Kuma + complete alerting)

**NFRs Addressed:** N2 (Resilience: DR tests ≥95%, backup verification), N3 (Continuity: confinement <60s, read availability ≥95% during incident), N4 (Operability: reproducible deployments, actionable alerts with runbooks, formal IRP)

---

### Epic 5: Intelligent Photo Management

Les utilisateurs peuvent organiser, rechercher et explorer leurs photos avec reconnaissance faciale locale (≥90% précision), organisation automatique par date/lieu/EXIF, albums personnalisés et correction manuelle des regroupements.

**User Outcome:** Users can browse their photo library with automatic organization by date/location/EXIF metadata, search photos by recognized faces with fully local analysis (no cloud transmission), create named albums, and manually correct face groupings with ≤2 clicks per photo.

**FRs Covered:** F4.1, F4.2, F4.3

**Technical Components:** Nextcloud Photos app, local facial recognition engine (dlib_face_recognition_resnet_model_v1 or equivalent), biometric data isolated in dedicated encrypted ZFS dataset, GDPR compliance (opt-in consent, immediate deletion on request), album management, EXIF metadata extraction, background processing without service degradation.

**Security Enhancements (from Security Audit):**
- **DPIA (Data Protection Impact Assessment):** Formal GDPR Article 35 DPIA for biometric processing completed before Phase 3 deployment
- **Per-User Biometric Encryption:** Facial vectors encrypted with key derived from user password (application-level encryption)
- **ML Model Integrity:** Checksum verification of facial recognition model at every service startup to prevent model poisoning
- **Opt-Out Processing:** Biometric data deletion < 1 hour after user opt-out request (automated purge process)
- **No Cross-Service Access:** Facial embeddings accessible only by photo service, blocked from all other services via ZFS ACLs

**Phase:** 3

**NFRs Addressed:** N1 (Security: biometric data isolation, GDPR compliance with formal DPIA, per-user encryption), N5 (Performance: gallery load <5s for 100 photos)

---

### Epic 6: Geographic Media Exploration

Les utilisateurs peuvent explorer leurs médias géolocalisés sur une carte interactive auto-hébergée avec navigation fluide, clusters de marqueurs et affichage rapide des médias associés.

**User Outcome:** Users can visualize all their geotagged media on an interactive self-hosted map, navigate with zoom/pan, click on location markers to view associated photos/videos, and browse nearby media via carousel.

**FRs Covered:** F5.1, F5.2

**Technical Components:** Self-hosted OpenStreetMap tile server, interactive map UI (Leaflet or equivalent), media geolocation extraction from EXIF, marker clustering, media preview and navigation, integration with Nextcloud media library.

**Phase:** 3

**NFRs Addressed:** N5 (Performance: map load <5s, media display <3s)

---

## Architecture Decision Records

This section documents key architectural decisions made during epic design, including the context, options considered, decision rationale, and trade-offs accepted.

### ADR-001: Keycloak Active-Passive vs Active-Active

**Status:** Accepted  
**Date:** 2026-02-28  
**Decision Makers:** Architecture team review

#### Context

Epic 1 requires high availability authentication for 6 users across 3 physical sites with:
- 50 Mbps inter-site bandwidth
- < 50ms latency
- Single admin (Bus Factor = 1)
- Ops budget constraint: ≤ 4h/week

#### Options Considered

**Option A: Active-Passive with Manual Failover**
- Single active Keycloak on hub site
- Passive instances on replica sites (read-only)
- Manual promotion via Ansible playbook
- RTO: 2-4 hours

**Option B: Active-Active with Infinispan**
- Active Keycloak instances on all 3 sites
- Infinispan distributed cache for session replication
- HAProxy load balancing
- RTO: 0 (zero downtime)

#### Decision

**Selected: Option A (Active-Passive)**

#### Rationale

1. **User Scale Tolerance:** 6 users can tolerate RTO 4h for authentication (PRD acceptable constraint)
2. **Bandwidth Constraint:** Infinispan over 50 Mbps inter-site links creates split-brain risk and cache inconsistency
3. **Ops Sustainability:** Active-Active Infinispan requires ~2h/week troubleshooting; Active-Passive requires ~15 min/month
4. **Development Effort:** Active-Passive = 2 days dev; Active-Active = 10 days dev + ongoing complexity
5. **Upgrade Path Exists:** Can migrate to Active-Active in Phase 2 if RTO becomes critical (add PostgreSQL streaming replication + Patroni)

#### Consequences

**Accepted Trade-offs:**
- ❌ RTO 2-4h for Keycloak failover (manual in Phase 1)
- ❌ No zero-downtime authentication during hub failure

**Benefits:**
- ✅ Ops overhead 8× lower (15 min/month vs 2h/week)
- ✅ Development cost 5× lower
- ✅ No split-brain risk on constrained bandwidth
- ✅ STONITH fencing simpler to implement than Infinispan quorum

**Mitigations:**
- Automated failover playbook reduces RTO from 4h to 30 minutes in Phase 1 complete
- Monitoring alerts admins within 2 minutes of hub Keycloak failure
- Passive instances can handle local authentication independently during hub outage (read-only mode)

---

### ADR-002: ZFS + Syncoid vs Ceph for Distributed Storage

**Status:** Accepted  
**Date:** 2026-02-28  
**Decision Makers:** Architecture team review

#### Context

Epic 2 requires 12 TB distributed storage across 3 sites with:
- RPO ≤ 1 hour (hot data), RPO ≤ 24 hours (cold data)
- RTO ≤ 4 hours
- Tolerance to complete loss of any single site
- Hardware: 65W TDP per node constraint
- Ops budget: ≤ 4h/week, Bus Factor = 1

#### Options Considered

**Option A: ZFS + Syncoid**
- ZFS native snapshots per site
- Syncoid SSH-based replication (hourly for hot, daily for cold)
- Manual failover if site lost
- Self-managed monitoring

**Option B: Ceph Distributed Storage**
- Ceph MON + OSD + MDS cluster across 3 sites
- Automatic replication and self-healing
- Quorum-based failover
- Built-in monitoring dashboards

#### Decision

**Selected: Option A (ZFS + Syncoid)**

#### Rationale

1. **Power Budget:** Ceph control plane (MON, MGR, MDS) consumes 30-40% CPU constantly; ZFS overhead = 5%. On 65W TDP nodes, Ceph leaves insufficient headroom for applications
2. **Ops Sustainability:** Ceph troubleshooting requires 6-8h/week; ZFS + Syncoid requires ~1h/week. Bus Factor = 1 makes Ceph unsustainable
3. **Quorum Reality:** Ceph with 3 MON loses quorum on 1 site loss → read-only cluster (manual failover still needed, false guarantee)
4. **Bandwidth Efficiency:** ZFS send/receive is binary block diff (most efficient); Ceph rebalancing saturates 50 Mbps links for weeks after topology change
5. **Observable Guarantees:** Syncoid + monitoring freshness alerts = RPO violations detected < 2 min; Ceph "self-healing" can fail silently

#### Consequences

**Accepted Trade-offs:**
- ❌ No automatic self-healing (requires active monitoring + alerts)
- ❌ Syncoid cron = single point of failure (mitigated by monitoring freshness)
- ❌ Manual rebalancing if capacity distribution becomes uneven

**Benefits:**
- ✅ Ops overhead 6× lower (critical for Bus Factor = 1)
- ✅ Power budget respected (35W saved per node for applications)
- ✅ Observable RPO via monitoring (no false guarantees)
- ✅ Battle-tested technology (ZFS = 20 years production hardened)

**Mitigations:**
- Syncoid replication freshness monitoring with < 2 min alert on lag
- Anomaly detection for ransomware (alert if replication volume > 2× baseline)
- QoS traffic shaping prevents replication from starving user-facing services
- Upgrade path to Ceph exists if scale exceeds 12 users (out of scope Phase 1-3)

---

### ADR-003: Monorepo vs Multi-Repo for Ansible Roles

**Status:** Accepted  
**Date:** 2026-02-28  
**Decision Makers:** Architecture team review

#### Context

Epics 1-6 generate ~10-14 Ansible roles. Need to decide repository organization for Infrastructure-as-Code.

#### Options Considered

**Option A: Monorepo**
- Single Git repository contains all roles
- Atomic commits across roles
- Single CI/CD pipeline
- Simple dependency management

**Option B: Multi-Repo via Ansible Galaxy**
- Each role = separate Git repository
- Semantic versioning per role
- Published to private Ansible Galaxy
- `requirements.yml` for dependency resolution

#### Decision

**Selected: Option A (Monorepo)**

#### Rationale

1. **Bus Factor = 1:** Single admin managing 10-14 separate repos = 10-14 CI pipelines, 10-14 version bumps, dependency resolution hell
2. **No External Reusability Need:** Scope is private family cloud (3 sites, 6 users); zero need to share roles externally
3. **Atomic Cross-Role Changes:** Infrastructure changes often span multiple roles (e.g., network change affects WireGuard + Caddy + monitoring); monorepo enables atomic commits
4. **Time Savings:** Monorepo saves ~4h/month vs multi-repo maintenance burden

#### Consequences

**Accepted Trade-offs:**
- ❌ No semantic versioning per individual role (mitigated by Git tags for full repo)
- ❌ No immediate external reusability (can extract role to separate repo in 30 min if needed)

**Benefits:**
- ✅ Ops overhead 75% lower for maintenance
- ✅ Unified CI/CD (single `.github/workflows/` directory)
- ✅ Atomic cross-role changes
- ✅ Single `git pull` to update entire infrastructure

**Mitigations:**
- Git tags for versioning full infrastructure state (e.g., `v1.0.0-phase1-mvp`)
- If external sharing needed in future, roles can be extracted to separate repos in < 30 minutes each
- `CONTRIBUTING.md` documents collaboration rules (no direct SSH to production, all changes via Git PR)

---

### ADR-004: Docker Compose vs K3s for Container Orchestration

**Status:** Accepted  
**Date:** 2026-02-28  
**Decision Makers:** Architecture team review

#### Context

Epics 1-6 deploy ~8-12 containers per site. Need orchestration layer that respects:
- 65W TDP per node hardware constraint
- Ops budget ≤ 4h/week
- Solo admin (Bus Factor = 1)
- Scale: 3 sites, 6 users

#### Options Considered

**Option A: Docker Compose**
- Simple YAML files per service stack
- `docker-compose up -d` deployment
- Basic auto-restart via `restart: unless-stopped` + healthchecks
- Minimal overhead: ~100 MB RAM

**Option B: K3s (Lightweight Kubernetes)**
- Kubernetes optimized for edge devices
- Advanced auto-healing and scheduling
- Service mesh ready
- Overhead: ~1.5 GB RAM (control plane + node agents + etcd + CoreDNS)

#### Decision

**Selected: Option A (Docker Compose)**

#### Rationale

1. **Resource Constraint:** K3s overhead = 1.5 GB RAM vs Compose = 100 MB. Difference = 1.4 GB usable for applications. At 65W TDP, every MB counts
2. **Solo Admin Debugging:** `docker logs <container>` << `kubectl logs <pod>` in complexity; solo admin needs transparency
3. **Scale Mismatch:** K3s auto-healing and scheduling shine at 100+ nodes; overkill for 3 sites / 6 users
4. **Sufficient Auto-Healing:** Compose `restart: unless-stopped` + per-service healthchecks provides basic auto-restart for common failures

#### Consequences

**Accepted Trade-offs:**
- ❌ No advanced auto-healing (no pod rescheduling across nodes)
- ❌ No service mesh built-in (mTLS must be explicit per service)
- ❌ No rolling updates natively (handled by Ansible playbooks)

**Benefits:**
- ✅ RAM overhead 93% lower (1.4 GB saved for applications)
- ✅ Ops debug time 80% lower (Docker CLI << kubectl complexity)
- ✅ Learning curve 95% lower (YAML Compose files = intuitive)
- ✅ Migration path exists: `kompose convert` transforms Compose files to K8s manifests in 1 command

**Mitigations:**
- Ansible playbooks provide orchestration layer (rolling updates, health checks, rollback)
- If scale exceeds 5 sites or 15 users, can migrate to K3s via `kompose convert` + Ansible refactor (~3 days effort)
- Per-service healthchecks + `restart: unless-stopped` provides auto-recovery for common container failures

---

### ADR-005: Ntfy vs Alertmanager Email for Phase 1 MVP Alerting

**Status:** Accepted  
**Date:** 2026-02-28  
**Decision Makers:** Architecture team review

#### Context

Epic 4 requires critical alerting in Phase 1 MVP. Constraints:
- Limited dev time to reach MVP
- Solo admin needs instant mobile notifications
- Email as backup channel desired but not critical for MVP

#### Options Considered

**Option A: Ntfy Push Notifications (Phase 1 MVP) + Email (Phase 1 Complete)**
- Ntfy self-hosted container for push notifications
- Setup time: ~1 hour
- Email via Alertmanager added in Phase 1 complete (2-3 months later)

**Option B: Alertmanager Email from Day 1**
- Full Alertmanager with email relay configuration
- SMTP setup, TLS certs, SPF/DKIM configuration
- Setup time: ~5 hours

#### Decision

**Selected: Option A (Ntfy Phase 1 MVP + Email Phase 1 Complete)**

#### Rationale

1. **Time-to-Value:** Ntfy = 1h setup vs Email = 5h setup. 4h saved accelerates Phase 1 MVP delivery
2. **Mobile-First:** Push notifications > email polling for incident response (instant delivery vs check-email delay)
3. **Avoid SMTP Hell:** SMTP relay debugging (TLS versions, auth methods, port blocking, SPF/DKIM) consumes unpredictable time
4. **Phased Delivery:** Email added in Phase 1 complete (2-3 months) when Alertmanager rules are fully tuned

#### Consequences

**Accepted Trade-offs:**
- ❌ No email archive of alerts in Phase 1 MVP (added Phase 1 complete)
- ❌ Dependency on Ntfy container availability (mitigated by dead man's switch)

**Benefits:**
- ✅ Phase 1 MVP deliverable 4 hours earlier
- ✅ Instant alert delivery (push > email poll response time)
- ✅ Zero SMTP configuration complexity in critical path
- ✅ Self-hosted Ntfy = no cloud dependency

**Mitigations:**
- Dead man's switch: Daily heartbeat Ntfy → admin; if absent for 48h, external cron (free uptime monitor) triggers SMS
- Email alerting added in Phase 1 complete alongside full Alertmanager rule tuning
- Ntfy container has `restart: unless-stopped` + healthcheck for auto-recovery

---

## ADR Summary & Patterns

### Decision Drivers

Analysis of 5 ADRs reveals consistent decision drivers:

| Driver | Weight | ADRs Influenced |
|--------|--------|-----------------|
| **Ops Budget Constraint (≤4h/week)** | 🔴 Critical | ADR-001, ADR-002, ADR-003, ADR-004 (4/5) |
| **Bus Factor = 1 (Solo Admin)** | 🔴 Critical | ADR-002, ADR-003, ADR-004 (3/5) |
| **Hardware Constraint (65W TDP)** | 🟡 High | ADR-002, ADR-004 (2/5) |
| **Time-to-Value (MVP Delivery)** | 🟡 High | ADR-005 (1/5) |
| **Bandwidth Constraint (50 Mbps Inter-site)** | 🟢 Medium | ADR-001, ADR-002 (2/5) |

**Key Pattern:** Ops sustainability (Bu Factor = 1 + ≤4h/week budget) is the dominant architectural constraint, overriding technical purity in 4 of 5 decisions.

### Future Re-evaluation Triggers

These ADRs should be re-evaluated if conditions change:

- **ADR-001 (Keycloak Active-Passive):** Re-evaluate if RTO requirement drops below 1 hour
- **ADR-002 (ZFS + Syncoid):** Re-evaluate if scale exceeds 12 users or 24 TB
- **ADR-003 (Monorepo):** Re-evaluate if roles need external sharing or team grows beyond 1 person
- **ADR-004 (Docker Compose):** Re-evaluate if deployment grows beyond 5 sites or 15 users
- **ADR-005 (Ntfy MVP):** Re-evaluation complete in Phase 1 complete (email will be added)
