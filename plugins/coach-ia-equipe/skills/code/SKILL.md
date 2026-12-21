---
name: code
description: Claude Code (assistant de développement dans le terminal, l'éditeur, l'application de bureau ou le web). À utiliser quand quelqu'un se demande si son équipe a besoin de Claude Code, veut l'ouvrir à des développeurs, régler ses paramètres imposés par l'admin, ou comprendre ses données et sa facturation.
---

# Claude Code

Un assistant qui lit le code d'un projet, le modifie, lance des commandes et propose les changements. Il fonctionne dans le terminal, l'éditeur de code, l'application de bureau ou le navigateur.

- **Offres :** inclus dans chaque siège Team et dans les sièges Enterprise récents, et dans les offres Pro, Max et Ultra.
- **Réglages admin :** Organization settings > Claude Code > Managed settings (Owner et Primary Owner). Ils l'emportent sur ceux des utilisateurs.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Overview](https://code.claude.com/docs/en/overview) : page principale.
- [Use Claude Code with your Team or Enterprise plan](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan) : sièges et accès.
- [Configure server-managed settings](https://code.claude.com/docs/en/server-managed-settings) : réglages imposés par l'admin.
- [Data usage](https://code.claude.com/docs/en/data-usage) : entraînement, rétention, ZDR.
- [Use Claude Code with your Pro, Max, or Ultra plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) : offres individuelles.

## 2. Quand l'utiliser en équipe

- La plupart des métiers n'en ont pas besoin : le chat et Cowork partagent les mêmes connecteurs et skills. Choisis une interface pour l'équipe et fais tout dedans.
- Il sert quand on touche à du code, à un dépôt, ou à des outils qui ne se branchent qu'en local.
- Sous conditions commerciales (Team, Enterprise, API), Anthropic n'entraîne pas ses modèles sur le code ni sur les prompts. Rétention standard : 30 jours.

## 3. Pièges et retours terrain

- Dans Claude Code sur le web, les secrets rangés dans un environnement cloud ne servent que dans cet environnement : travaille dans un seul.
- Une variable `ANTHROPIC_API_KEY` présente sur le poste passe devant l'abonnement : l'usage est alors facturé au tarif API.
- Les réglages de l'admin ne s'appliquent pas à une session lancée avec une clé API Console ou via un fournisseur tiers (Bedrock, Vertex AI, Foundry).
- Les sessions restent en clair sur le poste, dans `~/.claude/projects/`, 30 jours par défaut.
