---
stepsCompleted: ["step-01-validate-prerequisites", "step-02-design-epics", "step-03-create-stories", "step-04-final-validation"]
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

#### Stories

### Story 1.1: Platform Foundation Deployment

As a platform administrator,
I want to deploy the base infrastructure across 3 sites with Ansible automation,
So that I have a reproducible foundation for all services with IaC practices.

**Acceptance Criteria:**

**Given** 3 bare-metal Debian 12 Stable hosts with non-root sudo user and SSH access
**When** I run the Ansible playbook `site.yml` with inventory for hub + 2 replicas
**Then** all 3 hosts have Docker + Docker Compose installed and operational
**And** ZFS pools initialized on each host (ssd-pool, hdd-pool) with monitoring enabled
**And** Base Docker networks created (proxy-net, db-net, monitoring-net) with proper isolation
**And** System hardening applied (unattended-upgrades, nftables firewall base rules, Docker seccomp profiles)
**And** Deployment completes in < 20 minutes per site with idempotent playbook (re-run = no changes)
**And** All configuration is version-controlled in Git with no hardcoded secrets

---

### Story 1.2: Secure Multi-Site Network

As a platform administrator,
I want to establish encrypted WireGuard VPN tunnels between all 3 sites in hub-spoke topology,
So that services can communicate securely across sites with < 2ms added latency overhead.

**Acceptance Criteria:**

**Given** Story 1.1 platform foundation deployed on all 3 sites
**When** I configure WireGuard via Ansible role with hub = 10.0.0.1, replica1 = 10.0.0.2, replica2 = 10.0.0.3
**Then** WireGuard tunnels establish automatically on boot within 10 seconds
**And** Hub can ping both replicas at 10.0.0.2 and 10.0.0.3 with < 52ms RTT (< 2ms overhead over 50ms baseline)
**And** Replicas can ping hub at 10.0.0.1 with < 52ms RTT
**And** WireGuard keys rotated automatically every 90 days via Ansible cron task
**And** Tunnels survive network disruption and auto-reconnect within 30 seconds
**And** Monitoring alerts if any tunnel is down for > 2 minutes
**And** Traffic is encrypted with ChaCha20-Poly1305 (verified via tcpdump on external interface)

---

### Story 1.3: HTTPS Gateway with Auto-Renewal

As a user,
I want to access all platform services over HTTPS with valid certificates,
So that my connections are encrypted and browsers show no security warnings.

**Acceptance Criteria:**

**Given** Story 1.2 secure network established with WireGuard
**When** I deploy Caddy reverse proxy on hub site via Docker Compose with auto-TLS enabled
**Then** Caddy obtains Let's Encrypt certificates for platform domains (*.privatecloud.family) within 60 seconds
**And** All HTTP traffic redirects to HTTPS with 301 status code
**And** Certificates auto-renew 30 days before expiration with proactive alert if renewal fails
**And** Caddy serves as reverse proxy for all services (Keycloak, Nextcloud, Grafana, etc.) on proxy-net Docker network
**And** TLS 1.2+ only with secure cipher suites (no SSLv3, TLS 1.0/1.1)
**And** Rate limiting configured: 100 req/min per IP, 10 req/min for login endpoints
**And** fail2ban integration bans IPs after 5 failed login attempts in 10 minutes for 1 hour
**And** Caddy monitoring exports metrics to Prometheus scrape endpoint

---

### Story 1.4: Centralized Identity Service

As a user,
I want to authenticate once and access all platform services without re-entering credentials,
So that I have a seamless SSO experience across Nextcloud, Grafana, and future services.

**Acceptance Criteria:**

**Given** Story 1.3 HTTPS gateway operational with Caddy
**When** I deploy Keycloak 24+ via Docker Compose with PostgreSQL 16 backend on hub site
**Then** Keycloak is accessible at https://auth.privatecloud.family with valid HTTPS certificate
**And** PostgreSQL `keycloak_db` database created with dedicated user `keycloak_user` (password via Ansible vault)
**And** Keycloak realm `privatecloud` created with OIDC protocol enabled
**And** Keycloak active-passive configuration: hub = active instance, replicas = passive (read-only standby)
**And** Passive instances synchronize via PostgreSQL replication with < 5 second lag
**And** Monitoring dashboards show Keycloak health (active requests, DB connection pool, response time <500ms)
**And** Admin console accessible to platform admins only via separate realm `master`
**And** Keycloak container restart policy `unless-stopped` with healthcheck every 30 seconds

---

### Story 1.5: Multi-Factor Authentication Enforcement

As a security-conscious user,
I want to configure a second factor (TOTP app or WebAuthn) for login,
So that my account is protected even if my password is compromised.

**Acceptance Criteria:**

**Given** Story 1.4 Keycloak identity service operational
**When** I create a new user account or first login to existing account
**Then** Keycloak enforces MFA enrollment before granting access to any service (F1.2★)
**And** MFA options available: TOTP (Google Authenticator, Authy) or WebAuthn (YubiKey, passkey)
**And** Users can register up to 5 MFA devices per account (1 primary + 4 backup)
**And** MFA is required for initial session establishment (login) but not for session renewal on trusted devices
**And** Step-up MFA enforced for sensitive operations: role changes, device management, break-glass access
**And** Recovery codes generated (10 codes, single-use) during MFA enrollment, stored encrypted in Keycloak
**And** MFA device management UI allows users to revoke/add devices with step-up MFA confirmation
**And** Admin can reset user MFA in emergency scenarios with action logged in audit trail

---

### Story 1.6: Role-Based Access Control

As a platform administrator,
I want to assign users to 4 distinct roles with separated permissions,
So that access follows least-privilege principle across all services.

**Acceptance Criteria:**

**Given** Story 1.4 Keycloak identity service with realm `privatecloud` configured
**When** I define 4 Keycloak roles: `user`, `platform_admin`, `incident_operator`, `technical_host`
**Then** Role `user`: read/write own files, manage own shares, view own dashboard
**And** Role `platform_admin`: full access to Grafana, Ansible management, all user data (break-glass only), role assignment
**And** Role `incident_operator`: read access to monitoring, incident management workflows, no user data access
**And** Role `technical_host`: limited UI (health check, guided reboot), no config changes, no data access
**And** Roles mapped to OIDC claims (`roles` attribute in JWT) for all integrated services
**And** Platform admin can assign/revoke roles via Keycloak admin console with changes effective within 30 seconds
**And** Role changes logged in audit trail with timestamp, actor, target user, old role, new role
**And** Default new user role = `user` (requires admin elevation for other roles)
**And** RBAC enforced at service layer (Nextcloud, Grafana) via OIDC group mapping

---

### Story 1.7: Device Trust Levels & Session Policies

As a user,
I want my trusted devices to have longer session durations without re-authentication,
So that I balance security with convenience based on device risk profile.

**Acceptance Criteria:**

**Given** Story 1.5 MFA enforcement and Story 1.6 RBAC configured
**When** I authenticate from a device with MFA
**Then** Keycloak tracks device fingerprint (browser user-agent + IP + device ID cookie)
**And** Session policies applied based on device trust level (F1.4★):
  - **Trusted device** (manually marked + 3+ successful logins): 7 days session, no MFA for renewal
  - **Known device** (browser with valid cookie, same IP subnet): 72 hours session, no MFA for renewal
  - **Unknown device** (first-time or cleared cookies): 8 hours session, MFA required for renewal
**And** Users can manage trusted devices in profile settings: view list, revoke trust, mark as trusted
**And** Device trust resets after 90 days of inactivity (requires re-trust flow)
**And** Step-up MFA always required for sensitive operations regardless of device trust level
**And** Session refresh tokens valid for trust-level duration (7d, 72h, 8h), access tokens short-lived (5 min)
**And** Session policy changes propagate to all services via OIDC token validation within 5 minutes

---

### Story 1.8: Instant Session Revocation

As a platform administrator,
I want to revoke a user session and block further access within 5 seconds,
So that I can immediately contain compromised accounts or terminate rogue sessions.

**Acceptance Criteria:**

**Given** Story 1.7 session policies operational with JWT tokens
**When** Admin revokes a user session via Keycloak admin console or incident response API
**Then** Revoked JWT token IDs added to Caddy in-memory block-list within 2 seconds
**And** Any request with revoked JWT returns HTTP 401 Unauthorized within 5 seconds of revocation (N1)
**And** Block-list synchronized across all 3 sites via Redis Pub/Sub or shared state in < 3 seconds
**And** Revoked user cannot obtain new access tokens until session is explicitly reinstated
**And** Session revocation logged in audit trail with timestamp, admin actor, target user, revocation reason
**And** Block-list pruned automatically: expired tokens removed after TTL + 1 hour (prevent memory bloat)
**And** Monitoring dashboard shows block-list size and revocation latency p99 < 5 seconds
**And** Emergency "revoke all sessions" command available to platform admins with 2-person approval

---

### Story 1.9: Encrypted Service Communication

As a platform administrator,
I want all inter-service communication encrypted with mutual TLS,
So that internal network traffic is protected against eavesdropping and tampering.

**Acceptance Criteria:**

**Given** Story 1.4 Keycloak and Story 1.3 Caddy deployed with TLS
**When** I configure mTLS between Caddy ↔ Keycloak and all service-to-service communication
**Then** Caddy presents client certificate to Keycloak for backend requests
**And** Keycloak validates Caddy client certificate and rejects requests without valid cert
**And** All services on db-net, proxy-net use Docker-generated internal certificates with 90-day rotation
**And** PostgreSQL connections from Keycloak use TLS with `sslmode=require` in connection string
**And** Service-to-service traffic on internal Docker networks encrypted (verified via packet capture showing TLS handshake)
**And** Certificate expiration monitoring alerts 30 days before expiry with escalation at 7 days
**And** Ansible automation renews/rotates internal certs with zero-downtime deployment
**And** mTLS enforcement logged: connection attempts without valid cert logged and rejected

