---
name: tag-slack
description: Claude Tag, Claude dans Slack (mention @Claude dans un canal, agent d'équipe). À utiliser quand quelqu'un veut installer Claude dans Slack, monter un agent de questions-réponses pour une équipe, régler son budget, ses connecteurs ou ses droits, ou comprendre pourquoi l'agent ne réagit pas.
---

# Claude Tag (Claude dans Slack)

N'importe qui dans un canal Slack confie une tâche à Claude en le mentionnant (@Claude). Claude suit ses étapes dans le fil et y rend le résultat, visible de toute l'équipe.

- **Offres :** Team et Enterprise, GA depuis le 08/12/2026. Pas sur Free, Pro, Max ou Ultra, ni via un fournisseur tiers. Microsoft Teams est annoncé « coming soon ».
- **Réglages admin :** claude.ai/admin-settings/claude-tag (Owner) : activation, messages privés, modèle, puis « Claude's access » (Bundles, connecteurs, skills et plugins, canaux). Plafond : claude.ai/admin-settings/usage/claude-tag.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Work with Claude Tag](https://claude.com/docs/claude-tag/overview) : page principale.
- [Set up Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview) : installation par l'admin.
- [Set a spend limit](https://claude.com/docs/claude-tag/admins/set-spend-limit) : budget.
- [Restrict where Claude Tag operates](https://claude.com/docs/claude-tag/admins/restrict-access) : périmètre et droits.
- [Security and data handling](https://claude.com/docs/claude-tag/concepts/security-and-data) : sécurité.
- [What Claude Tag remembers](https://claude.com/docs/claude-tag/users/memory) : mémoire par canal.

## 2. Quand l'utiliser en équipe

- Pars d'un cas précis, par exemple les questions répétitives d'une équipe à ses experts, dans un canal dédié. Les collègues sans licence Claude y ont accès : le travail en canal est facturé à l'usage, sur le solde de l'organisation.
- Déploie en trois temps : un canal de test à deux, le canal de l'équipe cible, puis les autres équipes une fois la première version stable.
- Dans un canal, Claude agit avec ses propres comptes de service, et tout le monde y a le même accès. Fais créer ces comptes par l'entreprise, avec le minimum de droits : l'agent survit au départ de la personne qui l'a installé.

## 3. Pièges et retours terrain

- L'installation demande un admin Slack et un Owner Claude au même moment : le code d'appairage expire en 15 minutes. Cale un créneau commun.
- En mode « réponse sur mention seule », Claude ne voit pas les messages qui ne le mentionnent pas, comme la validation d'un expert. Prévois la validation autrement, par une réaction emoji par exemple.
- Dans un canal partagé avec une autre entreprise, Claude perd sa mémoire, ses skills et ses routines. Consultant externe, il te faut un compte membre dans le Slack de ton client.
- Ajoute aux sites autorisés le domaine d'où se téléchargent les pièces jointes de tes outils, sinon Claude les ignore sans le dire.
- Claude Tag a son propre plafond, distinct des crédits d'usage, et les crédits API ne le financent pas. Sur Team, rien ne tourne sans crédits d'usage chargés. Plafond mensuel présélectionné : 2 500 dollars.
- Indisponible avec le ZDR, le chiffrement géré par le client (CMEK) ou la configuration HIPAA.
