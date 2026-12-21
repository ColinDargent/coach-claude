---
name: connecteurs
description: Connecteurs de Claude (Connectors, MCP, connecteurs personnalisés, annuaire). À utiliser quand quelqu'un veut brancher Claude sur un outil de l'entreprise (Drive, CRM, agenda, wiki), ouvrir un connecteur à l'équipe, comprendre pourquoi Claude « ne trouve rien », ou régler les autorisations de lecture et d'écriture.
---

# Connecteurs (Connectors)

Un connecteur branche Claude sur un outil de l'entreprise (agenda, Drive, CRM, outil de tickets) pour qu'il y lise des informations et y agisse avec le compte de l'utilisateur.

- **Offres :** toutes les offres pour l'usage. Sur Team et Enterprise, c'est un Owner qui ajoute le connecteur pour l'organisation.
- **Réglage admin :** Organization settings > Connectors. Chaque outil d'un connecteur se règle sur Always allow, Needs approval ou Blocked, pour toute l'organisation.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Get started with connectors](https://claude.com/docs/connectors/getting-started) : page principale.
- [Connectors directory](https://claude.com/docs/connectors/directory) : annuaire et demandes de connecteur sur Team.
- [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted) : connecteur personnalisé.
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) : réglages et gouvernance.
- [Set up Microsoft 365 for your organization](https://claude.com/docs/connectors/microsoft/365-setup) : cas Microsoft 365.

## 2. Quand l'utiliser en équipe

- Au début, laisse les écritures en confirmation manuelle pour voir ce que fait Claude. Passe un outil en « toujours autorisé » une fois le skill cadré.
- Sur Team, un membre sans droit voit un bouton « Request » : sa demande part aux Owners, qui l'activent ou l'écartent.
- Les connecteurs ajoutés dans claude.ai se retrouvent dans Claude Code quand on s'y connecte avec son compte Claude.

## 3. Pièges et retours terrain

- Un connecteur peut paraître branché alors qu'il est déconnecté. Quand Claude « ne trouve rien », vérifie d'abord la connexion.
- L'Owner ouvre le connecteur à l'organisation, puis chaque membre s'y connecte avec son propre compte. Vérifie-le avant d'annoncer qu'un skill partagé marche pour tout le monde.
- Seul un Owner ouvre un connecteur à l'organisation. Identifie le vrai Owner dès le départ : on suppose souvent à tort que c'est l'informaticien.
- Un connecteur lit tout ce que le compte relié voit. Vérifie la visibilité dans l'outil source avant de brancher : Claude peut citer à quelqu'un un échange qui ne lui était pas destiné.
- Si Claude passe par le navigateur alors qu'un connecteur existe, écris dans le skill qu'il doit passer par le connecteur. Le navigateur est lent et peut bloquer un collègue qui n'a pas les mêmes accès.
- Avant de promettre qu'un outil « se branche à Claude », vérifie l'abonnement souscrit à cet outil : certains éditeurs réservent les fonctions avancées de leur connecteur aux formules payantes.
- Le label « Verified » de l'annuaire n'est pas un audit de sécurité.
- Le transfert de fichiers par les connecteurs reste désactivé tant qu'un Owner ne l'active pas.
