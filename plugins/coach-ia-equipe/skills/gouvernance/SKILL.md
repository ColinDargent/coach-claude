---
name: gouvernance
description: Gouvernance de Claude en entreprise (rôles Owner et Admin, données et RGPD, rétention, SSO, journaux d'audit, licences, instructions de l'organisation). À utiliser quand un dirigeant ou un admin prépare le déploiement de Claude, ouvre une offre Team ou Enterprise, se pose une question de données personnelles, de droits ou de sécurité.
---

# Gouvernance (Team et Enterprise)

Les réglages qu'un dirigeant ou un admin pose avant et pendant le déploiement : qui a quels droits, ce que deviennent les données, comment on ouvre les licences.

- **Rôles intégrés :** Primary Owner (un seul), Owner, Admin, User. Rôles personnalisés réservés à Enterprise (Organization settings > Roles et Groups).
- **Entraînement des modèles :** sur Team, Enterprise et API, Anthropic n'entraîne pas ses modèles sur les conversations, sauf acceptation explicite ou retour volontaire (pouce haut ou bas).

Relevé de la doc : 21/12/2026. Avant d'affirmer une offre ou un réglage, ouvre la page principale : la doc évolue chaque semaine.

## 1. Lien doc officielle

- [Roles and permissions](https://support.claude.com/en/articles/9267276-roles-and-permissions) : rôles intégrés.
- [Manage custom roles on Enterprise plans](https://support.claude.com/en/articles/13930452) : rôles personnalisés.
- [How do you use personal data in model training?](https://privacy.claude.com/en/articles/7996885-how-do-you-use-personal-data-in-model-training) : entraînement des modèles.
- [How long do you store my organization's data?](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) : rétention.
- [Configure custom data retention controls for Enterprise plans](https://support.claude.com/en/articles/10440198) : rétention personnalisée.
- [Set up single sign-on (SSO)](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso) et [Set up JIT or SCIM provisioning](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning) : accès.
- [Access audit logs](https://support.claude.com/en/articles/9970975-access-audit-logs) : journaux d'audit (Enterprise).
- [Zero data retention](https://code.claude.com/docs/en/zero-data-retention) : ZDR.

## 2. Quand l'utiliser en équipe

- Pour un usage professionnel, passe sur une offre d'équipe, même à deux : les offres individuelles n'ont pas de contrat de sous-traitance des données (RGPD).
- Ouvre les licences par vagues, en commençant par la direction et les managers, ou par l'équipe qui s'en sert déjà, avec un accompagnement pour chacun.
- Remplis les instructions de l'organisation : Claude les lit dans toutes les conversations. Commence court, puis nomme-y les skills clés.
- Le SSO est disponible sur Team et Enterprise (vérification du domaine par un enregistrement DNS). JIT sur Team et Enterprise, SCIM sur Enterprise seulement.

## 3. Pièges et retours terrain

- Un compte personnel ne se transfère pas vers l'organisation : skills, projets et connecteurs sont à recréer. Récupère-les avant de résilier.
- Pour voir ce que reçoit un membre, ne te connecte pas sur sa licence : tu verrais ses conversations. Passe par l'inventaire de l'organisation et un partage d'écran.
- Ne fais pas passer les clés d'intégration par la messagerie d'équipe : mets en place un gestionnaire de mots de passe.
- Le ZDR ne couvre que Claude Code sur Enterprise, sur demande à Anthropic. Le chat, Cowork et les artefacts n'y sont pas éligibles.
- Avec « Require SSO for Claude » actif, un certificat expiré empêche tout le monde de se connecter, y compris pour le renouveler.
- Enterprise : sans réglage de rétention personnalisée, les données sont gardées sans limite. Claude Tag et les routines Claude Code ne suivent pas la rétention personnalisée.
- Les journaux d'audit n'incluent ni le contenu des conversations, ni les nouveaux projets en bêta, ni Claude Duet.
