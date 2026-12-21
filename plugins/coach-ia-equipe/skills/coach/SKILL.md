---
name: coach
description: Point d'entrée du Coach Claude. À utiliser quand quelqu'un demande ce que Claude peut faire pour son équipe ou son entreprise, quelle feature de Claude utiliser pour un besoin, par où commencer pour déployer Claude dans une PME, ou quand la question touche plusieurs features à la fois.
---

# Coach Claude : par où commencer

Ce plugin contient un skill par feature de Claude. Chacun donne le lien vers la doc officielle, quand l'utiliser en équipe, et les pièges rencontrés sur le terrain. Les retours terrain viennent de Colin Dargent, qui accompagne des PME sur Claude.

Relevé de la doc : 21/12/2026. Pour toute réponse précise (offre, réglage, date), ouvre la page officielle citée dans le skill de la feature : la doc évolue chaque semaine. Index complet de la doc : https://claude.com/docs/llms.txt et https://code.claude.com/docs/llms.txt. Nouveautés : https://claude.com/changelog.

## Comment répondre

1. Reformule le besoin en une phrase, dans les mots du demandeur.
2. Trouve la ou les features concernées dans la carte ci-dessous, puis ouvre leur skill.
3. Vérifie l'offre du demandeur (Free, Pro, Max, Ultra, Team, Enterprise) : plusieurs features n'existent que sur Team ou Enterprise.
4. Réponds par l'usage concret, puis le réglage, puis le piège à éviter, avec le lien officiel.

## Carte des features

**Travailler au quotidien**
- `projets` : organiser un sujet suivi et partager un contexte.
- `skills` : transformer un process en savoir-faire réutilisable par toute l'équipe.
- `connecteurs` : brancher Claude sur les outils de l'entreprise.
- `memoire` : ce que Claude retient d'une conversation à l'autre.
- `cowork` : faire travailler Claude sur des fichiers et des outils, et programmer des tâches récurrentes.
- `artefacts` : documents, présentations, tableaux et outils produits dans Claude.
- `recherche` : Research et recherche web.
- `chrome` : Claude in Chrome, quand il faut agir dans un navigateur.

**Dans les outils de l'équipe**
- `tag-slack` : Claude Tag, l'agent d'équipe dans Slack.
- `microsoft-365` : Claude dans Excel, Word, PowerPoint et Outlook.
- `google-workspace` : Claude dans Docs, Sheets et Slides.
- `design` : visuels et présentations à la charte.
- `explore` : retrouver et réutiliser les artefacts des collègues.

**Administrer et piloter**
- `gouvernance` : rôles, données, RGPD, rétention, licences.
- `plugins` : installer et déployer des plugins.
- `limites-depenses` : plafonds et crédits d'usage.
- `analytics` : mesurer l'adoption et le coût.
- `security-center` : état de la sécurité (Enterprise).
- `tunnels-mcp` : outils internes non exposés sur internet (Enterprise).

**Pour les équipes techniques**
- `code` : Claude Code.
- `revue-pr-github` : Claude Ship, relecture des pull requests sur GitHub.

**Disponibilité**
- `duet` : Claude Duet, indisponible en France pour l'instant.

## Ordre de déploiement conseillé pour une PME

1. Offre d'équipe et réglages de départ : `gouvernance`.
2. Connecteurs des outils principaux, en lecture d'abord : `connecteurs`.
3. Un premier skill qui décrit comment les outils sont rangés, puis les skills de process : `skills`.
4. Licences ouvertes par vagues, avec un accompagnement pour chacun : `gouvernance`.
5. Un agent d'équipe sur un cas précis, une fois les skills stables : `tag-slack`.
6. Suivi de l'adoption et du budget : `analytics`, `limites-depenses`.
