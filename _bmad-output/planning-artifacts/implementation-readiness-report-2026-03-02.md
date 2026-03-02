---
stepsCompleted: ["step-01-document-discovery", "step-02-prd-analysis", "step-03-epic-coverage-validation", "step-04-ux-alignment", "step-05-epic-quality-review", "step-06-final-assessment"]
documentsInventoried:
  prd: "_bmad-output/planning-artifacts/prd-prefilled-privatecloud.md"
  architecture: "_bmad-output/planning-artifacts/architecture.md"
  epics: "_bmad-output/planning-artifacts/epics.md"
  ux: null
---

# Implementation Readiness Assessment Report

**Date:** 2026-03-02
**Project:** PrivateCloud

---

## PRD Analysis

### Functional Requirements

**Phase 1 — MVP Day 1 (★)**

| ID | Requirement |
|---|---|
| F1.1 ★ | Users can authenticate via a centralized identity service supporting SSO across all platform services. Single authentication grants access to all services without re-auth during the session. |
| F1.2 ★ | MFA required for every initial login. Session renewal on trusted device does not require MFA, except for sensitive (step-up) operations. 100% of active accounts must have MFA enabled; login without MFA impossible. |
| F1.4 ★ | Differentiated session policies by device type and trust level: trusted device (7 days, auto-renewed), known browser (72h), unknown device (8h, mandatory MFA). Step-up MFA for sensitive operations (role changes, break glass, session revocation, share modification). Trusted device limit: 5 per user. |
| F2.1 ★ | Each user has a private space inaccessible to others by default, including admins in normal operation. Admin R/W access requires audited, reversible "break glass" mechanism. |
| F2.2 ★ | Users can share files/folders with other users, define read or read/write rights, and revoke access at any time. Sharing ≤ 3 clicks; revocation < 30 seconds. |
| F3.1 ★ | Users can sync files from web, desktop (macOS), and mobile (iOS) clients (MVP Day 1). Windows/Linux/Android added in Phase 1 complete. Sync: <30s same-site, <2min cross-site (files <10 MB). |
| F3.3 ★ | Platform provides minimum 12 TB usable storage (2 TB/user). |
| F6.1a ★ | Admins can monitor basic health of all nodes from any site (CPU, RAM, storage, service up/down). Dashboard refresh < 5 minutes. |

**Phase 1 — Complete (non Day-1)**

| ID | Requirement |
|---|---|
| F1.3 | Admins can manage 4 distinct roles (user, platform admin, incident operator, non-technical host) with separate permissions. |
| F2.3 | All sharing and access actions logged with timestamp, actor, target, action type; queryable for ≥ 12 months. |
| F2.4 | All sensitive actions (logins, auth failures, role changes, admin ops on user spaces, break glass, session revocations) logged with timestamp, actor, target, action type, source IP, for ≥ 12 months. Auto-alerts on break glass events and repeated auth failures. |
| F3.2 | Users can access previous file versions: minimum 10 versions or 30 days retained. Restore ≤ 3 clicks via web and desktop. |
| F6.2 | Admins can perform remote maintenance (restart services, apply updates, retrieve logs, diagnostics) from any connected site. Rollback available on update failure. |
| F6.3 | Non-technical hosts have a simplified interface (≤ 3 indicators/buttons) to check hardware status and perform guided restart. Complete in < 5 min, zero data loss risk. |
| F6.4 | Admins can send traceable intervention requests to non-technical hosts via in-app notification + SMS fallback. Host receives in < 2 minutes. Each request logged with timestamp, sender, requested action, confirmation status. |

**Phase 2**

| ID | Requirement |
|---|---|
| F6.1b | Full monitoring with configurable alert thresholds, metric history, proactive notifications. Refresh < 1 min. Alerts within 2 min of threshold breach. Metric history ≥ 30 days. |

**Phase 3**

| ID | Requirement |
|---|---|
| F4.1 | Users can browse their photo library automatically organized by date, location, and EXIF metadata. Gallery of 100 photos loads < 5 seconds. |
| F4.2 | Users can search photos by recognized faces with fully local analysis (no facial data sent externally). Grouping accuracy ≥ 90%. Background analysis < 10% CPU impact on concurrent services. |
| F4.3 | Users can create, name, and browse albums; correct face grouping suggestions. Album creation ≤ 3 clicks. Facial correction ≤ 2 clicks/photo. |
| F5.1 | Users can view a self-hosted interactive map displaying their geolocated media. Map loads < 5 seconds, clickable markers. |
| F5.2 | Users can click a map marker to view the associated media. Navigation map → media in 1 click, displayed < 3 seconds. |

