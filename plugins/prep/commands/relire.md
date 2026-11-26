---
description: Relit un fichier du guide - avis d'un collègue d'IUT qui le découvre, ou vérification avec la grille de qualité.
argument-hint: "[fichier] [collègue | grille]"
---

Relis un fichier du dossier de travail `guide-chanson-2027/` (le dossier ouvert s'il porte ce nom, sinon celui qu'il contient ; s'il n'existe pas, dis que `/prep:initialiser` le crée et arrête-toi). Demande : $ARGUMENTS

1. Si aucun fichier n'est indiqué, demande lequel et attends.
2. Si la demande ne dit pas déjà quel type de relecture (« collègue », « avis » / « grille », « qualité », « critères »), pose **une seule** question : veut-il l'avis d'un collègue qui découvre le texte, ou la vérification avec la grille de qualité ? Attends.
3. Selon la réponse :
   - **Avis d'un collègue** : lance l'agent `prep:collegue-iut` en lui donnant le chemin du dossier de travail et du fichier (ou de la partie). Transmets son retour tel quel, sans le compléter. Présente les questions du collègue comme des pistes, pas comme des questions à traiter maintenant ; n'en pose aucune toi-même. Si l'agent ne peut pas être lancé, lis `${CLAUDE_PLUGIN_ROOT}/agents/collegue-iut.md` et suis-le toi-même, en n'utilisant que le fichier relu, pas ce que tu sais du reste du dossier.
   - **Grille de qualité** : utilise le skill `prep:revue-qualite` sur ce fichier. S'il ne peut pas être appelé directement, lis `${CLAUDE_PLUGIN_ROOT}/skills/revue-qualite/SKILL.md` et suis-le.

Si tu ne trouves pas le fichier à lire en repli, ne fais pas la tâche de mémoire. Dis seulement : « Le composant n'est pas disponible. Vérifiez que le plugin prep est activé dans Personnaliser → Plugins. » et arrête-toi.

Ne propose rien d'autre après la relecture.
