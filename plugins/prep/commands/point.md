---
description: Point d'étape - affiche les sujets ouverts et la dernière entrée du journal de bord, puis demande quel point traiter.
---

Fais un point d'étape dans le dossier de travail `guide-chanson-2027/` (le dossier ouvert s'il porte ce nom, sinon celui qu'il contient ; s'il n'existe pas, dis que `/prep:initialiser` le crée et arrête-toi).

Précision éventuelle (peut être vide) : $ARGUMENTS

1. Lis `00-pilotage/sujets.md` et affiche les sujets **non cochés**, numérotés, tels qu'ils sont écrits, sans commentaire.
2. Lis `00-pilotage/journal-de-bord.md` et affiche sa **dernière entrée** (la plus récente, en haut de la section « Entrées ») telle quelle. S'il n'y en a pas, dis-le en une ligne.
3. Demande quel point l'utilisateur veut traiter. **Un seul.**

Si `sujets.md` ou `journal-de-bord.md` manque, dis-le en une ligne et continue.

Ne modifie aucun fichier. Ne propose rien d'autre : ni priorité, ni prochaine action, ni production.