**Total FRs: 20** (8 MVP Day 1, 7 Phase 1 complete, 1 Phase 2, 4 Phase 3)

---

### Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| N1 | Security | RBAC with least-privilege for all roles. Session/token revocation effective within < 5 seconds. Timestamped audit trail of all sensitive actions, retained ≥ 12 months. Encryption in transit and at rest for all user data. |
| N2 | Resilience | RPO ≤ 1h and RTO ≤ 4h for critical data. Tolerance to complete loss of any single site without data loss. Off-site immutable backup restoration success ≥ 95% on monthly DR tests. Data classified as: Critical (RPO ≤ 1h/RTO ≤ 4h), Important (RPO ≤ 4h/RTO ≤ 8h), Rebuildable (no backup required). |
| N3 | Continuity | Initial incident confinement < 60 seconds (Phase 1: manual; Phase 2+: automated). Unaffected accounts during confinement: read availability ≥ 95%, page-load < 5 seconds. Write operations queued with accepted delay ≤ 15 minutes. |
| N4 | Operability | 100% of deployments and updates reproducible from versioned configuration. All production alerts actionable with documented runbook entry. |
| N5 | Performance | Web interface page load < 3 seconds on standard connection (10 Mbps+). File sync initiation < 30 seconds after change detection (all supported client types per phase). |
| N6 | Scalability | Architecture supports growth from 6→12 users and 12→24 TB usable storage without full refactoring. New storage node operational within 1 business day. New user account (with sync, MFA, quota) operational within 1 hour. Performance targets (N5) met at 2× current user and storage load. |

**Total NFRs: 6 categories**

---

### Security Incident Requirements (§10)

| ID | Requirement | Phase |
|---|---|---|
| S1 | Automatic kill-switch on strong compromise signals | Phase 2 (Phase 1: manual procedure) |
| S2 ★ | Immediate revocation of suspect account sessions/tokens | Phase 1 |
| S3 ★ | Quarantine of compromised device/site | Phase 1 |
| S4 | Freeze sensitive writes during confinement | Phase 2 |
| S5 | Forced rotation of secrets/tokens after confirmed compromise | Phase 1 |
| S6 ★ | Resume only from validated immutable snapshots | Phase 1 |
| S7 | Gradual service reopening | Phase 2 |
| S8 | Monthly crisis exercises with scenario rotation (4 scenario types, quarterly per scenario) | Phase 2+ |

---

### Additional Requirements & Constraints

- **Storage constraint:** ≤ 50€/month per site (energy + hardware)
- **Data sovereignty:** 100% of user data stored exclusively on self-hosted infrastructure. Zero facial data or personal metadata transmitted externally.
- **Inter-site bandwidth:** minimum 50 Mbps assumed for cross-site replication SLA (F3.1)
- **Trusted device limit:** 5 per user
- **Audit log retention:** ≥ 12 months for all sensitive and sharing actions
- **TCO target:** 24-month cumulative cost below equivalent commercial cloud alternative (Google Workspace Business + Google One 2 TB × 6 users baseline)

---

### PRD Completeness Assessment

The PRD is well-structured and detailed with clear phase assignments, measurable acceptance criteria, and risk mitigations. Notable strengths:
- Precise SLAs on every FR (clicks, latency, percentages)
- Data classification model for N2 is explicit
- Risk matrix links scenarios to specific requirements

**Open items identified in PRD §14 (unresolved):**
1. Exact per-content encryption model (disk-level, file-level, per-user envelope)
2. Hardware specification per site (RAM/CPU/disk) based on actual load
3. Long-term media retention and purge policy
4. Fine-grained sharing policy: expiration rules, periodic sharing audits, per-user quotas
5. Scale-out strategy beyond 12 users (federation, multi-instance, horizontal scaling)
6. Encryption-at-rest scope vs. search/indexing performance trade-off
7. Phase 3 compute budget for facial recognition (F4.2) and map tile generation (F5)

These open items do not block Phase 1 implementation but must be resolved before Phase 3 planning.

---

## Epic Coverage Validation

### Coverage Matrix — Functional Requirements

