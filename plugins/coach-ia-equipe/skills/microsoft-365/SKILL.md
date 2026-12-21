---
name: microsoft-365
description: Claude for Microsoft 365 (Claude dans Excel, Word, PowerPoint et Outlook, déploiement par l'admin Microsoft, connecteur Microsoft 365). À utiliser quand une équipe sous Microsoft veut utiliser Claude dans ses applications Office, préparer le déploiement avec son informaticien, ou comprendre ce que voit Claude dans la messagerie et les fichiers.
---

# Claude for Microsoft 365

Claude travaille directement dans Excel, Word, PowerPoint et Outlook, garde le fil d'une application à l'autre et ne modifie ni n'envoie rien sans validation.

- **Offres :** disponible sur les offres payantes. La page Excel cite Pro, Max, Team et Enterprise.
- **Déploiement :** Microsoft 365 Admin Center > Settings > Integrated apps > Add-ins, fiche « Claude for Microsoft 365 » d'AppSource. Outlook a sa fiche séparée.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Claude for M365 overview](https://claude.com/docs/office-agents/overview) : page principale.
- [Use Claude for Excel](https://claude.com/docs/office-agents/excel) : installation, déploiement, limites, données.
- [Use Claude for Outlook](https://claude.com/docs/office-agents/outlook) : déploiement et consentement Microsoft Graph.
- [Security, admin auditability, and analytics](https://claude.com/docs/office-agents/enterprise-readiness) : audit et analytics.
- [Data storage and retention](https://claude.com/docs/office-agents/data-storage) : ce qui reste sur le poste.
- [Set up Microsoft 365 for your organization](https://claude.com/docs/connectors/microsoft/365-setup) : le connecteur Microsoft 365 (messagerie, agenda, fichiers, Teams).

## 2. Quand l'utiliser en équipe

- L'Owner ouvre le connecteur Microsoft 365 à l'organisation, puis chaque membre connecte son propre compte : Claude ne voit que ce que cette personne voit déjà.
- L'historique de conversation est stocké dans l'application Office, sur le poste : il ne suit pas d'un appareil à l'autre.

## 3. Pièges et retours terrain

- Avant de former une équipe sous Microsoft, fais lever deux verrous par l'informaticien : le consentement d'un administrateur Microsoft pour la messagerie, et une version de Windows assez récente pour l'application de bureau.
- Le déploiement échoue si le rôle admin n'est activé que via PIM (bug Microsoft connu) : il faut un rôle actif en permanence.
- Claude for Excel n'hérite pas des réglages de rétention de l'organisation et n'apparaît pas dans les journaux d'audit Enterprise.
- Risque d'injection : utilise-le avec des fichiers de confiance, et relis tout livrable client avant envoi.
