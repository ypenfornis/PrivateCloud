---
stepsCompleted: []
inputDocuments: []
date: 2026-02-27
author: ypenfornis
status: draft-prefilled
---

# Product Brief: PrivateCloud

## 1. Contexte
Créer un cloud privé communautaire, auto-hébergé sur 3 sites (foyers distincts), pour 6 personnes, afin de remplacer les services tiers (Google/Microsoft) tout en garantissant souveraineté des données, sécurité maximale et forte résilience.

## 2. Vision produit
Une plateforme de cloud personnel/familial distribuée, sécurisée par défaut, capable de survivre à la compromission d’un compte, à une attaque ransomware, et à la perte physique d’un site complet (ex: incendie), sans perte de données critiques.

## 3. Objectifs
- Souveraineté complète des données (zéro dépendance de stockage tiers)
- Sécurité prioritaire (MFA obligatoire, isolation stricte des utilisateurs)
- Résilience multi-sites avec capacité de reprise après sinistre majeur
- Accessibilité multi-device (web, desktop, mobile)
- Coût total inférieur à un abonnement cloud équivalent à horizon 24 mois

## 4. Périmètre initial (MVP)
- 3 sites interconnectés
- 6 utilisateurs
- 2 To minimum par utilisateur (12 To utiles minimum)
- Stockage distribué + partage contrôlé de fichiers
- Reconnaissance faciale locale pour photos
- Navigation cartographique auto-hébergée

## 5. Contraintes clés
- Fibres optiques domestiques sur les 3 sites
- Matériel évolutif, faible bruit, faible consommation
- Maintenance à distance obligatoire
- Hétérogénéité opérationnelle des hôtes (site expert vs site non technique)
- MFA systématique accepté
- Priorité absolue: sécurité > disponibilité > confort d’usage

## 6. Exigences fonctionnelles
- Espace privé par utilisateur, inaccessible aux autres par défaut
- Partage explicite et révocable (groupes, droits, durée)
- Synchronisation et accès depuis tout appareil
- Administration distante et supervision centralisée
- Recherche/gestion photo avec reconnaissance faciale locale
- Navigation/visualisation géographique via cartographie auto-hébergée

## 7. Exigences non fonctionnelles
### Sécurité
- Authentification centralisée avec MFA obligatoire
- Contrôle d’accès strict (RBAC/ABAC selon faisabilité)
- Chiffrement en transit et au repos
- Journaux d’audit et alertes de sécurité

### Résilience et continuité
- Tolérance à la perte d’un site complet
- Snapshots immuables + réplication hors-site
- Procédure de restauration en clean-room
- Tests de restauration réguliers (mensuels)

### Performance et exploitation
- Maintenance remote-first
- Procédures simplifiées pour hôtes non techniques
- Évolutivité capacité/compute sans refonte complète

## 8. Décisions de solution retenues (solution matrix validée)
1. Stockage distribué: Ceph
2. Cloud utilisateur: Nextcloud
3. IAM/Auth: Keycloak + MFA obligatoire
4. Sauvegardes: snapshots immuables + réplication hors-site + tests de restauration
5. Reconnaissance faciale: moteur local embarqué (on-prem)
6. Cartographie: OpenStreetMap auto-hébergé

## 9. Politique incident (niveau A - très strict)
- Kill-switch en moins de 60s sur suspicion forte
- Révocation sessions/tokens du compte suspect
- Quarantaine du device/site compromis
- Gel des écritures sensibles en mode incident
- Rotation forcée secrets/jetons après compromission confirmée
- Reprise uniquement depuis snapshots immuables validés
- Réouverture graduelle des services après validation

## 10. Scénarios de risque prioritaires
- Ransomware / exfiltration via compte compromis
- Incendie d’un ou plusieurs sites
- Indisponibilité réseau partielle d’un site
- Erreur humaine administrateur

## 11. Indicateurs de succès (KPIs)
- 0 fuite de données confirmée
- 0 perte de données critiques lors des exercices de reprise
- Taux de restauration testée réussi mensuel >= 95%
- Disponibilité perçue utilisateur (hors incident majeur) >= 99%
- TCO cumulé 24 mois inférieur à l’alternative cloud commerciale choisie

## 12. Hypothèses
- Les trois sites restent connectés Internet de manière stable la majorité du temps
- Au moins un site “expert” est disponible pour opérations avancées
- Les utilisateurs acceptent MFA et procédures de sécurité renforcées

## 13. Questions ouvertes pour PRD
- Chiffrement E2E exact: portée (tous contenus vs catégories sensibles)
- Modèle de partage fin: groupes, expiration, audit des accès
- Paramètres cibles RPO/RTO par type de données
- Dimensionnement matériel initial par site (RAM/CPU/disques)
- Stratégie de montée en charge au-delà de 6 utilisateurs

## 14. Plan 24 mois (macro)
- Phase 1 (0-3 mois): MVP 3 sites, IAM, stockage, partage, sauvegarde immuable
- Phase 2 (3-9 mois): durcissement sécurité, automatisation ops, tests DR récurrents
- Phase 3 (9-18 mois): optimisation coûts/perf, amélioration UX multi-device
- Phase 4 (18-24 mois): extension capacité, gouvernance, industrialisation