| FR ID | PRD Requirement (summary) | Epic / Story | Status |
|---|---|---|---|
| F1.1 ★ | SSO centralized identity service | Epic 1 → Story 1.4 | ✅ Covered |
| F1.2 ★ | MFA mandatory for initial login | Epic 1 → Story 1.5 | ✅ Covered |
| F1.3 | 4 RBAC roles with separated permissions | Epic 1 → Story 1.6 | ✅ Covered |
| F1.4 ★ | Differentiated session policies by device trust level | Epic 1 → Story 1.7 | ✅ Covered |
| F2.1 ★ | Private space per user, admin break-glass audited | Epic 2 → Story 2.2 | ✅ Covered |
| F2.2 ★ | File/folder sharing with granular rights + revocation | Epic 3 → Stories 3.5, 3.6 | ✅ Covered |
| F2.3 | Sharing and access actions audit log ≥ 12 months | Epic 3 → Story 3.8 | ✅ Covered |
| F2.4 | Sensitive actions security audit log ≥ 12 months + auto-alerts | Epic 3 → Story 3.9 | ✅ Covered |
| F3.1 ★ | Multi-device sync: web, macOS, iOS (Day 1); Win/Linux/Android (Phase 1 complete) | Epic 3 → Stories 3.1, 3.2, 3.3, 3.4 | ✅ Covered |
| F3.2 | File version history: 10 versions or 30 days | Epic 3 → Story 3.7 | ✅ Covered |
| F3.3 ★ | 12 TB minimum usable storage | Epic 2 → Story 2.3 | ✅ Covered |
| F4.1 | Photo library: date/location/EXIF auto-organization | Epic 5 → Story 5.1 | ✅ Covered |
| F4.2 | Local facial recognition ≥ 90% accuracy, no external data | Epic 5 → Stories 5.2, 5.3 | ✅ Covered |
| F4.3 | Albums + face grouping correction | Epic 5 → Stories 5.4, 5.5 | ✅ Covered |
| F5.1 | Self-hosted interactive map for geolocated media | Epic 6 → Stories 6.1, 6.2, 6.3, 6.4 | ✅ Covered |
| F5.2 | Map marker → media navigation in 1 click | Epic 6 → Stories 6.4, 6.5 | ✅ Covered |
| F6.1a ★ | Basic node health monitoring dashboard (Phase 1) | Epic 4 → Story 4.2 | ✅ Covered |
| F6.1b | Full monitoring with configurable alerts + history (Phase 2) | Epic 4 → Story 4.5 | ✅ Covered |
| F6.2 | Remote maintenance operations | Epic 4 → Stories 4.6, 4.7 | ✅ Covered |
| F6.3 | Simplified interface for non-technical hosts | Epic 4 → Story 4.10 | ✅ Covered |
| F6.4 | Traceable intervention requests to hosts (in-app + SMS) | Epic 4 → Story 4.11 | ✅ Covered |

### Coverage Matrix — Non-Functional Requirements

| NFR ID | Category | Epics Addressing | Status |
|---|---|---|---|
| N1 | Security (RBAC, revocation <5s, audit 12 mo, encryption) | Epics 1, 2, 3, 4 | ✅ Covered |
| N2 | Resilience (RPO ≤1h, RTO ≤4h, single-site loss tolerance, DR ≥95%) | Epics 2, 4 | ✅ Covered |
| N3 | Continuity (confinement <60s, read ≥95% during incident, write queue ≤15 min) | Epic 4 → Story 4.8 | ✅ Covered |
| N4 | Operability (100% reproducible deployments, actionable alerts + runbooks) | Epic 4 → Stories 4.5, 4.9 | ✅ Covered |
| N5 | Performance (page load <3s, sync <30s) | Epics 1, 3 | ✅ Covered |
| N6 | Scalability (6→12 users, 12→24 TB, node add <1 day, user add <1h) | Epics 2, 3, 4 | ✅ Covered |

### Coverage Matrix — Security Incident Requirements (§10)

| S ID | Requirement | Phase | Story | Status |
|---|---|---|---|---|
| S1 | Automatic kill-switch on strong compromise signals | Phase 2 (Phase 1: manual) | Phase 1 manual: Story 4.8. Phase 2 automation: **no dedicated story defined** | ⚠️ Partial |
| S2 ★ | Immediate session/token revocation for suspect account | Phase 1 | Stories 1.8 + 4.8 (user quarantine: sessions revoked within 30s) | ✅ Covered |
| S3 ★ | Device/site quarantine | Phase 1 | Story 4.8 (site quarantine: WireGuard block within 45s; device: session block + account disable) | ✅ Covered |
| S4 | Freeze sensitive writes during confinement | Phase 2 | Story 4.8 (write operations queued, delay ≤ 15 min — N3) | ✅ Covered |
| S5 | Forced rotation of all secrets/tokens after confirmed compromise | Phase 1 | Story 2.8 covers **scheduled** quarterly key rotation — **ad-hoc post-compromise rotation not explicitly defined** | ⚠️ Gap |
| S6 ★ | Resume only from validated immutable snapshots | Phase 1 | Stories 2.4, 2.6, 2.9 | ✅ Covered |
| S7 | Gradual service reopening | Phase 2 | Story 4.9 covers IRP lifecycle including Recovery phase, but **no explicit gradual reopening story or AC defined** | ⚠️ Gap |
| S8 | Monthly DR exercises with 4 rotating scenarios | Phase 2+ | Story 2.9 (monthly DR exercises, 4 scenarios, 12-month success rate tracking) | ✅ Covered |

