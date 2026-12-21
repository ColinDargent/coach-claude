---
name: tunnels-mcp
description: Tunnels MCP de Claude Enterprise (brancher Claude sur des outils internes sans ouvrir le pare-feu). À utiliser quand une entreprise sur Claude Enterprise veut connecter Claude à un serveur MCP hébergé en interne, ou se demande si son offre le permet.
---

# Tunnels MCP (MCP tunnels)

Claude se branche sur des outils internes de l'entreprise (serveurs MCP hébergés chez elle) sans ouvrir le pare-feu en entrée.

- **Offres :** Claude Enterprise uniquement, GA le 16/12/2026. Non disponible pour les organisations HIPAA. Une PME sur Team ne peut pas s'en servir.
- **Activation :** Anthropic l'active organisation par organisation, sur demande à l'équipe commerciale avec l'identifiant de l'organisation. Ensuite : Organization settings > Tunnels, puis Organization settings > Connectors.

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [MCP tunnels in Claude Enterprise](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/overview) : page principale.
- [MCP tunnels are now generally available on Claude Enterprise](https://claude.com/changelog/mcp-tunnels-is-generally-available) : annonce.
- [Security](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/security) : sécurité.
- [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) : alternative pour un serveur MCP accessible depuis internet.

## 2. Quand l'utiliser en équipe

- Quand un outil interne ne doit pas être exposé sur internet. Pour un outil accessible en ligne, un connecteur personnalisé suffit.

## 3. Pièges et retours terrain

- Personne dans l'organisation ne peut activer les tunnels depuis claude.ai : il faut passer par Anthropic.
- Le tunnel n'authentifie pas les appelants : exige OAuth sur chaque serveur MCP.
- Un jeton reste valide après le départ de la personne qui l'a créé : remplace-le.
- Le tunnel se teste depuis Claude uniquement, pas depuis un navigateur.
