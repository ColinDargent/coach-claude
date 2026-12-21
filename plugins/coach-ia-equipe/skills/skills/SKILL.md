---
name: skills
description: Skills dans Claude (création, partage, publication à l'organisation, réglages admin). À utiliser quand quelqu'un veut transformer un process en skill, partager un skill à son équipe, comprendre pourquoi un collègue ne voit pas un skill, ou régler la politique des skills sur Team ou Enterprise.
---

# Skills

Un skill est une fiche de savoir-faire (instructions, modèles, scripts) que Claude charge tout seul quand la demande correspond. Exemple : le format maison du reporting hebdomadaire.

- **Offres :** Free, Pro, Max, Ultra, Team et Enterprise. Exige l'exécution de code activée.
- **Réglages admin :** Organization settings > Plugins & skills > Policy : User-created skills, Publishing (Requires review, Open ou Off), Skill sharing, Share with groups et Scanning (Enterprise).

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) : page principale, usage et activation.
- [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) : création, format, limites, téléversement.
- [Provision and manage skills for your organization](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization) : administration, partage, publication.
- [Skills overview](https://claude.com/docs/skills/overview) : vue d'ensemble côté doc.

## 2. Quand l'utiliser en équipe

- Fais d'abord la tâche en entier avec Claude, vérifie le résultat, puis demande-lui « transforme ça en skill ». Pour un process à enjeu, valide-le deux fois à la main avant de le programmer.
- Pendant les tests, partage le skill directement aux deux ou trois personnes qui l'essaient. Publie-le à toute l'organisation une fois stable : un skill publié se republie à chaque modification.
- Mets dans le skill le chemin vers la source de vérité (Drive, wiki, base) plutôt que le document lui-même. Une seule mise à jour vaut alors pour tous les skills qui s'en servent.
- Le premier skill à partager en équipe décrit comment ton Drive ou ton wiki est rangé et nommé. Garde-le descriptif : des interdits glissés dedans bloquent ensuite les skills qui s'appuient sur lui.
- Fais un skill par type de livrable (rapport mensuel, devis), qui lit les objectifs et le modèle de chaque client là où ils sont rangés. Tu corriges la méthode à un seul endroit.
- Donne toujours une porte de sortie au skill : « si une information manque ou si une étape n'est pas claire, demande avant d'improviser ».
- Avant de déployer des skills à plusieurs, mettez-vous d'accord sur une organisation des dossiers et un nommage communs. Sans ça, il faut un skill par personne.

## 3. Pièges et retours terrain

- Un skill partagé ne se modifie que par la personne qui l'a créé. Si un collègue demande à Claude de l'améliorer, Claude en crée une copie et la bonne version se perd : nomme un propriétaire par skill.
- Après une publication, vérifie sur le poste d'un collègue qu'il voit bien le skill. Déployé par un Owner, il est actif pour tous ; publié par un membre, chacun doit l'activer lui-même.
- Teste chaque skill partagé depuis le compte d'un collègue. Un skill que tu as écrit peut supposer que c'est toi qui l'exécutes, et signer les mails à ton nom.
- N'ajoute pas une règle au skill à chaque remarque : chaque détail en plus peut le rendre moins efficace. Ajoute-la quand le problème revient.
- Au-delà de quelques dizaines de skills installés, Claude choisit moins bien lequel ouvrir. Fais l'inventaire régulièrement et désactive ce qui ne sert plus.
- Sans exécution de code activée, aucun skill ne fonctionne.
- Format : nom de 64 caractères au plus (minuscules, chiffres, tirets), description de 1 024 caractères au plus. C'est la description qui décide du déclenchement. Jamais de clé d'API dans un skill.
- Les skills personnels ne suivent pas lors du passage d'un compte individuel à une organisation : télécharge-les avant.