---

### Missing / Incomplete Requirements

#### ⚠️ GAP-1 — S5: Ad-hoc Post-Compromise Secret Rotation (Phase 1)

**Requirement:** §10-5 — Forced rotation of secrets/tokens after confirmed compromise.

**Current state:** Story 2.8 (Encryption Key Rotation) only addresses *scheduled* quarterly rotation of ZFS encryption keys. It does not define an emergency procedure to rotate **all** secrets after a confirmed compromise: WireGuard keys, JWT signing keys, service-to-service tokens, database passwords, admin credentials.

**Impact:** In a real compromise scenario, an attacker who exfiltrated credentials would retain access until the next scheduled rotation (up to 90 days). This is a critical Phase 1 gap.

**Recommendation:** Add a new story in Epic 4 (or Epic 1): *"Emergency Credential Rotation Playbook"* — Ansible playbook that, triggered by admin, rotates all platform secrets (WireGuard PSKs, JWT signing key, service tokens, DB passwords) with zero platform downtime, with acceptance criteria covering end-to-end execution time < 30 minutes.

---

#### ⚠️ GAP-2 — S7: Gradual Service Reopening (Phase 2)

**Requirement:** §10-7 — Gradual reopening of services after incident containment.

**Current state:** Story 4.9 (Formal IRP) covers the Recovery lifecycle phase at a process level, but no story or acceptance criteria define a staged/gradual reopening mechanism (e.g., read-only mode first → allow writes → restore sharing → full access), verification gates between stages, or rollback triggers.

**Impact:** Without a defined gradual reopening procedure, recovery after a serious incident could inadvertently restore access before verification is complete, re-exposing the platform.

**Recommendation:** Add acceptance criteria to Story 4.9 (or create a dedicated Phase 2 story) defining reopening stages, automated health checks between stages, and rollback conditions.

---

#### ⚠️ GAP-3 — S1 Phase 2 Automation: No Dedicated Story

**Requirement:** §10-1 — Automated kill-switch on strong compromise signals (Phase 2).

**Current state:** Only Phase 1 manual procedure is covered in Story 4.8. Phase 2 automation is referenced in the epic description and in the Additional Requirements but no story is defined.

**Impact:** Lower risk (Phase 2 scope), but without a defined story the automation scope and triggers are undefined at planning level.

**Recommendation:** Create a Phase 2 story in Epic 4: *"Automated Compromise Detection & Kill-Switch"* — define anomaly detection triggers (failed auth rate threshold, unusual access patterns, Wazuh/IDS integration if applicable) linked to automated Ansible quarantine playbooks.

---

### Coverage Statistics

| Category | Total | Covered | Gaps/Partial | Coverage % |
|---|---|---|---|---|
| Functional Requirements (FRs) | 20 | 20 | 0 | **100%** |
| Non-Functional Requirements (NFRs) | 6 | 6 | 0 | **100%** |
| Security Incident Requirements (§10) | 8 | 5 | 3 | **62.5%** |
| **Overall** | **34** | **31** | **3** | **91%** |

---

## UX Alignment Assessment

### UX Document Status

**Not Found.** No UX specification document was located in `_bmad-output/planning-artifacts/`.

### UX Implied Assessment

This is a **strongly user-facing application** requiring formal UX attention. Evidence:

| UX Signal | Source | Detail |
|---|---|---|
| 8 User Journeys defined | PRD §6 | UJ-1 to UJ-8 with step-by-step flows |
| Web + Desktop + Mobile clients | PRD F3.1, F3.3 | Nextcloud web UI, macOS desktop, iOS, Windows, Linux, Android |
| Click-count acceptance criteria | PRD F2.2, F3.2, F4.3 | Sharing ≤ 3 clicks, restore ≤ 3 clicks, album creation ≤ 3 clicks |
| Non-technical host interface | PRD F6.3 | ≤ 3 indicators/buttons, usable by non-experts, < 5 min |
| MFA friction constraint | PRD F1.2, §11 | Abandon rate < 5% on MFA — UX constraint on auth flow |
| Satisfaction KPI | PRD §11 | Quarterly satisfaction ≥ 4/5 on access ease |
| Photo gallery UX | PRD F4.1, F4.3 | Gallery, album, facial correction interfaces |
| Interactive map UX | PRD F5.1, F5.2 | Map navigation + 1-click media access |