---

### Story 1.10: MFA Brute-Force Protection

As a security administrator,
I want to block accounts after repeated failed MFA attempts,
So that attackers cannot abuse MFA fatigue or brute-force backup codes.

**Acceptance Criteria:**

**Given** Story 1.5 MFA enforcement configured in Keycloak
**When** A user enters incorrect MFA code 3 times within 5 minutes
**Then** Keycloak temporarily locks the account for 15 minutes (progressive lockout)
**And** Lock duration doubles on repeated violations: 15min → 30min → 1h → 4h (max)
**And** Account lock notification sent to user's registered email: "MFA failed attempts detected, account locked for X minutes"
**And** Platform admin receives alert via Ntfy push notification after 2nd lockout within 24 hours
**And** Admin can manually unlock account via Keycloak console with action logged in audit trail
**And** Lockout counters reset after 24 hours of no violations
**And** Failed MFA attempts logged with timestamp, user, source IP, device fingerprint for forensic analysis
**And** Brute-force protection applies to all MFA methods: TOTP codes, WebAuthn challenges, recovery codes
**And** Legitimate user can use recovery code to unlock account after cooldown period (30 min minimum)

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

#### Stories

### Story 2.1: ZFS Dual-Pool Encrypted Storage

As a platform administrator,
I want to configure dual ZFS pools with native encryption on each site,
So that user data is encrypted at rest with minimal performance overhead.

**Acceptance Criteria:**

**Given** Story 1.1 platform foundation with ZFS utilities installed
**When** I run the Ansible playbook to configure ZFS storage on each of 3 sites
**Then** `ssd-pool` created on NVMe/SSD devices with aes-256-gcm encryption enabled
**And** `hdd-pool` created on HDD devices with aes-256-gcm encryption enabled
**And** Encryption keys generated using `/dev/urandom` (256-bit) and stored in Ansible vault
**And** Pools automatically import on boot with keys loaded from secure location
**And** ZFS features enabled: compression=lz4, atime=off, xattr=sa for performance
**And** Pool health monitoring via `zpool status` exported to Prometheus every 60 seconds
**And** Monitoring alerts if pool status != ONLINE or scrub shows errors
**And** Read performance: ssd-pool ≥500 MB/s sequential, hdd-pool ≥150 MB/s sequential (verified with `dd` test)
**And** Encryption overhead < 5% CPU at peak I/O (verified with `iostat` during load test)

---

### Story 2.2: Private User Isolation

As a user,
I want my files stored in a private space inaccessible to other users,
So that my data remains confidential even from platform administrators in normal operation.

**Acceptance Criteria:**

**Given** Story 2.1 ZFS dual-pool encrypted storage configured
**When** A new user account is created in Keycloak
**Then** Dedicated ZFS dataset created: `ssd-pool/users/{username}` for hot data
**And** Dedicated ZFS dataset created: `hdd-pool/users/{username}` for cold data
**And** Dataset quota enforced at ZFS level: 2 To per user (initial allocation for 6 users × 2 To = 12 To)
**And** POSIX permissions set: owner = `{username}`, mode = 0700 (no group/other access)
**And** Dataset properties: `recordsize=128K` for optimal file I/O, `sync=standard`
**And** User datasets isolated from other users at filesystem level (verified with `ls -la` from other user context shows permission denied)
**And** Admin break-glass access requires explicit elevation logged in audit trail (F2.1★)
**And** Dataset usage monitored via `zfs list -o space` with alert at 90% quota
**And** User can view their quota and usage in Nextcloud web UI dashboard

---

### Story 2.3: Storage Capacity Provisioning

As a platform administrator,
I want to verify that the platform provides 12 To usable storage capacity,
So that all 6 users have their guaranteed 2 To allocation with room for snapshots.

**Acceptance Criteria:**

**Given** Story 2.2 private user isolation with per-user datasets
**When** I query total usable capacity across all 3 sites via Ansible facts gathering
**Then** Total raw capacity ≥ 18 To (allowing 33% overhead for snapshots, replication, filesystem metadata)
**And** Usable capacity after RAID/redundancy: 12 To minimum available for user data (F3.3★)
**And** Capacity distributed: hub site ≥4 To, replica1 ≥4 To, replica2 ≥4 To
**And** Free space monitoring per pool: alert at 80% used (warning), critical at 90% used
**And** Monitoring dashboard shows capacity breakdown: used by user, used by snapshots, free space
**And** Capacity expansion documented: steps to add new vdev to pools with < 1 day downtime (N6)
**And** Storage topology visualization available in Grafana: pools, datasets, quotas
**And** Annual capacity planning report: growth rate, projected exhaustion date (if < 18 months, alert admin)

---

### Story 2.4: Automated Snapshot Scheduling

As a platform administrator,
I want ZFS snapshots created automatically on a predictable schedule,
So that I can recover user data from point-in-time copies with ≤1h RPO for hot data.

**Acceptance Criteria:**

**Given** Story 2.2 private user isolation with ZFS datasets
**When** I deploy Sanoid snapshot automation via Ansible with cron scheduling
**Then** `ssd-pool` (hot data) snapshots created: hourly (keep 48h), daily (keep 30d), weekly (keep 12w)
**And** `hdd-pool` (cold data) snapshots created: daily (keep 90d), weekly (keep 52w), monthly (keep 24m)
**And** Snapshot naming convention: `{dataset}@autosnap_hourly_{YYYYMMDD_HHMM}`
**And** Retention policy enforced automatically: old snapshots deleted per schedule
**And** Snapshot creation completes within < 10 seconds per dataset (atomic operation)
**And** Monitoring: alert if snapshot creation fails or age of latest snapshot exceeds schedule + 20%
**And** Snapshot list accessible to users via Nextcloud UI (read-only, can trigger restore)
**And** Snapshot space usage tracked: prevent snapshots from consuming > 30% of pool capacity
**And** Test restoration: monthly random snapshot selected, restored to temp location, integrity verified (N2)

---

### Story 2.5: Inter-Site Data Replication

As a platform administrator,
I want user data replicated from hub to both replica sites automatically,
So that the platform tolerates complete loss of any single site without data loss.

**Acceptance Criteria:**

**Given** Story 2.4 automated snapshot scheduling operational with Sanoid
**When** I deploy Syncoid replication automation via Ansible cron tasks
**Then** Hourly replication job: hub `ssd-pool` → replica1 and replica2 `ssd-pool`
**And** Daily replication job: hub `hdd-pool` → replica1 and replica2 `hdd-pool`
**And** Syncoid uses SSH transport over WireGuard VPN (10.0.0.x addresses) with compression enabled
**And** Authentication: SSH key + mandatory passphrase (stored in Ansible vault, Security Enhancement)
**And** Replication sends only incremental diffs using ZFS send/receive (bandwidth efficient)
**And** Replication respects QoS limits: max 35 Mbps (70% of 50 Mbps link capacity) to avoid starving user traffic
**And** Replication lag monitored: alert if lag > 2 hours for hot data, > 36 hours for cold data
**And** Failed replication attempts logged with automatic retry after 15 minutes (max 3 retries before escalation alert)
**And** Monitoring dashboard shows: replication lag per dataset, bandwidth usage, last successful sync timestamp
**And** Site loss simulation test: disconnect hub, verify replicas have data < 1h old (RPO validation, N2)

---

### Story 2.6: Immutable Backup Protection

As a platform administrator,
I want snapshots to be immutable and protected from deletion,
So that ransomware or rogue admin cannot destroy backup data.

**Acceptance Criteria:**

**Given** Story 2.4 automated snapshots created via Sanoid
**When** A snapshot is created and flagged as immutable backup (daily snapshots)
**Then** ZFS `snapshot hold` applied to daily snapshots automatically via Sanoid post-hook
**And** Held snapshots cannot be destroyed except via privileged `zfs release` command
**And** Dedicated backup role (separate Linux user `backup_operator`) has read-only access to snapshots
**And** Backup operator role cannot delete datasets, snapshots, or modify data (WORM compliance, Security Enhancement)
**And** Only platform admin with 2FA step-up can release snapshot holds via Ansible playbook (logged in audit trail)
**And** Monitoring: alert if number of held snapshots deviates from expected count (tampering detection)
**And** Ransomware simulation test: attempt to `rm -rf` user data, verify files recoverable from held snapshot
**And** Immutable snapshot list visible in Grafana: snapshot name, hold status, creation date, size
**And** Documentation available: runbook for releasing holds in legitimate data purge scenarios

---

### Story 2.7: Ransomware Detection

As a platform administrator,
I want automated detection of anomalous replication patterns,
So that I'm alerted within minutes if ransomware encrypts user files en masse.

**Acceptance Criteria:**

**Given** Story 2.5 inter-site replication operational with baseline metrics
**When** Syncoid replication volume exceeds 2× rolling 7-day average (anomaly threshold)
**Then** Alert triggered via Ntfy push notification within 2 minutes: "Anomalous replication volume detected: {size} GB (baseline: {avg} GB)"
**And** Alert includes: affected dataset, replication size delta, timestamp, source site
**And** Platform admin can inspect detailed logs: which files changed, change pattern, user activity correlation
**And** Automatic baseline recalibration weekly to account for legitimate usage growth
**And** False positive mitigation: alert only if anomaly sustained for 2 consecutive replication cycles (30 min)
**And** Response playbook documented: steps to quarantine affected datasets, identify patient zero, restore from pre-infection snapshot
**And** Monitoring dashboard shows: replication volume timeseries, anomaly threshold line, alert history
**And** Test simulation monthly: inject synthetic file changes, verify alert triggers at correct threshold
**And** Integration with Story 1.8 session revocation: option to auto-revoke sessions of affected user on detection

---

### Story 2.8: Encryption Key Rotation

As a platform administrator,
I want ZFS encryption keys rotated automatically every quarter,
So that compromised keys have limited exposure window.

