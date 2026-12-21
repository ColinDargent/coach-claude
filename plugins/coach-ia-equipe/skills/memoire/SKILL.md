---
name: memoire
description: Mémoire de Claude (Memory, recherche dans les conversations passées, chats incognito). À utiliser quand quelqu'un se demande ce que Claude retient d'une conversation à l'autre, s'il faut activer la mémoire en équipe, comment l'isoler par projet, ou où garder le contexte qui doit durer.
---

# Mémoire (Memory)

Claude retient les informations utiles d'une conversation à l'autre, rangées en entrées qu'on peut relire et corriger. La recherche dans les conversations passées (« Search and reference chats ») complète la mémoire.

- **Offres :** activée par défaut sur Free, Pro, Max et Ultra. Sur Team et Enterprise, activée par défaut pour les organisations créées depuis le 31/10/2026, désactivée pour les plus anciennes.
- **Réglages :** Organization settings > Capabilities (Owners). Côté utilisateur : Settings > Your Claude, option « Generate memory from chats ».

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) : page principale.
- [Claude's memory is now a set of entries, not a daily summary](https://claude.com/changelog/memory-as-entries) : fonctionnement en entrées (10/07/2026).
- [Memory now works across chat and Cowork](https://claude.com/changelog/memory-across-chat-and-cowork) : mémoire commune au chat et à Cowork.
- [Use incognito chats](https://support.claude.com/en/articles/12260368-use-incognito-chats) : conversations hors mémoire.

## 2. Quand l'utiliser en équipe

- Ouvre une conversation par tâche. Un long fil coûte plus cher à chaque message, et Claude s'y souvient moins bien de ce qui compte.
- Chaque projet a sa propre mémoire. Pour isoler un projet du reste, désactive « Use account memory » dans ce projet.

## 3. Pièges et retours terrain

- Ne compte pas sur la mémoire intégrée pour ce qui doit durer : tu ne contrôles pas ce qu'elle retient et elle s'exporte mal. Garde le contexte dans tes outils, décrit par un skill.
- Les Owners ne peuvent ni activer la mémoire pour un membre, ni lire ses mémoires. Couper la mémoire au niveau de l'organisation ne supprime pas les entrées existantes.
- Les chats incognito ne vont pas en mémoire, mais sur Team et Enterprise ils restent accessibles aux Owners par l'export de données et suivent la politique de rétention.
- Les sujets sensibles (santé, politique, religion) sont exclus par défaut, et les numéros de pièce d'identité ou de compte bancaire ne sont jamais retenus.