### Alignment Issues

#### PRD ↔ Architecture UX Alignment

- **Nextcloud chosen as file/sharing interface (Epic 3):** PRD UX requirements (sharing ≤ 3 clicks, revocation < 30s, version restore ≤ 3 clicks) are consistent with Nextcloud's built-in UI. ✅ Aligned.
- **Custom host interface (Story 4.10):** PRD F6.3 requires ≤ 3 indicators with traffic-light colors. Epic 4 / Story 4.10 explicitly calls for a "micro-webapp" with exactly 3 indicators and guided reboot. ✅ Aligned.
- **Keycloak MFA flow:** No UX wireframes exist for the MFA enrollment or step-up authentication flow. Risk: MFA friction may exceed the PRD KPI threshold (abandon < 5%) without UX optimisation of the Keycloak login theme.
- **Facial recognition correction UI (Story 5.5):** PRD requires ≤ 2 clicks to correct a face grouping. No UX spec validates this flow against the chosen stack (likely Immich or equivalent). ⚠️ Unvalidated.
- **Map interaction UX (Epic 6):** PRD requires 1-click map → media navigation. The chosen architecture (OpenStreetMap tile server + custom overlay) does not name a specific UI framework, leaving click-path validation to implementation assumptions. ⚠️ Unvalidated.

### Warnings

⚠️ **WARNING-UX-1 — No UX specification document**
The project lacks a dedicated UX spec. While the PRD contains user journeys and click-count acceptance criteria, no wireframes, interaction flows, or component-level UX decisions exist. This increases risk of UX non-conformance being discovered late (in Phase 3 particularly, given the complexity of facial recognition correction and map interaction UIs).

**Recommendation:** For Phase 1 scope (authentication, file sharing, sync), the Nextcloud + Keycloak stack provides adequate default UX. However, a lightweight UX spec covering:
  1. Keycloak login/MFA theme (to control abandon rate)
  2. Host interface micro-webapp wireframe
  3. Phase 3 facial correction and map interaction flows

…would significantly reduce late-phase rework risk.

⚠️ **WARNING-UX-2 — MFA abandon rate KPI at risk without UX validation**
The PRD KPI of < 5% MFA abandon rate requires intentional design of the Keycloak login flow (theme customization, clear MFA prompts, recovery options). Default Keycloak UX may not meet this target without customization. No story currently addresses Keycloak theme UX optimization.

---

## Epic Quality Review

### Epic Structure Validation

#### Epic-Level User Value Assessment

| Epic | Title | User Outcome Defined? | User-Centric? | Assessment |
|---|---|---|---|---|
| Epic 1 | Foundation Infrastructure & Secure Access | ✅ Yes | 🟡 Partial — "Foundation Infrastructure" is technical | Acceptable — split title. Substance is user-centric. |
| Epic 2 | Distributed Storage & Data Protection | ✅ Yes | 🟡 Partial — "Distributed Storage" is technical | Acceptable. User outcome (data sovereignty + RPO/RTO) is clearly defined. |
| Epic 3 | Cloud File Experience | ✅ Yes | ✅ User-centric | ✅ |
| Epic 4 | Resilience, Observability & Incident Management | ✅ Yes (admin-user) | 🟡 Technical — but admin IS a user | Acceptable for an ops-focused epic. |
| Epic 5 | Intelligent Photo Management | ✅ Yes | ✅ User-centric | ✅ |
| Epic 6 | Geographic Media Exploration | ✅ Yes | ✅ User-centric | ✅ |

#### Epic Independence Validation

| Epic | Can function with only prior epics? | Issues |
|---|---|---|
| Epic 1 | ✅ Starts from bare-metal Debian | None |
| Epic 2 | ✅ Depends only on Epic 1 (Story 1.1) | None |
| Epic 3 | ✅ Depends on Epics 1 + 2 (Stories 1.4, 2.2) | None — valid prior dependencies |
| Epic 4 | ✅ Depends on Epics 1 + 3 (Stories 1.1, 1.8, 3.1, 3.5, 3.8, 3.9) | None — valid prior dependencies |
| Epic 5 | ✅ Depends on Epic 3 (Story 3.1) | None |
| Epic 6 | ⚠️ Stories 6.3–6.5 depend on Epic 5 (Story 5.1) — intra-Phase 3 cross-epic dependency | Planning risk — see below |

