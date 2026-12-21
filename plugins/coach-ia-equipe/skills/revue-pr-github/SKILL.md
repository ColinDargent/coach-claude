---
name: revue-pr-github
description: Claude Ship (Code Review, PR Steward et Claude Approvals sur GitHub). À utiliser quand une équipe de développement veut faire relire ses pull requests par Claude, corriger automatiquement les tests en échec, automatiser une règle d'approbation, ou en maîtriser le coût.
---

# Claude Ship

Trois agents pour GitHub : Code Review relit les modifications de code proposées, PR Steward corrige les tests en échec et les retours de relecture, Claude Approvals applique une règle d'approbation écrite par l'équipe. La fusion reste soumise aux règles GitHub de l'entreprise.

- **Offres :** Team et Enterprise, dépôts GitHub uniquement, lancé le 23/11/2026. Code Review est en GA, PR Steward et Claude Approvals en bêta publique.
- **Réglages admin :** Organization settings > Claude Ship (Owner, ou permission « Claude Ship Admin » sur Enterprise) : activation par dépôt, niveau de relecture, plafonds de dépense, mode observation.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Claude Ship](https://code.claude.com/docs/en/claude-ship) : page principale.
- [Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) : lancement et facturation.
- [Set up Code Review](https://code.claude.com/docs/en/code-review-setup), [Set up PR Steward](https://code.claude.com/docs/en/pr-steward-setup), [Set up Claude Approvals](https://code.claude.com/docs/en/approvals-setup) : installation de chaque agent.
- [Merges without human review](https://code.claude.com/docs/en/approvals-github-rules) : risque de fusion sans humain.

## 2. Quand l'utiliser en équipe

- Pour une équipe qui développe sur GitHub. Une PME sans développeurs n'en a pas l'usage.
- Facturé aux tokens, sur les crédits d'usage, en plus du forfait.

## 3. Pièges et retours terrain

- PR Steward n'a aucun plafond de dépense tant qu'on n'en fixe pas.
- Couper les crédits d'usage n'arrête pas un agent déjà actif. Pour tout couper, éteins Approvals avant Code Review. Le mode observation d'Approvals est facturé.
- Avec l'auto-merge GitHub et une règle sans approbation humaine, une modification peut être fusionnée sans que personne n'intervienne.
- Indisponible avec le ZDR, la configuration HIPAA ou des clés de chiffrement gérées par le client.
