---
name: analytics
description: Analytics d'usage de Claude (tableau de bord d'adoption, dépenses, export CSV, Analytics API). À utiliser quand un dirigeant ou un admin veut savoir qui utilise vraiment Claude, mesurer l'adoption, suivre le coût d'un agent ou exporter les chiffres d'usage.
---

# Analytics d'usage

Un tableau de bord de l'adoption, des usages et du coût de Claude dans l'entreprise (claude.ai/analytics/overview).

- **Offres :** Team et Enterprise. Le volet « agentic work » est en bêta.
- **Accès :** menu des initiales > Analytics. Sur Team, Owners et Primary Owner seulement ; sur Enterprise, les Admins aussi, sauf la partie dépenses.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [View usage analytics for Team and Enterprise plans](https://support.claude.com/en/articles/12883420) : page principale.
- [Claude Code usage analytics](https://support.claude.com/en/articles/12157520-claude-code-usage-analytics) : volet Claude Code.
- [Analytics API](https://platform.claude.com/docs/en/manage-claude/analytics-api) : accès par programme (Enterprise).

## 2. Quand l'utiliser en équipe

- Suis le coût par question de ton agent : la dépense du mois divisée par le nombre de questions. Les premières semaines coûtent plus cher (tests, rodage).
- L'export CSV liste chaque personne et chaque modèle (requêtes, tokens, dépense), sur 90 jours au plus, avec un jour de décalage.

## 3. Pièges et retours terrain

- Sans API sur l'offre Team, relève la page d'analytics à la main dans un tableau de suivi.
- Enterprise au siège : le rapport de dépenses n'apparaît que si les usage credits sont activés, et ne couvre que le dépassement.
- L'Analytics API n'est activable que par le Primary Owner, dans Organization settings > API.