---

### Story Quality Assessment

#### Acceptance Criteria Quality — Summary

All stories across all 6 epics use proper **Given/When/Then BDD format**. Acceptance criteria are specific, measurable, and testable. No vague criteria found (e.g., "user can login" without measurables). Overall AC quality is **high**.

Detailed spot-checks:
- Story 1.8: JWT revocation < 5s with specific implementation (Caddy block-list, Redis Pub/Sub, p99 monitoring) ✅
- Story 2.9: DR success criteria explicit (RPO ≤1h verified, 0 data loss, all services functional) ✅
- Story 3.6: Share revocation < 30s with specific HTTP status codes (403 Forbidden) ✅
- Story 4.8: Confinement times per quarantine type (30s user, 45s site, 60s service, 20s dataset) ✅
- Story 5.3: Accuracy ≥90% with validation dataset reference ✅

#### Dependency Analysis

**Within-Epic Dependencies (all 6 epics):**
All stories reference only prior stories in the same or preceding epics. No forward dependencies found within any epic. ✅

**Cross-Epic Dependencies:**

| Story | Depends On | Phase Ordering | Valid? |
|---|---|---|---|
| Story 2.1 | Story 1.1 | Epic 2 after Epic 1 | ✅ |
| Story 3.1 | Stories 1.4, 2.2 | Epic 3 after Epics 1+2 | ✅ |
| Story 4.1 | Story 1.1 | Epic 4 can start in parallel | ✅ |
| Story 5.1 | Story 3.1 | Epic 5 (Phase 3) after Epic 3 (Phase 1) | ✅ |
| Story 6.1 | Story 1.1 | Epic 6 tile server independent | ✅ |
| Story 6.3 | **Stories 5.1 AND 6.2** | Epic 6 stories 6.3+ require Epic 5 Story 5.1 complete | ⚠️ See Issue 4 |

#### Starter Template Compliance

Story 1.1 correctly implements the starter template requirement:
- ✅ Ansible + Docker Compose + Debian 12 foundation
- ✅ IaC from first story (given: "3 bare-metal Debian 12 hosts … SSH access")
- ✅ Idempotent playbook (re-run = no changes)
- ✅ Version-controlled in Git, no hardcoded secrets

---

### Best Practices Compliance Checklist

| Epic | User Value | Independence | Story Sizing | No Forward Deps | BDD ACs | FR Traceability |
|---|---|---|---|---|---|---|
| Epic 1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Epic 2 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Epic 3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Epic 4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Epic 5 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Epic 6 | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |

---

### Quality Violations by Severity

#### 🔴 Critical Violations

**QUALITY-CRIT-1 — Missing Phase 1 complete client stories (F3.1)**

**Requirement:** PRD F3.1 states: *"Les clients desktop Windows/Linux et mobile Android sont livrés en Phase 1 complete."*

**Current state:** Epic 3 contains:
- ✅ Story 3.3: macOS Desktop Sync Client
- ✅ Story 3.4: iOS Mobile Sync Client
- ❌ **No story for Windows desktop sync client**
- ❌ **No story for Linux desktop sync client**
- ❌ **No story for Android mobile sync client**

Three out of five client platforms (60%) have no story. These are not Phase 3 nice-to-haves — they are Phase 1 complete deliverables per the PRD.

**Impact:** Three user platforms have no defined acceptance criteria, no implementation guidance, and no testable deliverables. Phase 1 cannot be considered complete without these. The N5 performance NFR ("sync <30s … extends to all supported clients from Phase 1 complete") also cannot be validated for these platforms.

**Recommendation:** Create 3 new stories in Epic 3:
- Story 3.3b (or 3.11): Windows Desktop Sync Client — Nextcloud desktop client on Windows 10+, same acceptance criteria pattern as Story 3.3
- Story 3.3c (or 3.12): Linux Desktop Sync Client — Nextcloud desktop client on Ubuntu/Debian, AppImage or native package
- Story 3.4b (or 3.13): Android Mobile Sync Client — Nextcloud Android app, same acceptance criteria pattern as Story 3.4

---

#### 🟠 Major Issues

**QUALITY-MAJOR-1 — Story 1.7: Missing enforcement of trusted device limit (F1.4)**

