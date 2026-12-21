---
name: cowork
description: Claude Cowork, unifié avec le chat, et les tâches programmées (scheduled tasks). À utiliser quand quelqu'un veut confier à Claude un travail en plusieurs étapes sur ses fichiers et ses outils, programmer une tâche récurrente (briefing, rapport hebdomadaire, veille), choisir où elle tourne, ou régler Cowork sur Team ou Enterprise.
---

# Cowork et tâches programmées

Tu décris le résultat voulu (rapport, tableau, présentation) et Claude enchaîne seul les étapes avec tes fichiers et tes outils. Une tâche programmée refait le même travail à intervalle régulier, sans toi.

- **Offres :** expérience unifiée sur Pro, Max et Ultra. Sur Team et Enterprise, il faut le réglage « Chat and Cowork unified » (actif par défaut sur Team depuis le 01/12/2026, l'expérience séparée prend fin le 01/02/2027). Tâches programmées sur toutes les offres payantes.
- **Réglages admin :** Organization settings > Capabilities : « Chat and Cowork unified », « Scheduled tasks », « Computer access », et les modes d'approbation (« Automatically approve », « Skip all approvals », « Always allow » pour les outils des connecteurs). Organization settings > Cowork : « Cowork in the cloud ».

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Claude Cowork and chat in one conversation](https://claude.com/docs/cowork/overview.md) : page principale.
- [Schedule recurring tasks](https://claude.com/docs/cowork/scheduled-tasks.md) : créer et gérer les tâches programmées.
- [Set up and manage the new unified Claude experience for your Team organization](https://support.claude.com/en/articles/18342806) : réglages admin Team.
- [Set up and manage the new unified Claude experience for your Enterprise organization](https://support.claude.com/en/articles/17444462) : réglages admin Enterprise.
- [Install plugins](https://claude.com/docs/cowork/guide/plugins.md) : plugins dans Cowork.

## 2. Quand l'utiliser en équipe

- Une tâche programmée appelle un skill (« exécute tel skill ») au lieu de porter un long prompt : le process reste à un seul endroit, et l'équipe peut le lancer à la main.
- Une tâche programmée tourne par défaut dans le cloud, même ordinateur éteint. Avec un dossier local ou l'option « Require this computer », elle ne tourne que si l'ordinateur est allumé et Claude Desktop ouvert.
- Chaque exécution repart de zéro : tout ce dont la tâche a besoin doit figurer dans ses instructions ou dans le skill qu'elle appelle.

## 3. Pièges et retours terrain

- Une tâche programmée appartient au compte qui la crée, consomme ses quotas et n'alerte pas en cas d'échec. Réserve-la aux routines individuelles ; un process d'entreprise vit dans un skill partagé.
- Créée depuis une conversation, une tâche démarre en mode Auto si l'organisation le permet : elle utilise les outils sans demander. Édite-la pour la passer en Manual.
- Si un connecteur est réglé sur « Always ask », la tâche peut rester bloquée en attente ou se terminer sans cet outil.
- La doc déconseille de programmer des tâches qui touchent des fichiers sensibles, envoient des messages en ton nom ou font des achats.
- Supprimer une tâche peut aussi supprimer les sessions qu'elle a créées.
