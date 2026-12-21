---
name: chrome
description: Claude in Chrome (extension qui agit dans les pages web) et navigateur intégré de Claude Desktop. À utiliser quand quelqu'un veut faire agir Claude dans un site ou un outil sans connecteur, installer ou déployer l'extension, régler les sites autorisés, ou choisir entre Chrome et le navigateur intégré.
---

# Claude in Chrome

Une extension Chrome qui lit les pages où tu es connecté et y clique, tape et remplit des formulaires à ta place, y compris dans des outils internes sans API. Claude Desktop a aussi un navigateur intégré, séparé de ton navigateur personnel.

- **Offres :** Pro, Max, Ultra, Team et Enterprise, GA depuis le 26/08/2026. Google Chrome uniquement, pas de mobile.
- **Réglages admin :** Organization settings > Capabilities > « Browser access » : interrupteur Claude in Chrome, « Manage site permissions » (sites autorisés ou bloqués), « Built-in browser », « Import cookies from other browsers ». Déploiement possible par la console Google Workspace ou un MDM.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Claude in Chrome](https://claude.com/claude-in-chrome) : page principale.
- [Get started with Claude in Chrome](https://support.claude.com/en/articles/12012173) : installation.
- [Claude in Chrome admin controls](https://support.claude.com/en/articles/13065128) : réglages admin et déploiement.
- [Using Claude in Chrome safely](https://support.claude.com/en/articles/12902428) : confirmations, sites bloqués, bonnes pratiques.
- [Use the built-in browser](https://claude.com/docs/cowork/built-in-browser.md) : navigateur intégré et réglage « Preferred browser ».

## 2. Quand l'utiliser en équipe

- Le navigateur dépanne quand aucun connecteur n'expose la donnée. Réserve-le à ces cas : il est plus lent et moins contrôlable qu'un connecteur.
- Pour des données sensibles, pose une liste restrictive de sites autorisés et utilise un profil Chrome séparé, sans accès aux comptes sensibles.
- Claude demande ton accord avant un site financier, une action à risque, un achat ou une action irréversible.

## 3. Pièges et retours terrain

- Un lien ou un formulaire sur une page autorisée peut mener vers un site bloqué.
- Les contrôles de sécurité automatiques voient la dernière capture d'écran, et Anthropic peut en garder une copie.
- Incompatible avec le ZDR.