**Requirement:** PRD F1.4 states: *"Nombre d'enregistrements de devices de confiance limité à 5 par utilisateur."*

**Current state:** Story 1.7 ACs cover: session policies by trust level, device trust management UI (view/revoke/mark), 90-day inactivity reset. There is **no AC enforcing the 5-device registration cap**.

**Impact:** Unlimited trusted device registration would allow an attacker who compromises an account to register unlimited persistent trusted devices, undermining the session policy model.

**Recommendation:** Add to Story 1.7 ACs: *"And maximum 5 trusted devices per user enforced: attempting to register a 6th device presents 'Maximum trusted devices reached' error with option to revoke an existing device before adding new one."*

---

**QUALITY-MAJOR-2 — Epic 6 → Epic 5 intra-Phase 3 cross-epic dependency undocumented**

**Current state:** Stories 6.3, 6.4, 6.5 all have "Given Story 5.1 EXIF extraction operational" as a precondition. This means Epic 6 cannot be fully implemented until Epic 5 (specifically Story 5.1) is delivered. This dependency is NOT documented at the Epic 6 description level.

**Impact:** A team attempting to implement Epic 6 in full without Epic 5 complete will be blocked at Story 6.3. This creates sprint planning risk in Phase 3.

**Recommendation:** Add to Epic 6 header: *"Prerequisites: Epic 5 Story 5.1 must be complete before Stories 6.3–6.5 can be implemented. Stories 6.1–6.2 (tile server + map UI) are independent and can be done in parallel with Epic 5."*

---

#### 🟡 Minor Concerns

**QUALITY-MINOR-1 — Epic titles partially technical**
Epics 1, 2, and 4 have titles mixing technical and user-value language. While user outcomes are explicitly defined, more user-centric titles would improve backlog readability. (Low priority — does not affect implementation).

**QUALITY-MINOR-2 — No Keycloak UX theme story**
No story exists to customize the Keycloak login/MFA theme. The default Keycloak UI is functional but not optimized for MFA adoption. This links to WARNING-UX-2 and the PRD KPI (abandon rate < 5%). Consider adding a Phase 1 complete story: *"Story 1.11: Keycloak Login Theme & UX Optimization"*.

**QUALITY-MINOR-3 — Story 3.10 (Nextcloud Security Hardening) persona is "security administrator" — not a defined RBAC role**
The story uses "As a security administrator" but the platform defines 4 roles: user, platform_admin, incident_operator, technical_host. "Security administrator" should be "platform administrator" to align with defined RBAC terminology.

---

### Quality Assessment Summary

| Category | Count | Severity |
|---|---|---|
| Critical violations | 1 | 🔴 Missing 3 Phase 1 complete client stories |
| Major issues | 2 | 🟠 AC gap (device limit) + undocumented epic dependency |
| Minor concerns | 3 | 🟡 Title naming, UX story, persona mismatch |
| **Total issues** | **6** | |

**Overall epic quality: Good.** The epic structure is well-organized with proper BDD acceptance criteria throughout. The one critical violation (missing Windows/Linux/Android client stories) is the primary blocker for Phase 1 complete readiness. All other Phase 1 MVP stories are complete and implementable.

---

## Summary and Recommendations

### Overall Readiness Status

| Phase | Status | Blocker |
|---|---|---|
| Phase 1 — MVP Day 1 | ✅ **READY** | No blockers — all 8 MVP Day 1 stories present and fully AC'd |
| Phase 1 — Complete | ⚠️ **NEEDS WORK** | 3 missing client stories (Windows, Linux, Android) + 1 missing security procedure (S5) |
| Phase 2 | 🟡 **PLANNING GAPS** | S1 automation and S7 service reopening have no defined story |
| Phase 3 | ✅ **Ready to plan** | All Phase 3 stories exist; inter-epic dependency to document |

**Overall verdict: ⚠️ NEEDS WORK — 2 items block Phase 1 complete sign-off.**

---

### Critical Issues Requiring Immediate Action

#### 1. 🔴 Create 3 missing Phase 1 client stories (QUALITY-CRIT-1)

PRD F3.1 mandates Windows, Linux, and Android clients as Phase 1 complete deliverables. Zero stories exist for these three platforms. **Phase 1 cannot be declared complete without them.**

Epic 3 — stories to create:
- Story 3.X: Windows Desktop Sync Client (Nextcloud desktop client, Windows 10+)
- Story 3.Y: Linux Desktop Sync Client (Nextcloud desktop client, .deb/.AppImage)
- Story 3.Z: Android Mobile Sync Client (Nextcloud Android app, Google Play or APK)