**Acceptance Criteria:**

**Given** Story 2.1 ZFS encrypted pools with encryption keys in Ansible vault
**When** Quarterly key rotation job executes via Ansible scheduled task (every 90 days)
**Then** New 256-bit encryption key generated using `/dev/urandom`
**And** ZFS `zfs change-key` command executed to rotate pool encryption key with zero downtime
**And** Old key retained for 48 hours (backward compatibility window, Security Enhancement)
**And** After 48h grace period, old key purged from Ansible vault and secure key storage
**And** Key rotation logged in audit trail: timestamp, admin actor, affected pools, key ID rotation
**And** Monitoring: alert 7 days before scheduled rotation (advance notice for admin)
**And** Key rotation verified: decrypt sample file using new key, confirm read success
**And** Key storage backup: encrypted copy of current keys stored off-site (encrypted with admin's GPG key)
**And** Emergency key recovery documented: steps to restore from GPG-encrypted backup if primary key lost
**And** Test key rotation in staging environment quarterly to validate zero-downtime process

---

### Story 2.9: Disaster Recovery Testing

As a platform administrator,
I want to conduct monthly disaster recovery exercises with documented success rate,
So that I validate RTO ≤4h and maintain ≥95% DR test success rate.

**Acceptance Criteria:**

**Given** Story 2.5 inter-site replication and Story 2.6 immutable backups operational
**When** Monthly DR exercise executed using 1 of 4 rotating scenarios
**Then** **Scenario 1 (Hub Loss):** Simulate hub site failure, promote replica1 to active, verify RTO ≤4h from detection to user access restored
**And** **Scenario 2 (Replica Loss):** Simulate replica1 failure, verify hub remains operational, replica2 continues replication
**And** **Scenario 3 (Ransomware Recovery):** Simulate file encryption, identify latest clean snapshot, restore to pre-infection state
**And** **Scenario 4 (Data Corruption):** Simulate filesystem corruption, restore from immutable snapshot, verify data integrity
**And** Each test documents: start time, detection time, recovery completion time, data loss amount (0 expected)
**And** Success criteria: user access restored, RPO ≤1h verified (data < 1h old), no data loss, all services functional
**And** Test results logged in tracking spreadsheet: date, scenario, duration, success/fail, lessons learned
**And** Success rate calculated over 12-month rolling window: ≥95% target (N2)
**And** Failed tests trigger incident review: root cause analysis, corrective actions, retest within 2 weeks
**And** DR runbook updated after each test: new steps documented, ambiguities clarified, timing estimates refined
**And** Annual full-site failover test: entire platform runs from replica site for 48 hours to validate true DR capability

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

#### Stories

### Story 3.1: Nextcloud Platform Deployment

As a user,
I want to access a secure file cloud platform integrated with SSO,
So that I can store and manage my files without managing separate credentials.

**Acceptance Criteria:**

**Given** Story 1.4 Keycloak SSO operational and Story 2.2 private user datasets created
**When** I deploy Nextcloud via Docker Compose with PostgreSQL backend
**Then** Nextcloud accessible at https://files.privatecloud.family with valid HTTPS certificate
**And** PostgreSQL `nextcloud_db` database created with dedicated user `nextcloud_user` (password via Ansible vault)
**And** Nextcloud integrated with Keycloak via OIDC for SSO authentication (users don't see separate Nextcloud login)
**And** User home directories mapped to ZFS datasets: `/var/www/html/data/{username}` → bind mount to `ssd-pool/users/{username}`
**And** Nextcloud container restart policy `unless-stopped` with healthcheck every 30 seconds
**And** Initial admin account created via Ansible automation (not manual setup wizard)
**And** Nextcloud apps enabled: Files, Activity, Notifications, Files_Versions, Files_Sharing
**And** Web UI page load < 3 seconds on 10 Mbps connection (N5)
**And** Monitoring: Nextcloud exporter sends metrics to Prometheus (active users, storage usage, response time)
**And** Background cron jobs configured for file scanning, previews, and cleanup tasks

---

### Story 3.2: Web File Access Interface

As a user,
I want to upload, download, browse, and organize my files via web browser,
So that I can access my files from any device without installing software.

**Acceptance Criteria:**

**Given** Story 3.1 Nextcloud platform deployed and accessible
**When** I authenticate via Keycloak SSO and access Nextcloud web UI
**Then** I can upload files via drag-and-drop or file picker (max 10 GB per file)
**And** I can download files by clicking with download starting within 2 seconds
**And** I can create folders, rename files/folders, move items, delete items
**And** I can search files by name with results appearing < 1 second for typical library (<1000 files)
**And** I can preview common file types (images, PDFs, text) without downloading
**And** I can view folder structure in list view or grid view with thumbnails
**And** Upload progress indicator shows percentage and estimated completion time
**And** File operations (move, rename, delete) complete within 5 seconds for files < 100 MB
**And** Quota indicator shows used/available storage with warning at 90% capacity
**And** All file operations logged to Activity stream visible in UI

---

### Story 3.3: macOS Desktop Sync Client

As a macOS user,
I want to sync a local folder with my cloud storage automatically,
So that my files are always up-to-date across my devices without manual uploads.

**Acceptance Criteria:**

**Given** Story 3.2 web file access operational with files stored in Nextcloud
**When** I install Nextcloud desktop client on macOS and authenticate via Keycloak SSO
**Then** Client prompts to select local sync folder (default: `~/Nextcloud`)
**And** Initial sync downloads all cloud files to local folder within 5 minutes for 1 GB of data
**And** File changes detected within 30 seconds: local change → cloud upload < 30s (F3.1★, N5)
**And** Cloud changes detected within 30 seconds: cloud change → local download < 30s
**And** Sync conflicts handled: both versions preserved with filename suffix `_conflict_YYYYMMDD_HHMM`
**And** Selective sync available: users can exclude folders from syncing to save local disk space
**And** Sync status visible: system tray icon shows syncing/up-to-date/error status
**And** Bandwidth throttling configurable: limit upload/download speed to prevent saturating connection
**And** Client auto-updates to latest version with user notification (no forced interruption)
**And** Sync continues in background when app closed (background agent runs on macOS login)

---

### Story 3.4: iOS Mobile Sync Client

As an iOS user,
I want to access, upload, and auto-sync photos from my iPhone,
So that my mobile content is backed up automatically to my private cloud.

**Acceptance Criteria:**

**Given** Story 3.2 web file access operational with Nextcloud platform
**When** I install Nextcloud iOS app and authenticate via Keycloak SSO
**Then** I can browse all my cloud files in iOS app with UI optimized for mobile (list/grid view)
**And** I can upload photos/videos from iOS Photos app with multi-select (batch upload up to 100 items)
**And** Auto-upload enabled: new photos taken on iPhone uploaded automatically to designated folder (e.g., `InstantUpload/`)
**And** Auto-upload respects iOS background restrictions: uploads when app active or in background (iOS 30s limit)
**And** Auto-upload configurable: WiFi-only or cellular+WiFi, video upload on/off
**And** I can download files for offline access with files available when device has no connectivity
**And** File changes sync within 30 seconds when app active and connected (F3.1★, N5)
**And** Share extension enabled: share files from other iOS apps directly to Nextcloud via system share sheet
**And** Biometric unlock available: Face ID / Touch ID for app access (optional security layer)
**And** App respects iOS low power mode: auto-upload paused to conserve battery

---

### Story 3.5: Secure File Sharing

As a user,
I want to share files or folders with other users or via public links,
So that I can collaborate and provide controlled access to my content.

**Acceptance Criteria:**

**Given** Story 3.2 web file access with files stored in Nextcloud
**When** I right-click a file/folder and select "Share"
**Then** I can share with internal users by entering their username/email with autocomplete
**And** Internal shares support permission levels: "View only" (read), "Can edit" (read/write), "Can reshare"
**And** I can create public share links for external sharing (generates unique URL)
**And** Public share links have configurable password protection (optional, 256-bit random if enabled)
**And** Public share links have configurable expiration date (default: 90 days auto-expiration, Security Enhancement)
**And** Public share links use 256-bit random tokens minimum (44+ character URL-safe string, Security Enhancement)
**And** I can view list of all active shares (who, what, when created) in Sharing overview
**And** Share notifications sent to recipients via email: "User X shared 'filename' with you"
**And** Shared folders show badge/icon to indicate shared status in file browser
**And** Share permissions enforced: recipients can only perform allowed actions (view vs edit)

---

### Story 3.6: Instant Share Revocation

As a user,
I want to revoke share access and have it take effect immediately,
So that I can quickly remove access when collaboration ends or links are compromised.

**Acceptance Criteria:**

**Given** Story 3.5 secure file sharing with active shares (internal users + public links)
**When** I select an active share and click "Remove access" or "Delete link"
**Then** Share revoked and removed from active shares list within 5 seconds (F2.2★)
**And** Revoked internal user loses access within 30 seconds: next file access attempt returns 403 Forbidden
**And** Revoked public link becomes invalid within 30 seconds: accessing URL returns "Share link no longer exists"
**And** Revocation logged in audit trail: timestamp, revoking user, target user/link, resource path
**And** Revoked users/link recipients receive notification email: "Access to 'filename' has been removed"
**And** Bulk revocation available: select multiple shares and revoke all in single action
**And** Expired shares auto-revoked: public links past expiration date automatically disabled at midnight UTC
**And** Share revocation monitoring: dashboard shows revocation count per user, average time to revocation
**And** Emergency "revoke all my shares" button available with confirmation prompt (2-click safety)
**And** Revoked share cannot be restored: must create new share (prevents accidental re-enabling)

---

### Story 3.7: File Version History

As a user,
I want to access previous versions of modified files and restore old versions,
So that I can recover from accidental changes or deletions.

**Acceptance Criteria:**

**Given** Story 3.2 web file access with files being modified over time
**When** I right-click a file and select "Versions"
**Then** Version history shows all saved versions with: timestamp, file size, user who modified
**And** Retention policy: minimum 10 versions kept OR 30 days of history (F3.2)
**And** I can preview any old version inline (for images, PDFs, text) without downloading
**And** I can download any old version as separate file (e.g., `document_v5.pdf`)
**And** I can restore old version in ≤3 clicks: select version → Restore → confirm (F3.2)
**And** Restoring creates new version (doesn't overwrite current): current becomes previous, old becomes current
**And** Version storage integrated with ZFS snapshots: versions accessible even if Nextcloud DB lost
**And** Large file versions managed: incremental storage (only changed blocks), not full copies
**And** Version list paginated for files with > 50 versions (prevent UI overload)
**And** Version cleanup: versions older than retention policy auto-pruned weekly to free space
**And** Deleted files retain versions for 30 days in trash before permanent deletion

---

### Story 3.8: Sharing Activity Audit Trail

As a platform administrator,
I want to track all sharing activities with 12-month retention,
So that I can investigate access issues and meet compliance requirements.

**Acceptance Criteria:**

**Given** Story 3.5 secure file sharing and Story 3.6 share revocation operational
**When** Any sharing action occurs (create share, modify permissions, revoke, access shared item)
**Then** Event logged to Nextcloud activity log with structured data: timestamp, actor, action type, target resource, recipient
**And** Log retention: 12 months minimum in PostgreSQL database (F2.3)
**And** Activity types logged: share created, share modified, share accessed, share revoked, share expired
**And** Admin can query audit trail via Nextcloud UI: filter by user, date range, action type, resource path
**And** Audit log export available: CSV/JSON format for external analysis or compliance reporting
**And** Log entries immutable: cannot be deleted or modified by users (admin-only emergency purge with 2FA)
**And** High-frequency events aggregated: "User X accessed shared folder 50 times today" instead of 50 entries
**And** Monthly automated report: shares active > 30 days, shares accessed 0 times in 30 days (candidates for review, Security Enhancement)
**And** Audit log forwarded to Loki for centralized logging and long-term archival (beyond 12 months)
**And** Monitoring: alert if audit log size grows > 1 GB/month (potential security event or misconfiguration)

---

### Story 3.9: Sensitive Actions Audit Trail

As a platform administrator,
I want to track all sensitive platform actions with 12-month retention,
So that I have full accountability for security and operational events.

**Acceptance Criteria:**

**Given** Story 1.6 RBAC configured and Story 3.2 Nextcloud operational
**When** Any sensitive action occurs across the platform (auth, config, admin operations)
**Then** Event logged to centralized audit system (Loki) with: timestamp, actor, source IP, action type, result (success/fail), resource
**And** Log retention: 12 months minimum (F2.4)
**And** Sensitive actions logged:
  - Authentication: logins (success/fail), logout, MFA enrollment/use
  - Authorization: role assigned, role revoked, permission changed
  - Admin operations: user created/deleted, config changed, service restart
  - Break-glass access: admin accessing user private data, emergency procedures
  - Session management: session revoked, device trusted/untrusted, step-up MFA triggered
**And** Failed authentication attempts logged separately: alert after 5 consecutive failures from same IP
**And** Break-glass access triggers immediate notification: admin + affected user notified via Ntfy + email
**And** Audit log searchable via Grafana Explore: full-text search, filter by actor/action/result
**And** Compliance report generation: "Show all admin actions in date range" for audits
**And** Audit log integrity: checksums generated daily, tamper detection alerts if checksum mismatch
**And** Off-site audit log backup: forwarded to external syslog server on replica sites for durability

---

### Story 3.10: Nextcloud Security Hardening

As a security administrator,
I want Nextcloud configured with defense-in-depth security controls,
So that the platform resists common web application attacks.

**Acceptance Criteria:**

**Given** Story 3.1 Nextcloud platform deployed and Story 3.5 sharing operational
**When** I apply security hardening configuration via Ansible
**Then** Content Security Policy (CSP) headers enabled: prevent XSS, inline scripts blocked (Security Enhancement)
**And** Upload rate limiting: max 10 files/minute per user, max 1 GB/5min per user (prevent abuse)
**And** File type whitelist enforced: block executable uploads (.exe, .sh, .bat, .app, .dmg, .pkg) to prevent malware distribution
**And** Share link entropy validated: reject share tokens < 256 bits (< 44 characters), force regeneration (Security Enhancement)
**And** Basic DLP rules: block sharing files matching patterns (Security Enhancement):
  - Filename patterns: `password.txt`, `id_rsa`, `*.pem`, `*.key`, `credentials.*`
  - Content patterns: `-----BEGIN PRIVATE KEY-----`, `password=`, `api_key=`
**And** DLP violation logged: alert admin via Ntfy if user attempts to share blocked content
**And** HTTPS-only cookies: `Secure` and `HttpOnly` flags on all session cookies
**And** Brute-force protection: 5 failed logins → account locked 15 minutes (aligned with Story 1.10 MFA protection)
**And** Security headers enforced: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin`
**And** External storage disabled: prevent mounting untrusted SMB/NFS shares or external S3 buckets
**And** Server-side encryption complementary to ZFS: files encrypted at application layer + ZFS layer (defense in depth)
**And** Regular security updates: Ansible playbook checks for Nextcloud security advisories weekly, alerts if update available

---

### Story 3.11: Windows Desktop Sync Client

As a Windows user,
I want to sync a local folder with my cloud storage automatically,
So that my files are always up-to-date across my devices without manual uploads.

**Acceptance Criteria:**

**Given** Story 3.2 web file access operational with files stored in Nextcloud
**When** I install Nextcloud desktop client on Windows and authenticate via Keycloak SSO
**Then** Client prompts to select local sync folder (default: `%USERPROFILE%\Nextcloud`)
**And** Initial sync downloads all cloud files to local folder within 5 minutes for 1 GB of data
**And** File changes detected within 30 seconds: local change → cloud upload < 30s (F3.1★, N5)
**And** Cloud changes detected within 30 seconds: cloud change → local download < 30s
**And** Sync conflicts handled: both versions preserved with filename suffix `_conflict_YYYYMMDD_HHMM`
**And** Selective sync available: users can exclude folders from syncing to save local disk space
**And** Sync status visible: system tray icon shows syncing/up-to-date/error status
**And** Bandwidth throttling configurable: limit upload/download speed to prevent saturating connection
**And** Client auto-updates to latest version with user notification (no forced interruption)
**And** Sync continues in background when app closed (Windows Service / startup task runs at login)
**And** Windows Credential Manager used to securely store authentication tokens (no plaintext credentials)
**And** Virtual Drive mode (VFS) available as optional alternative to full local sync for low-disk-space devices

---

### Story 3.12: Linux Desktop Sync Client

As a Linux user,
I want to sync a local folder with my cloud storage automatically,
So that my files are always up-to-date across my devices without manual uploads.

**Acceptance Criteria:**

**Given** Story 3.2 web file access operational with files stored in Nextcloud
**When** I install Nextcloud desktop client on Linux (AppImage or distro package) and authenticate via Keycloak SSO
**Then** Client prompts to select local sync folder (default: `~/Nextcloud`)
**And** Initial sync downloads all cloud files to local folder within 5 minutes for 1 GB of data
**And** File changes detected within 30 seconds via inotify: local change → cloud upload < 30s (F3.1★, N5)
**And** Cloud changes detected within 30 seconds: cloud change → local download < 30s
**And** Sync conflicts handled: both versions preserved with filename suffix `_conflict_YYYYMMDD_HHMM`
**And** Selective sync available: users can exclude folders from syncing to save local disk space
**And** Sync status visible: system tray icon (GTK/KDE compliant) shows syncing/up-to-date/error status
**And** CLI mode available for headless Linux servers: `nextcloudcmd` with equivalent sync behavior
**And** Bandwidth throttling configurable: limit upload/download speed to prevent saturating connection
**And** Client auto-updates via distro package manager or AppImage self-update with user notification
**And** Sync agent runs as systemd user service (auto-start at session login, restarts on failure)
**And** Credentials stored in system keyring (libsecret / KWallet) — no plaintext credentials on disk

---

### Story 3.13: Android Mobile Sync Client

As an Android user,
I want to access, upload, and auto-sync photos from my Android device,
So that my mobile content is backed up automatically to my private cloud.

**Acceptance Criteria:**

**Given** Story 3.2 web file access operational with Nextcloud platform
**When** I install Nextcloud Android app and authenticate via Keycloak SSO
**Then** I can browse all my cloud files in Android app with UI optimized for mobile (list/grid view)
**And** I can upload photos/videos from Android Gallery app with multi-select (batch upload up to 100 items)
**And** Auto-upload enabled: new photos taken on Android uploaded automatically to designated folder (e.g., `InstantUpload/`)
**And** Auto-upload configurable: WiFi-only or cellular+WiFi, video upload on/off, background sync frequency
**And** Auto-upload respects Android battery optimization: uploads batched using WorkManager to avoid excessive wake-locks
**And** I can download files for offline access with files available when device has no connectivity
**And** File changes sync within 30 seconds when app active and connected (F3.1★, N5)
**And** Share extension enabled: share files from other Android apps directly to Nextcloud via Android share sheet
**And** Biometric unlock available: fingerprint / face recognition for app access (optional security layer)
**And** App respects Android Doze mode and battery saver: auto-upload paused at critical battery level (< 15%)
**And** Notification shown when auto-upload completes or encounters an error (file too large, permission denied)
**And** Storage Access Framework (SAF) used: app requests only necessary permissions, no broad storage access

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

#### Stories

### Story 4.1: Prometheus Metrics Collection

As a platform administrator,
I want to collect metrics from all infrastructure components,
So that I have visibility into system health and can detect issues proactively.

**Acceptance Criteria:**

**Given** Story 1.1 platform foundation deployed across 3 sites
**When** I deploy Prometheus via Docker Compose on hub site with federation for replicas
**Then** Prometheus scrapes metrics every 15 seconds from all exporters:
  - **Node Exporter:** CPU, RAM, disk, network per host (3 sites × 1 host = 3 endpoints)
  - **Docker Exporter:** Container status, resource usage per service (~12 containers/site)
  - **Caddy Exporter:** Request rate, response time, error rate
  - **PostgreSQL Exporter:** DB connections, query time, replication lag (Keycloak + Nextcloud DBs)
  - **Keycloak Exporter:** Active sessions, login rate, token issuance
  - **Nextcloud Exporter:** Active users, storage usage, sync operations
**And** Custom exporters deployed for PrivateCloud-specific metrics:
  - **ZFS Health Exporter:** Pool status, scrub errors, dataset usage, snapshot count
  - **Syncoid Lag Exporter:** Replication lag per dataset, last sync timestamp, bandwidth usage
  - **JWT Blocklist Exporter:** Blocklist size, revocation latency p99
  - **Ransomware Anomaly Exporter:** Replication volume vs baseline, anomaly detection status
**And** Prometheus data retention: 90 days at 15s resolution, 2 years at 5min downsampled resolution
**And** Query performance: p95 query response time < 500ms for typical dashboard queries
**And** Monitoring dashboard shows: scrape health (all targets up), cardinality (series count), disk usage
**And** Prometheus itself monitored: alert if Prometheus down for > 5 minutes

---

### Story 4.2: Grafana Dashboards - Basic Supervision

As a platform administrator,
I want basic health dashboards for all nodes accessible from any site,
So that I have visibility into platform status with <5 minute refresh rate.

**Acceptance Criteria:**

**Given** Story 4.1 Prometheus collecting metrics from all components
**When** I deploy Grafana via Docker Compose and configure dashboards
**Then** Grafana accessible at https://monitoring.privatecloud.family with Keycloak SSO
**And** **Dashboard 1 - Platform Overview (F6.1a★):** 
  - Node status: 3 sites with UP/DOWN badges, last seen timestamp
  - Critical metrics per site: CPU %, RAM %, disk % (ssd-pool, hdd-pool), network throughput
  - Service status: all containers with UP/DOWN badges, restart count
  - Auto-refresh: 5 minutes (F6.1a★)
**And** **Dashboard 2 - Storage Health:**
  - ZFS pool status per site, scrub status, snapshot count, quota usage per user
  - Syncoid replication lag heatmap (sites × datasets), last sync timestamps
  - Storage capacity forecast: days until 80% full based on growth trend
**And** **Dashboard 3 - Authentication & Sessions:**
  - Active sessions count, session distribution (7d/72h/8h device trust levels)
  - Login rate (success/fail), MFA usage rate, revoked tokens count
  - Top users by session count, failed auth attempts by IP
**And** **Dashboard 4 - File Sync & Sharing:**
  - Nextcloud active users, sync operations/sec, bandwidth usage (up/down)
  - Share activity: new shares, revocations, active shares count
  - File operations: uploads, downloads, version restores
**And** Role-based dashboard access: platform_admin sees all, incident_operator sees monitoring only, user role cannot access
**And** Mobile-optimized layout: dashboards readable on iPhone (iOS Story 3.4)
**And** Dashboard export available: JSON format for backup and version control

---

### Story 4.3: Loki Log Aggregation

As a platform administrator,
I want centralized log aggregation from all services,
So that I can troubleshoot issues by querying logs across the entire platform.

**Acceptance Criteria:**

**Given** Story 4.2 Grafana operational with Prometheus data source
**When** I deploy Loki via Docker Compose for log aggregation
**Then** Loki collects logs from all sources via Promtail agents:
  - Docker container logs: stdout/stderr from all services
  - System logs: syslog, kernel logs, auth logs
  - Application logs: Keycloak, Nextcloud, PostgreSQL, Caddy access logs
  - Audit logs: sensitive actions, sharing activity (from Stories 3.8, 3.9)
**And** Log retention: 30 days full resolution, 90 days index-only (queryable metadata)
**And** Logs queryable via Grafana Explore: LogQL syntax with filters (service, host, level, user)
**And** Common queries saved as templates: "Show all errors in last hour", "User X activity today", "Failed logins"
**And** Log streaming available: real-time tail for active troubleshooting
**And** Structured logging enforced: JSON format with timestamp, service, level, message, context fields
**And** High-volume log throttling: rate limit to 100 log lines/sec per container (prevent disk exhaustion)
**And** Archive to cold storage: logs > 90 days compressed and moved to hdd-pool (queryable via restore)
**And** Monitoring: alert if Loki ingest rate > 1000 lines/sec (potential log storm or attack)

---

### Story 4.4: Ntfy Critical Alerts

As a platform administrator,
I want instant push notifications for critical platform issues,
So that I'm alerted immediately on my mobile device when intervention is required.

**Acceptance Criteria:**

**Given** Story 4.1 Prometheus collecting metrics and Story 4.3 Loki aggregating logs
**When** A critical threshold is breached or error condition detected
**Then** Ntfy push notification sent to admin mobile device within 2 minutes (Phase 1 MVP)
**And** Critical alerts defined for Phase 1 MVP (max 5 alert rules to prevent fatigue):
  1. **Platform Down:** Any site unreachable for > 5 minutes
  2. **Storage Critical:** Any pool > 90% full
  3. **Replication Failure:** Syncoid lag > 4 hours for hot data
  4. **Authentication Failure:** Keycloak down or login success rate < 50%
  5. **Ransomware Detection:** Replication volume > 2× baseline (Story 2.7)
**And** Ntfy self-hosted: deployed as Docker container on hub site with WireGuard access
**And** Alert format: `[CRITICAL] {title}: {description} - Site: {site} - Time: {timestamp}`
**And** Alert deduplication: same alert not sent more than once per 15 minutes (prevent spam)
**And** Alert acknowledgment: admin can ACK via Ntfy mobile app (optional, tracking only)
**And** Dead man's switch integration: daily heartbeat Ntfy sent at 09:00 UTC; external monitor triggers SMS if absent 48h (Security Enhancement)
**And** Test alert command: admin can trigger test Ntfy to verify end-to-end delivery
**And** Monitoring: alert if Ntfy container down for > 10 minutes (alert about alerting system)
**And** Fallback: if Ntfy down, fallback to email for critical alerts (requires Alertmanager Phase 1 complete, Story 4.5)

---

### Story 4.5: Alertmanager Full Stack

As a platform administrator,
I want comprehensive alerting with email notifications and linked runbooks,
So that I receive actionable alerts for all important conditions across the platform.

**Acceptance Criteria:**

**Given** Story 4.4 Ntfy critical alerts operational for Phase 1 MVP
**When** I deploy Alertmanager and configure full alert rules for Phase 1 complete
**Then** Alertmanager receives alerts from Prometheus and routes based on severity and category
**And** Alert routing configured:
  - **Critical:** Ntfy push + email to platform_admin within 2 minutes (F6.1b)
  - **Warning:** Email only to platform_admin, batched hourly digest
  - **Info:** Logged only, no notification (visible in Grafana)
**And** Alert prioritization enforced: max 5 critical alerts/day; excess auto-degraded to warning (Security Enhancement)
**And** Email alerting configured: SMTP relay via authenticated host, TLS 1.2+, SPF/DKIM configured
**And** Alert rule expansion beyond Phase 1 MVP (total ~25 rules covering all subsystems):
  - Storage: Pool > 80% (warning), > 90% (critical), scrub errors detected
  - Replication: Lag > 2h (warning), > 4h (critical), consecutive failures
  - Services: Container restarted > 3 times/hour, healthcheck failing
  - Authentication: MFA lockout rate spike, session revocation lag > 10s
  - Performance: API response time p95 > 5s, sync lag > 60s
  - Security: DLP violations, brute-force attempts, anomalous login patterns
  - Certificates: Expiry in 30 days (warning), 7 days (critical)
**And** Each alert linked to runbook documentation: URL in alert message → wiki/docs (N4)
**And** Runbooks document: symptom, impact, diagnosis steps, resolution steps, escalation path
**And** Alert silencing available: admin can silence specific alerts for maintenance windows (1h, 4h, 24h, custom)
**And** Alert history queryable: all fired alerts with timestamps, duration, ACK status
**And** Monitoring dashboard: alerts fired/resolved, MTTA (mean time to acknowledge), MTTR (mean time to resolve)

---

### Story 4.6: Remote Service Management

As a platform administrator,
I want to perform maintenance operations remotely from any connected site,
So that I can restart services, apply updates, retrieve logs, and diagnose issues without physical access.

**Acceptance Criteria:**

**Given** Story 1.1 Ansible automation and Story 4.2 monitoring dashboards operational
**When** I need to perform maintenance on any site from remote location
**Then** I can execute Ansible playbooks for common operations (F6.2):
  - **Restart service:** `ansible-playbook restart-service.yml -e service=nextcloud -e site=replica1`
  - **Apply updates:** `ansible-playbook update-packages.yml -e site=hub` (OS packages + Docker images)
  - **Retrieve logs:** `ansible-playbook fetch-logs.yml -e service=keycloak -e hours=24` → saves to local `/tmp/logs/`
  - **Diagnostics:** `ansible-playbook diagnostics.yml -e site=replica2` → health checks, disk space, network connectivity
**And** Rollback capability: updates create ZFS snapshot before execution (F6.2)
  - Rollback command: `ansible-playbook rollback.yml -e service=nextcloud -e snapshot=pre-update-20260228`
  - Auto-rollback if healthcheck fails post-update (configurable threshold: 3 consecutive failures)
**And** Operations logged in audit trail: timestamp, admin actor, operation, target site/service, result
**And** Dry-run mode available: `--check` flag simulates operation without applying changes (Security Enhancement)
**And** Pre-flight validation: playbook validates preconditions before execution (e.g., sufficient disk space for update)
**And** Progress reporting: long-running operations (updates) show progress via Ansible callbacks
**And** Concurrent operations limited: max 1 maintenance playbook per site to prevent conflicts
**And** Emergency operations playbook: combines restart + log fetch + diagnostics for incident response
**And** Operations accessible via Grafana UI: button in dashboard triggers Ansible via webhook (Phase 2 enhancement)
**And** All playbooks in Git version control with changelog documenting modifications

---

### Story 4.7: SSH Bastion with Audit Trail

As a platform administrator,
I want a dedicated SSH jump host with full session logging,
So that all remote access is audited and secured with mandatory 2FA.

**Acceptance Criteria:**

**Given** Story 1.2 WireGuard VPN operational between sites
**When** I need SSH access to any platform host for advanced troubleshooting
**Then** SSH access requires connection through dedicated bastion host (hub site: 10.0.0.1)
**And** Bastion authentication: SSH key + 2FA (TOTP via PAM module) required for every connection (Security Enhancement)
**And** Users configured: only platform_admin role accounts permitted bastion access
**And** SSH session logging: all commands, stdin/stdout recorded to audit log with timestamps
**And** Session recordings stored: `/var/log/ssh-sessions/{username}_{timestamp}.log` retained 12 months
**And** Direct SSH to other hosts blocked: nftables rules enforce SSH only from bastion IP
**And** Bastion hardening: fail2ban (5 failed attempts → 1h ban), rate limiting (10 connections/hour per user)
**And** Monitoring: bastion connection attempts logged, alert if > 20 failed attempts/hour
**And** Bastion access review: monthly report of SSH sessions (who, when, duration, target host)
**And** Emergency break-glass: local console access available at each site if bastion down (documented procedure)
**And** Bastion itself monitored: alert if bastion host down for > 10 minutes

---

### Story 4.8: Incident Confinement Procedures

As a platform administrator,
I want documented procedures to confine incidents within 60 seconds,
So that unaffected accounts retain service during security or operational incidents.

**Acceptance Criteria:**

**Given** Story 1.8 instant session revocation and Story 4.4 alerting operational
**When** An incident is detected (security breach, service degradation, data corruption)
**Then** Automated confinement procedures available via Ansible playbooks (N3):
  - **User Quarantine:** Revoke all sessions + disable account + block IP within 30 seconds
  - **Site Quarantine:** Block WireGuard tunnel to affected site within 45 seconds
  - **Service Quarantine:** Stop service container + backup logs + preserve evidence within 60 seconds
  - **Dataset Quarantine:** Mount ZFS dataset read-only within 20 seconds
**And** Manual confinement UI in Grafana: "Incident Response" dashboard with buttons:
  - "Quarantine User [username]" → confirms + executes playbook
  - "Isolate Site [site]" → confirms + executes playbook
  - "Stop Service [service]" → confirms + executes playbook + rollback option
**And** Confinement logged in audit trail: timestamp, incident ID, actor, action, target, justification
**And** Read availability maintained: unaffected users retain read access ≥95% during incident (N3)
  - Verified via monitoring: active sessions, successful read operations, page load time <5s
**And** Write operations queued: affected operations queued with delay ≤15 min, processed post-recovery (N3)
**And** Confinement status visible: banner in all UIs "Incident in progress, limited functionality"
**And** Automated recovery testing: monthly drill simulating incident + confinement + recovery (measures actual RTO)
**And** Playbook validation: dry-run mode available, must pass validation before production use
**And** Recovery procedures documented: steps to lift quarantine, verify integrity, restore normal operations

---

### Story 4.9: Formal Incident Response Plan

As a platform administrator,
I want a documented IRP with defined roles and escalation paths,
So that incidents are handled consistently with clear decision authority.

**Acceptance Criteria:**

**Given** Story 4.8 confinement procedures operational and tested
**When** An incident occurs requiring coordinated response
**Then** IRP document defines incident lifecycle: Detection → Triage → Confinement → Eradication → Recovery → Lessons Learned
**And** Incident severity levels defined (Security Enhancement):
  - **SEV-1 (Critical):** Platform down, data breach, ransomware → immediate response
  - **SEV-2 (High):** Service degraded, potential breach, failed DR test → 4h response
  - **SEV-3 (Medium):** Performance issues, non-critical service down → 24h response
  - **SEV-4 (Low):** Minor bugs, feature requests → best effort
**And** Incident roles assigned explicitly:
  - **Incident Commander:** Overall authority, decision maker, communications (default: admin with most experience)
  - **Technical Lead:** Executes technical remediation, coordinates with IC (default: platform_admin on-call)
  - **Communications Lead:** Notifies stakeholders, documents timeline (default: secondary platform_admin)
**And** Escalation paths documented: who to notify at each severity level, when to escalate
**And** Communication templates: status update email, incident closed email, lessons learned report format
**And** Post-incident review mandatory for SEV-1/SEV-2: within 7 days, documents root cause, corrective actions, timeline
**And** Incident tracking: ticket system or spreadsheet documents all incidents (ID, severity, start/end, RCA, actions)
**And** IRP accessible to all platform_admin and incident_operator roles in wiki/docs
**And** Annual IRP review: update based on lessons learned, new services, staff changes
**And** Tabletop exercises: quarterly simulation of SEV-1 scenario, team walks through IRP steps (no actual execution)

---

### Story 4.10: Simplified Host Interface

As a non-technical host,
I want a simple interface to check my site's health and perform guided reboots,
So that I can assist with basic troubleshooting without technical knowledge.

**Acceptance Criteria:**

**Given** Story 4.2 monitoring dashboards collecting site health metrics
**When** I access the host interface at https://host.privatecloud.family on local site network
**Then** Interface shows exactly 3 indicators with traffic light colors (F6.3):
  - **Power:** Green (all services up), Yellow (1-2 services down), Red (3+ services down or host unreachable)
  - **Storage:** Green (<80% full), Yellow (80-90%), Red (>90%)
  - **Network:** Green (all sites reachable), Yellow (1 site unreachable), Red (2+ sites unreachable)
**And** Interface shows exactly 3 buttons (F6.3):
  - **"Test Connectivity":** Pings hub + replicas, shows results in <10 seconds
  - **"View Recent Alerts":** Shows last 5 alerts in plain language (no technical jargon)
  - **"Guided Reboot":** Step-by-step wizard for safe hardware power cycle
**And** Guided reboot procedure (F6.3):
  1. Confirm: "Are you sure? Platform will be unavailable for 5 minutes" → checkbox + button
  2. Countdown: 30 second countdown with "Cancel" option
  3. Shutdown services: displays "Shutting down services safely..." with progress bar
  4. Instruction: "Wait for all lights on server to turn off (30-60 seconds)"
  5. Instruction: "Press physical power button once to restart"
  6. Monitor: "Waiting for services to come back online..." polls until up or 5 min timeout
  7. Result: "Reboot successful, all services online" OR "Reboot incomplete, please contact admin"
**And** Reboot procedure completes in <5 minutes typical case (F6.3)
**And** Zero data loss risk: all services gracefully stopped, ZFS transactions flushed, containers stopped cleanly
**And** Authentication: simple PIN code (4-6 digits) known to hosts, not full SSO (too complex for non-technical)
**And** Host actions logged in audit trail: timestamp, host site, action, result
**And** Interface mobile-friendly: usable on host's personal smartphone

---

### Story 4.11: Traceable Intervention Requests

As a platform administrator,
I want to send intervention requests to non-technical hosts with delivery confirmation,
So that I can delegate physical tasks with full traceability and <2 minute notification.

**Acceptance Criteria:**

**Given** Story 4.10 simplified host interface operational at each site
**When** I need physical intervention at a remote site (e.g., check hardware, press reset button)
**Then** I can create intervention request via Grafana admin panel or Ansible command (F6.4):
  - Select site, enter request description, set urgency (routine/urgent/emergency)
  - Example: "Site: replica1, Request: Check if power LED blinking on server, Urgency: urgent"
**And** Request delivered to host via multiple channels simultaneously:
  - In-app notification: banner in host interface (checked when host next accesses)
  - SMS notification: text message to host's registered phone number
  - Email notification: email to host's registered address
**And** Delivery confirmed: notification marked "delivered" when at least one channel confirms receipt
**And** Notification received <2 minutes of sending: verified via delivery timestamps (F6.4)
**And** Host can respond via host interface:
  - View request details: description, urgency, timestamp
  - Update status: "Acknowledged", "In Progress", "Completed", "Cannot Complete"
  - Add notes: free text describing what they did or issues encountered
**And** Admin sees host response in real-time: Grafana dashboard updates with status changes
**And** All intervention requests journalized (F6.4):
  - Stored in database: request ID, site, description, urgency, created timestamp, delivered timestamp, acknowledged timestamp, completed timestamp, outcome, notes
  - Retention: 12 months minimum, exportable to CSV for reporting
**And** Escalation available: if no host response within 1 hour for "urgent", alert secondary contact (SMS + email)
**And** Monthly report: intervention requests per site, average response time, completion rate
**And** Test notification: admin can send test request to verify end-to-end delivery and host response workflow

---

### Story 4.12: Out-of-Band Monitoring & Dead Man's Switch

As a platform administrator,
I want external monitoring that detects total platform outages,
So that I'm alerted even when the entire platform infrastructure is down.

**Acceptance Criteria:**

**Given** Story 4.4 Ntfy critical alerts operational but requires platform to be up
**When** Platform experiences total outage (all sites down, hub unreachable, network failure)
**Then** Uptime Kuma deployed on external VPS (outside platform infrastructure, Phase 2):
  - Monitors external endpoints: `https://files.privatecloud.family`, `https://auth.privatecloud.family`, `https://monitoring.privatecloud.family`
  - Check frequency: every 60 seconds
  - Failure threshold: 3 consecutive failures over 3 minutes before alerting
**And** Uptime Kuma alerting via multiple out-of-band channels (Security Enhancement):
  - SMS notification: via Twilio/similar to admin mobile (bypasses platform infrastructure)
  - Email notification: via external Gmail/Outlook (not platform email relay)
  - Status page: public status page showing uptime history and current incidents
**And** Dead Man's Switch implemented (Security Enhancement):
  - Daily heartbeat cron job on hub: sends "alive" signal to external monitor at 09:00 UTC
  - External monitor (Uptime Kuma or separate cron service) tracks last heartbeat timestamp
  - If no heartbeat received for 48 hours: trigger SMS alert to admin
  - Alert message: "Platform heartbeat missing for 48h, please check hub site immediately"
**And** Historic uptime tracking: 99.9% uptime target, displayed in monthly dashboard
**And** Incident correlation: external monitor compares with internal alerts to detect split-brain scenarios
**And** Test dead man's switch: admin can manually skip heartbeat to verify SMS delivery (quarterly test)
**And** Fallback escalation: if admin doesn't respond to SMS within 24h, escalate to secondary contact
**And** External monitor credentials secured: access keys stored in password manager, rotated quarterly
**And** Cost optimization: external VPS < $5/month, SMS credits ≤100 SMS/year budget

---

### Story 4.13: Emergency Platform Secret Rotation Playbook

As a platform administrator,
I want a documented and tested procedure to rotate all platform secrets on an emergency basis,
So that a suspected or confirmed credential compromise can be fully remediated within a defined time window.

**Acceptance Criteria:**

**Given** Story 4.7 SSH Bastion access operational, Story 4.9 Formal IRP available, and Story 2.8 ZFS Encryption Key Rotation completed
**When** A secret compromise is suspected or confirmed (breach alert, leaked credentials, departing admin, failed integrity check)
**Then** Emergency Secret Rotation Playbook document exists in the platform wiki/docs, version-controlled in git, accessible to all `platform_admin` role members

**Secrets inventory covered by the playbook:**
- Ansible Vault master password (encrypts all secret files in the IaC repository)
- Keycloak admin credentials, OIDC client secrets, realm signing keys (JWT RS256 keypair)
- PostgreSQL superuser and per-service passwords (`nextcloud_user`, `keycloak_user`, `grafana_user`)
- WireGuard private keys (hub + all spoke nodes)
- SSH host keys and admin SSH keypairs (bastion + all nodes)
- Caddy API token and ACME account key
- ZFS dataset encryption passphrases (aligned with Story 2.8 key rotation)
- Prometheus/Grafana/Loki admin credentials and ingestion tokens
- Ntfy topic tokens and access keys
- Nextcloud app passwords and background job API tokens
- External monitor (Uptime Kuma) access keys and Twilio SMS credentials

**Rotation tiers defined by impact and urgency (Security Enhancement):**
- **Tier 1 — Critical (< 2h):** Ansible vault password, Keycloak admin + JWT signing keys, SSH bastion admin keypair
- **Tier 2 — High (< 8h):** PostgreSQL all passwords, WireGuard keys, per-service OIDC secrets
- **Tier 3 — Standard (< 24h):** Monitoring credentials, Nextcloud app tokens, external monitor keys, ACME account key

**And** For each secret, the playbook documents:
  1. **Location:** Where the secret is currently stored (Ansible vault file path, Keycloak UI path, DB query, etc.)
  2. **Rotation command/steps:** Exact CLI commands or UI navigation steps with expected output
  3. **Dependent services to restart:** Which Docker containers / systemd services must be reloaded after rotation
  4. **Verification step:** How to confirm the new secret is active and services are healthy (smoke test command or URL check)
  5. **Estimated duration:** Per-secret time estimate for planning the rotation window

**And** Rotation sequencing enforced to prevent cascading failures:
  - Ansible vault password rotated **first** (all other secrets subsequently re-encrypted with new vault password)
  - Database passwords rotated **before** restarting dependent services (Nextcloud, Keycloak)
  - WireGuard keys rotated site-by-site with connectivity verified at each step before proceeding

**And** Ansible automation available for all Tier 1 and Tier 2 rotations: `ansible-playbook rotate-secrets.yml --tags <tier>` with `--check` dry-run mode mandatory before execution (Security Enhancement)
**And** New secrets generated exclusively via `openssl rand -base64 48` (minimum 256-bit entropy) — no human-chosen secrets
**And** Post-rotation verification playbook: `ansible-playbook verify-platform.yml` runs full health check across all services and reports pass/fail per component
**And** Rotation event logged to audit trail (Story 3.9): timestamp, actor, secrets rotated (by name, not value), trigger reason (scheduled / emergency / compromise)
**And** Completed rotation triggers notification to all `platform_admin` members via Ntfy: "Secret rotation completed — verify access on your devices"
**And** Playbook tested annually (or after any real emergency rotation): dry-run simulation with test vault confirms all steps execute without error
**And** Compromised-secret post-mortem: if rotation triggered by confirmed breach, linked SEV-1 incident in tracker with root cause analysis (aligns with Story 4.9 IRP)
**And** Old secrets invalidated and not recoverable: Ansible vault re-key removes access to previous vault password; Keycloak previous signing keys deleted after 24h grace period for in-flight tokens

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

#### Stories

### Story 5.1: Photo Library Organization

As a user,
I want my photos automatically organized by date, location, and EXIF metadata,
So that I can browse my library chronologically or by location without manual tagging.

**Acceptance Criteria:**

**Given** Story 3.1 Nextcloud platform operational with user files stored
**When** I upload photos to Nextcloud and enable Photos app
**Then** Photos app extracts EXIF metadata from all image files: date taken, location (GPS), camera model, focal length, ISO, aperture
**And** Photos organized in timeline view: chronological grid grouped by date (year → month → day)
**And** Timeline navigation: year selector, month selector, day selector with photo count per period
**And** Location view available: photos grouped by GPS coordinates with map preview
**And** Camera info displayed: clicking photo shows full EXIF data (camera model, settings, date/time, location)
**And** Gallery load time <5 seconds for 100 photos (F4.1): thumbnail generation optimized, lazy loading
**And** Background processing: EXIF extraction runs in background without blocking user uploads (Nextcloud cron jobs)
**And** Missing metadata handled gracefully: photos without GPS → "No location", photos without date → sorted by upload date
**And** Duplicate detection: photos with identical checksum flagged as potential duplicates
**And** Search by metadata: filter photos by date range, camera model, location radius

---

### Story 5.2: Local Facial Recognition Engine

As a user,
I want facial recognition to run entirely on my own infrastructure,
So that my biometric data never leaves my control or reaches third-party cloud services.

**Acceptance Criteria:**

**Given** Story 5.1 photo library with EXIF metadata extracted
**When** I opt-in to facial recognition feature via explicit consent checkbox
**Then** Facial recognition model deployed locally: dlib_face_recognition_resnet_model_v1 or equivalent open-source model
**And** Model checksum verified at every service startup: alert if checksum mismatch (prevents model poisoning, Security Enhancement)
**And** Face detection runs on uploaded photos: bounding boxes around detected faces
**And** Face embedding generation: 128-dimensional vector per face using local model (no external API calls)
**And** Processing runs entirely on hub site: no data transmitted to external services (F4.2)
**And** Processing queue: up to 100 photos processed per batch, background job without blocking user
**And** Processing speed: ~2 seconds per photo on typical hardware (65W TDP constraint)
**And** Biometric data stored in isolated ZFS dataset: `ssd-pool/biometric/{username}` with strict ACLs (Security Enhancement)
**And** Per-user biometric encryption: facial vectors encrypted with key derived from user password (application-level, Security Enhancement)
**And** Network verification: tcpdump confirms zero external traffic during face processing (100% local)
**And** Opt-out available: user can disable feature, triggers automated purge of all biometric data <1 hour (Security Enhancement)

---

### Story 5.3: Face Clustering & Search

As a user,
I want to search my photos by recognized faces with ≥90% accuracy,
So that I can find all photos of a person without manual tagging.

**Acceptance Criteria:**

**Given** Story 5.2 facial recognition engine processing photos with face embeddings
**When** I access the "People" section of Photos app
**Then** Faces clustered automatically: similar face embeddings grouped using DBSCAN or hierarchical clustering
**And** Cluster precision ≥90% for identifiable faces (F4.2): verified on test dataset with ground truth
**And** Each cluster displayed as thumbnail grid with representative face selected automatically
**And** I can name clusters: click cluster → enter name (e.g., "Alice", "Bob") → save
**And** Named clusters appear in "People" list: alphabetically sorted with photo count per person
**And** Search by person: click person → all photos containing that person displayed (deduplicated)
**And** Search performance: results appear <2 seconds for library with 10,000 photos
**And** Similarity threshold configurable: slider to adjust clustering strictness (higher = stricter grouping, fewer false positives)
**And** Unknown faces collected: cluster of unrecognized or low-confidence faces for later review
**And** Face thumbnail generation: cropped face image extracted and cached for fast browsing
**And** Privacy indicator: "Face data stored locally, never shared" banner visible on People page

---

### Story 5.4: Album Management

As a user,
I want to create and organize albums for specific events or themes,
So that I can group related photos beyond automatic organization.

**Acceptance Criteria:**

**Given** Story 5.1 photo library organized by date and location
**When** I want to curate a collection of photos for an event (e.g., "Summer Vacation 2025")
**Then** I can create new album in ≤3 clicks: Photos app → Albums → Create Album → enter name (F4.3)
**And** I can add photos to album: select photos (multi-select) → Add to Album → choose album
**And** I can remove photos from album: album view → select photos → Remove from Album (does not delete original)
**And** Albums listed in Albums view: thumbnail mosaic preview, album name, photo count, creation date
**And** Album sharing: albums can be shared with other users using Story 3.5 sharing mechanisms
**And** Album permissions: owner can edit, viewers can only browse
**And** Album metadata editable: rename album, add description, set cover photo (manual selection)
**And** Albums independent of file structure: same photo can be in multiple albums (virtual collections)
**And** Album creation performance: album created and first photos added <5 seconds
**And** Smart albums (optional Phase 3 enhancement): auto-populated based on criteria (e.g., "All photos from 2025")

---

### Story 5.5: Manual Face Correction

As a user,
I want to correct face clustering errors with minimal effort,
So that I can refine recognition accuracy when automatic clustering makes mistakes.

**Acceptance Criteria:**

**Given** Story 5.3 face clustering operational with named people
**When** I notice a face incorrectly clustered (wrong person or unrecognized)
**Then** I can correct misidentified face in ≤2 clicks per photo (F4.3):
  - Click 1: Select misidentified face thumbnail in cluster
  - Click 2: Choose correct person from dropdown → face moved to correct cluster
**And** I can merge clusters: select 2+ clusters representing same person → Merge → combined into single cluster
**And** I can split clusters: cluster with mixed faces → select faces to separate → Create New Person
**And** Corrections propagate: manual corrections improve future automatic clustering (ML retraining optional)
**And** Bulk corrections available: select multiple faces → assign to person in single operation
**And** Undo available: correction history tracked, "Undo last correction" for accidental changes
**And** Correction feedback: "X faces moved to Person Y" confirmation toast notification
**And** Orphaned faces: faces removed from all people become "Unknown" until reassigned
**And** Correction performance: face reassignment completes <3 seconds
**And** Correction logging: major corrections (merge/split) logged in activity stream for reference

---

### Story 5.6: Biometric Data Protection

As a security administrator,
I want comprehensive GDPR compliance for biometric data processing,
So that the platform meets legal requirements and protects user privacy.

**Acceptance Criteria:**

**Given** Story 5.2 facial recognition with biometric data stored locally
**When** Facial recognition feature is enabled for any user
**Then** GDPR Article 35 DPIA (Data Protection Impact Assessment) completed and documented (Security Enhancement):
  - Risk assessment: necessity, proportionality, risks to rights/freedoms
  - Mitigation measures: encryption, access controls, deletion procedures
  - Retention policy: biometric data deleted immediately upon opt-out or account deletion
  - DPIA document available in project docs for regulatory review
**And** Explicit opt-in consent required: checkbox "I consent to local facial recognition processing" before feature enabled
**And** Consent withdrawal: user can revoke consent at any time → triggers automated purge <1 hour (Security Enhancement)
**And** Data deletion verification: deletion confirmed via ZFS dataset destruction and database purge
**And** No cross-service access: facial embeddings isolated via ZFS ACLs, blocked from Nextcloud files, monitoring, etc. (Security Enhancement)
**And** Access controls enforced: only photo service UID can read biometric dataset, verified via `ls -la` permissions
**And** Encryption at rest: biometric data encrypted twice (per-user application-layer + ZFS pool encryption)
**And** Right to erasure: user can request complete deletion via UI → all facial data purged within 4 hours
**And** No third-party transfer: facial data never transmitted externally, monitored via network auditing
**And** Transparency documentation: "Privacy Policy - Facial Recognition" document explains processing, storage, rights
**And** Audit logging: access to biometric dataset logged with timestamp, accessing process, purpose

---

### Epic 6: Geographic Media Exploration

Les utilisateurs peuvent explorer leurs médias géolocalisés sur une carte interactive auto-hébergée avec navigation fluide, clusters de marqueurs et affichage rapide des médias associés.

**User Outcome:** Users can visualize all their geotagged media on an interactive self-hosted map, navigate with zoom/pan, click on location markers to view associated photos/videos, and browse nearby media via carousel.

**FRs Covered:** F5.1, F5.2

**Technical Components:** Self-hosted OpenStreetMap tile server, interactive map UI (Leaflet or equivalent), media geolocation extraction from EXIF, marker clustering, media preview and navigation, integration with Nextcloud media library.

**Phase:** 3

**NFRs Addressed:** N5 (Performance: map load <5s, media display <3s)

#### Stories

### Story 6.1: OpenStreetMap Tile Server

As a platform administrator,
I want to self-host map tiles for complete data sovereignty,
So that no external services track user map browsing behavior.

**Acceptance Criteria:**

**Given** Story 1.1 platform foundation with Docker Compose infrastructure
**When** I deploy OpenStreetMap tile server via Ansible playbook
**Then** Tile server deployed using openstreetmap-tile-server Docker image or equivalent
**And** Tile database pre-seeded with regional extract (e.g., Europe) to reduce download time
**And** Tile generation on-demand: tiles rendered when first requested, cached for subsequent requests
**And** Tile cache storage: tiles stored on ssd-pool for fast access (hot data)
**And** Tile server accessible: https://maps.privatecloud.family with reverse proxy via Caddy
**And** Tile serving performance: typical tile loaded in <500ms from cache, <3s for first render
**And** Cache eviction policy: LRU (least recently used) when cache exceeds 50 GB
**And** Zero external dependencies: no requests to OpenStreetMap.org servers after initial data import
**And** Tile updates: monthly update playbook downloads new OSM data and regenerates tiles
**And** Monitoring: tile server response time, cache hit rate, disk usage tracked in Grafana

---

### Story 6.2: Interactive Map Interface

As a user,
I want to interact with a map showing my media locations,
So that I can explore where my photos and videos were taken geographically.

**Acceptance Criteria:**

**Given** Story 6.1 self-hosted tile server operational
**When** I access the "Map" view in Photos app
**Then** Interactive map displayed using Leaflet.js or equivalent open-source library
**And** Map loads in <5 seconds initial load (F5.1): tiles cached, optimized asset loading
**And** Map controls available: zoom in/out, pan, reset view, full-screen mode
**And** Map navigation smooth: 60 FPS panning and zooming on typical hardware
**And** Tile source configured: points to https://maps.privatecloud.family (Story 6.1)
**And** Zoom levels: 1 (world) to 18 (street-level detail)
**And** Map centered on user's media: initial view shows bounding box of all geotagged media
**And** No external map requests: verified via browser DevTools Network tab (all tiles from local server)
**And** Mobile-optimized: touch gestures (pinch-zoom, swipe-pan) work on iOS (Story 3.4)
**And** Map credits: "Map data © OpenStreetMap contributors" attribution displayed per ODbL license

---

### Story 6.3: Media Geolocation Extraction

As a platform administrator,
I want GPS coordinates extracted from media EXIF data,
So that photos and videos can be displayed on the map.

**Acceptance Criteria:**

**Given** Story 5.1 EXIF extraction operational and Story 6.2 map interface deployed
**When** Photos with GPS EXIF tags are uploaded or already stored
**Then** GPS coordinates extracted: latitude, longitude, altitude (if available)
**And** Coordinate validation: reject invalid coordinates (lat > 90, lon > 180, etc.)
**And** Geocoding optional: reverse geocode coordinates to place names (e.g., "Paris, France") using local Nominatim instance
**And** Media index created: database table mapping media_id → latitude, longitude, timestamp
**And** Index performance: query all media in viewport < 500ms for 10,000 geotagged photos
**And** Background processing: geolocation extraction runs in background during EXIF processing (Story 5.1)
**And** Geotagged media count: dashboard shows "X photos with location / Y total photos"
**And** Privacy consideration: GPS coordinates visible only to photo owner, not shared by default

---

### Story 6.4: Media Marker Display & Click Navigation

As a user,
I want to see markers on the map for my geotagged media and click them to view photos,
So that I can navigate from location to media in 1 click.

**Acceptance Criteria:**

**Given** Story 6.3 media geolocation extraction populating media index
**When** Map is displayed in Map view
**Then** Markers displayed for all geotagged media: pins/icons at GPS coordinates
**And** Marker clustering enabled: nearby markers grouped into clusters with count badge (prevents overcrowding)
**And** Cluster zoom: clicking cluster zooms map to show individual markers within cluster
**And** Marker icon customization: photo thumbnail as marker icon (optional) or default pin
**And** Marker click navigation: clicking marker displays media preview popup (F5.2)
**And** Preview popup shows: thumbnail image, date taken, location name (if geocoded), "View Full" button
**And** Full view navigation: clicking "View Full" opens media in lightbox with <3 seconds load time (F5.2, N5)
**And** Lightbox navigation: prev/next buttons to browse media at same or nearby locations
**And** Marker performance: 1000 markers render in <2 seconds, smooth pan/zoom maintained
**And** Marker filtering: filter by date range, person (if face tagged), album
**And** Map to media in 1 click verified: click marker → media displays (F5.2)

---

### Story 6.5: Media Carousel & Nearby Browsing

As a user,
I want to browse media at a location and explore nearby media,
So that I can discover photos taken in the same area during different visits.

**Acceptance Criteria:**

**Given** Story 6.4 media markers with click navigation operational
**When** I click a marker or cluster showing multiple media at a location
**Then** Carousel view displays: horizontal scrollable thumbnails of all media at that location
**And** Carousel sorted: chronologically by date taken (oldest to newest or newest to oldest, user selectable)
**And** Carousel navigation: swipe left/right (mobile) or arrow keys (desktop) to browse
**And** Current media highlighted: active thumbnail has border/highlight to indicate current selection
**And** Thumbnail tap: tapping carousel thumbnail shows full media in lightbox
**And** Nearby media discovery: "Show nearby" button in carousel displays media within 100m radius
**And** Radius adjustable: slider to change nearby radius (50m, 100m, 500m, 1km)
**And** Nearby media clustered: color-coded markers show which media are in nearby radius
**And** Carousel performance: loads 20 thumbnails in <2 seconds, lazy loads more as user scrolls
**And** Carousel responsiveness: smooth scrolling 60 FPS on mobile devices
**And** Carousel metadata: media count and date range displayed ("15 photos, Aug 2025")
**And** Return to map: "Close" button exits carousel and returns to map view with markers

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
