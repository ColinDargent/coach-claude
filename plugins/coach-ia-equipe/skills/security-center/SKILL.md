---
name: security-center
description: Security Center de Claude Enterprise (page « Security posture » qui compare les réglages de sécurité de l'organisation aux recommandations d'Anthropic). À utiliser quand un admin ou un responsable sécurité sur Claude Enterprise veut auditer ses réglages ou produire un rapport pour un auditeur.
---

# Security Center

Une page unique montre l'état des réglages de sécurité de l'organisation (chat, Cowork, Claude Code, Claude for Microsoft 365) face aux recommandations d'Anthropic.

- **Offres :** Claude Enterprise uniquement, GA le 09/12/2026. Une PME sur Team n'y a pas accès. À ne pas confondre avec « Claude Security », un produit de recherche de failles dans le code.
- **Accès :** Organization settings > Security posture, pour les Owners, le Primary Owner et les rôles personnalisés dotés de cet accès. La page est en lecture seule.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Review your organization's security posture with the security center](https://support.claude.com/en/articles/18246629-review-your-organization-s-security-posture-with-the-security-center) : page principale.
- [Security Center is now generally available](https://claude.com/changelog/security-center-is-generally-available) : annonce.
- [Security center now covers Claude for Microsoft 365](https://claude.com/changelog/security-center-covers-microsoft-365) : extension à Microsoft 365 (16/12/2026).

## 2. Quand l'utiliser en équipe

- Avant un audit ou une revue de sécurité : un rapport PDF se télécharge pour les auditeurs.
- Chaque contrôle a un statut : Passed, Failed, Not attested ou Shown for information. Les contrôles gérés hors de Claude (gestion des appareils, proxy) se déclarent à la main.

## 3. Pièges et retours terrain

- Le Security Center donne des recommandations : ce n'est ni une certification ni une garantie de conformité.
- Il ne modifie aucun réglage : chaque correction se fait dans la page du réglage concerné.
