---
name: limites-depenses
description: Limites de dépenses de Claude (spend limits, usage credits, extra usage, plafonds par service). À utiliser quand quelqu'un veut maîtriser le budget Claude de son équipe, poser un plafond mensuel, comprendre pourquoi un agent s'est mis en pause, ou gérer les dépassements d'un utilisateur intensif.
---

# Limites de dépenses (spend limits)

Un plafond mensuel sur ce que l'organisation accepte de payer au-delà de l'usage compris dans les abonnements, avec des crédits d'usage (usage credits) chargés à l'avance.

- **Offres :** Team et Enterprise au siège, Pro, Max et Ultra, et Enterprise facturé à l'usage, chacun avec son article.
- **Réglage admin (Team) :** Organization settings > Usage, activer les usage credits, puis « Adjust limit » pour le plafond mensuel de l'organisation.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Manage usage credits for Team and seat-based Enterprise plans](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans) : page principale pour une PME en Team.
- [Manage usage credits for paid Claude plans](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) : Pro, Max et Ultra.
- [Claude Enterprise consumption guide](https://support.claude.com/en/articles/14782391) : Enterprise facturé à l'usage.
- [Manage groups and group spend limits on Enterprise plans](https://support.claude.com/en/articles/13799932) : plafonds par groupe.

## 2. Quand l'utiliser en équipe

- Pour augmenter le forfait d'une personne, demande le projet prioritaire qui le justifie et une date de retour au forfait normal.
- Plafond atteint : les crédits sont suspendus jusqu'à la fin du mois, et le membre garde ce que son siège inclut.

## 3. Pièges et retours terrain

- Claude Tag a son propre plafond, distinct des crédits d'usage, et les crédits API ne le financent pas. Relève les deux ensemble, sinon l'agent se met en pause.
- Couper les usage credits n'arrête pas les autres services facturés (Code Review, Claude Tag) : mets leur plafond à 0 dollar dans la section Services de la page Usage.
- Les plafonds par membre ne sont pas ouverts à toutes les organisations Team. Si la page affiche « Spend by org member » au lieu de « Spend limits by user », seul le plafond global est disponible.
- Les crédits expirent 12 mois après l'achat et ne sont pas remboursables.
