# Préparateur du guide chanson

Plugin Cowork (`prep`) qui cadre la préparation d'un guide pour construire des séances d'anglais en IUT à partir de chansons.

## Installation (Cowork, une seule fois)

1. Dans l'application Claude, onglet **Cowork** : **Customize → Plugins → Add marketplace**.
2. Saisir `benjamintissotbenj/preparateur-guide-chanson`, valider, puis installer le plugin **prep**.
3. Créer un projet Cowork « Guide chanson » et coller le contenu de [`instructions-projet-cowork.md`](instructions-projet-cowork.md) dans ses instructions.
4. Dans ce projet, lancer `/prep:initialiser` pour créer le dossier de travail.

Les mises à jour du plugin arrivent par **Check for updates** sur la marketplace. Elles ne modifient jamais le dossier de travail.

## Commandes

- `/prep:initialiser` : crée ou complète le dossier de travail.
- `/prep:point` : sujets ouverts et dernière entrée du journal.
- `/prep:dossier <chanson>` : prépare le dossier d'une chanson rangée.
- `/prep:atelier [point]` : discute et tranche un point de méthode.
- `/prep:relire <fichier>` : avis d'un collègue, avis d'un étudiant, ou grille de qualité.
- `/prep:ranger-paroles` : met en forme un fichier de paroles.
- `/prep:tri-corpus` : trie les archives ChatGPT et la v0.
- `/prep:redaction-guide` : aide à structurer ou resserrer une page du guide.

Les assistants `formateur-corpus`, `testeur`, `collegue-iut` et `etudiant-iut` ne se tapent pas : Claude les lance lui-même quand il en a besoin.

## Contenu

Voir [`docs/conventions.md`](docs/conventions.md) pour l'organisation et les règles communes.
