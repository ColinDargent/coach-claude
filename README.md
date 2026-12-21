# Coach Claude

Un plugin Claude qui transforme ton agent en conseiller interne sur Claude. Pour chaque feature, il sait où se trouve la doc officielle, quand l'utiliser en équipe, et quels pièges éviter. Il est pensé pour les dirigeants et les équipes de PME qui veulent tirer parti de Claude sans lire toute la documentation.

## Ce qu'il contient

Un skill par feature de Claude, plus un skill de gouvernance et un skill d'orientation (`coach`). Chaque skill suit la même structure :

1. **Lien doc officielle** : la page à ouvrir en premier, et les pages secondaires utiles.
2. **Quand l'utiliser en équipe** : les usages qui marchent, les offres et les réglages.
3. **Pièges et retours terrain** : ce qui coince en vrai, tiré de l'accompagnement de plus de dix entreprises sur Claude.

Features couvertes : Projets, Skills, Connecteurs, Mémoire, Cowork et tâches programmées, Artefacts, Research et recherche web, Claude in Chrome, Claude Tag (Slack), Claude for Microsoft 365, Claude for Google Workspace, Claude Design, Explore, Plugins, Limites de dépenses, Analytics d'usage, Security Center, Tunnels MCP, Claude Code, Claude Ship, Claude Duet. Plus la gouvernance (rôles, données, RGPD, licences).

## Installer

**Dans Claude (claude.ai ou l'application de bureau)**
1. Vérifie que l'exécution de code est activée : Settings > Capabilities (ou « Create and edit files »).
2. Ouvre **Plugins** dans la barre latérale (ou **Customize > Plugins**).
3. **Add > Add marketplace**, puis saisis `ColinDargent/coach-claude`.
4. Installe le plugin **Coach Claude**.

Autre voie : télécharge le zip du plugin dans les [Releases](https://github.com/ColinDargent/coach-claude/releases), puis **Add > Upload plugin**.

**Pour toute une organisation (admin Team ou Enterprise)**
La synchronisation GitHub de l'organisation n'accepte que les dépôts privés. Télécharge le zip dans les [Releases](https://github.com/ColinDargent/coach-claude/releases), puis **Organization settings > Plugins & skills > Add > Upload a plugin**.

**Dans Claude Code**
```
/plugin marketplace add ColinDargent/coach-claude
/plugin install coach-ia-equipe@coach-ia-equipe
```

## Utiliser

Pose ta question normalement : « comment je partage un skill à mon équipe ? », « Claude dans Slack, ça coûte combien ? », « par où commencer pour déployer Claude chez nous ? ». Claude ouvre le bon skill tout seul.

## Tenu à jour

La doc de Claude change chaque semaine. Chaque skill porte la date du dernier relevé et demande à Claude de vérifier la page officielle avant d'affirmer une offre ou un réglage. Les nouvelles features et les nouveaux retours terrain sont ajoutés au fil de l'eau : voir le [journal des versions](CHANGELOG.md).

## Auteur

Colin Dargent, consultant IA, accompagne des PME dans leur adoption de Claude ([forward-ai.fr](https://www.forward-ai.fr)).

Ce plugin n'est ni édité ni validé par Anthropic. Claude est une marque d'Anthropic.

Licence MIT.
