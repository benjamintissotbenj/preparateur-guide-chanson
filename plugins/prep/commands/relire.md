---
description: Relit un fichier du guide - avis d'un collègue d'IUT, avis d'un étudiant de BUT, ou vérification avec la grille de qualité.
argument-hint: "[fichier] [collègue | étudiant | grille]"
---

Relis un fichier du dossier de travail `guide-chanson-2027/` (le dossier ouvert s'il porte ce nom, sinon celui qu'il contient ; s'il n'existe pas, dis que `/prep:initialiser` le crée et arrête-toi). Demande : $ARGUMENTS

1. Si aucun fichier n'est indiqué, demande lequel et attends.
2. Si la demande ne dit pas déjà quel type de relecture (mots dits en dehors du nom du fichier : « collègue », « prof » / « étudiant », « élève » / « grille », « qualité », « critères »), pose **une seule** question : veut-il l'avis d'un collègue qui découvre le texte, l'avis d'un étudiant qui reçoit la fiche, ou la vérification avec la grille de qualité ? Si le fichier est manifestement destiné aux étudiants (par exemple `eleve.md`, une fiche élève, une page du guide étudiant), cite l'avis d'un étudiant en premier. Attends.
3. Selon la réponse :
   - **Avis d'un collègue** : lance l'agent `prep:collegue-iut` en lui donnant le chemin du dossier de travail et du fichier (ou de la partie). Si l'agent ne peut pas être lancé, lis `${CLAUDE_PLUGIN_ROOT}/agents/collegue-iut.md` et suis-le toi-même, en n'utilisant que le fichier relu, pas ce que tu sais du reste du dossier.
   - **Avis d'un étudiant** : il faut un niveau (A2, B1…). S'il est dans la demande, prends-le ; sinon, si la fiche d'identité du même dossier de chanson (`fiche-identite.md`) donne un seul niveau validé, prends-le et dis lequel ; sinon (à compléter, proposition à valider, plusieurs niveaux, pas de fiche), demande-le (une question) et attends. Lance ensuite l'agent `prep:etudiant-iut` en lui donnant le chemin du dossier de travail, du fichier (ou de la partie) et le niveau. Pour `grammaire.md` ou tout fichier qui contient aussi un corrigé, précise : partie élève seulement. Si l'agent ne peut pas être lancé, lis `${CLAUDE_PLUGIN_ROOT}/agents/etudiant-iut.md` et suis-le toi-même, en n'utilisant que le fichier relu, pas ce que tu sais du reste du dossier.
   - **Grille de qualité** : utilise le skill `prep:revue-qualite` sur ce fichier. S'il ne peut pas être appelé directement, lis `${CLAUDE_PLUGIN_ROOT}/skills/revue-qualite/SKILL.md` et suis-le.
4. Transmets le retour tel quel, sans le compléter ni poser de question.

Si tu ne trouves pas le fichier à lire en repli, ne fais pas la tâche de mémoire. Dis seulement : « Le composant n'est pas disponible. Vérifiez que le plugin prep est activé dans Personnaliser → Plugins. » et arrête-toi.

Ne propose rien d'autre après la relecture.
