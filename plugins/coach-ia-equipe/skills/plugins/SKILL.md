---
name: plugins
description: Plugins de Claude (page Plugins, marketplaces, installation, synchronisation GitHub, plugins de l'organisation). À utiliser quand quelqu'un veut installer un plugin, en déployer un à son équipe, ajouter une marketplace, comprendre pourquoi un collègue ne voit pas un plugin, ou régler la politique des plugins sur Team ou Enterprise.
---

# Plugins

Un plugin est un pack prêt à installer qui rassemble des skills, des connecteurs et des assistants spécialisés, pour adapter Claude à un métier ou à l'entreprise.

- **Offres :** toutes les offres pour l'usage, administration sur Team et Enterprise. Page Plugins sur Team le 30/11/2026, sur Enterprise le 07/12/2026. Plugins API en GA le 14/12/2026 (Enterprise).
- **Réglages admin :** Organization settings > Plugins & skills, onglets Inventory, Marketplaces, Policy et Requests. Statut de chaque plugin : Installed by default, Available to install, Not available ou Required.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) : page principale, usage, partage, sécurité.
- [Manage plugins for your organization](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization) : administration, catalogue, synchronisation GitHub et GitLab.
- [Manage plugins, skills, and connectors from one Plugins page](https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page) : la page unique.
- [Share a plugin with teammates](https://claude.com/docs/plugins/share) : partage dans l'organisation.
- [Plugin feature support across platforms](https://claude.com/docs/plugins/platform-support) : ce qui marche dans le chat, Cowork et Claude Code, limites.

## 2. Quand l'utiliser en équipe

- Si tu fais souvent évoluer les skills d'un agent, synchronise-les depuis un dépôt privé : chaque mise à jour arrive sans geste. Une seule personne modifie pendant l'itération.
- Un plugin partagé est en lecture seule : on l'active, on ne le modifie pas. Les mises à jour arrivent toutes seules, et l'accès disparaît quand la personne quitte l'organisation.
- Prérequis pour les marketplaces de l'organisation : Cowork et Skills activés.

## 3. Pièges et retours terrain

- La synchronisation GitHub de l'organisation refuse les dépôts publics : un admin téléverse alors le zip (Add > Upload a plugin, moins de 200 Mo).
- Un plugin mis en Required ne se désactive ni dans Claude ni dans Claude Code. Relis ses hooks avant de l'imposer : ils s'exécutent sur les postes.
- Supprimer un plugin n'efface pas les copies déjà installées. S'il contenait un secret, change d'abord ce secret.
- Retirer un plugin qui embarque un connecteur ne déconnecte pas ce connecteur.
- Couper les Skills bloque aussi les plugins dans Cowork et dans l'onglet Code.
- Les hooks et les agents d'un plugin ne tournent que dans Cowork et Claude Code : le chat les saute.