Use Stories 3.3 (macOS) and 3.4 (iOS) as templates for structure and AC patterns.

---

#### 2. 🔴 Define post-compromise secret rotation procedure (GAP-1 / §10-S5)

Story 2.8 covers scheduled quarterly key rotation but NOT ad-hoc emergency rotation triggered by confirmed compromise. This is a Phase 1 security requirement (§10-S5 ★). 

**Action:** Create a story in Epic 4 (or Epic 1): *"Emergency Platform Secret Rotation Playbook"* — an Ansible playbook to rotate all platform secrets (WireGuard PSKs, JWT signing key, Caddy TLS private key, service API tokens, database passwords, admin SSH keys) triggered on demand by admin following confirmed compromise, with zero-downtime execution and full audit trail. Target execution time: < 30 minutes.

---

### Recommended Next Steps (Priority Order)

1. **Immediate:** Create 3 missing Phase 1 client stories (Windows/Linux/Android) in Epic 3.
2. **Immediate:** Create emergency secret rotation story in Epic 4, covering ad-hoc post-compromise rotation of all platform secrets.
3. **Before Phase 2 planning:** Create Phase 2 story for automated kill-switch (S1 automation) with defined compromise signal triggers.
4. **Before Phase 2 planning:** Add gradual service reopening ACs to Story 4.9 or create a dedicated Phase 2 story.
5. **Before Phase 1 Dev Sprint 1:** Add 5-device trusted device cap enforcement AC to Story 1.7.
6. **Before Phase 1 Dev Sprint 2:** Add Story 1.11 (Keycloak login theme UX optimization) to target < 5% MFA abandon rate KPI.
7. **Before Epic 6 planning:** Document Epic 5 → Epic 6 (Story 5.1 → Stories 6.3–6.5) dependency at Epic 6 header level.
8. **Before Phase 3:** Commission lightweight UX spec for facial correction flow (Story 5.5) and map interaction (Story 6.4) to validate click-count acceptance criteria against chosen UI frameworks.

---

### Findings Overview

| Category | Finding | Severity | Phase Impact |
|---|---|---|---|
| S5 §10 — Ad-hoc secret rotation missing | No story for post-compromise emergency credential rotation | 🔴 Critical | Phase 1 security gap |
| F3.1 — 3 client stories missing | Windows, Linux, Android sync clients not planned | 🔴 Critical | Phase 1 complete blocker |
| S7 §10 — Gradual reopening not planned | No AC or story for staged service recovery | 🟠 Major | Phase 2 gap |
| S1 §10 — Kill-switch automation not planned | Phase 2 automation has no story | 🟠 Major | Phase 2 gap |
| Story 1.7 — 5-device limit AC missing | Trusted device cap not enforced in ACs | 🟠 Major | Phase 1 AC gap |
| Epic 6 — Cross-epic Phase 3 dependency undocumented | Epic 6 stories 6.3–6.5 block on Epic 5 Story 5.1 | 🟠 Major | Phase 3 planning risk |
| UX — No formal spec | No UX document exists for any user interface | ⚠️ Warning | Cross-phase design risk |
| UX — MFA UX KPI at risk | No story addresses Keycloak theme / MFA flow UX | ⚠️ Warning | Phase 1 KPI risk |
| Story 3.10 — Persona mismatch | "Security administrator" not a defined RBAC role | 🟡 Minor | Clarity |
| Epic titles — Mixed technical/user language | Epics 1, 2, 4 titles not fully user-centric | 🟡 Minor | Readability |

**Total findings: 10** (2 critical, 4 major, 2 warnings, 2 minor)

---

### Final Note

This assessment evaluated 34 requirements (20 FRs, 6 NFRs, 8 §10 security requirements) against 6 epics and 56 stories across 6 phases.

**Strengths of the current planning:**
- PRD is exceptionally detailed with measurable acceptance criteria on every FR
- Epic structure is clean, sequential, with no forward dependencies
- BDD acceptance criteria quality is uniformly high across all 56 stories
- Security depth is strong: JWT revocation, mTLS, ZFS encryption, WORM backups, RBAC, break-glass auditing
- Risk traceability is complete: all 4 prioritized PRD risks map to specific stories

**Fix the 2 critical items, plan the 4 major items, and you are ready to begin Phase 1 implementation.**

---

*Assessment completed: 2026-03-02*
*Assessor: BMAD Implementation Readiness Workflow*
*Documents evaluated: prd-prefilled-privatecloud.md, architecture.md, epics.md*
