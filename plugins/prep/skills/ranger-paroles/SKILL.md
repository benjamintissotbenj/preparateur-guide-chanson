---
name: ranger-paroles
description: "Met en forme un fichier de paroles (.txt ou .docx) dans 02-paroles : copie de l'original, en-tête, sections, lignes numérotées. Quand l'utilisateur fournit des paroles à ranger."
---

# Ranger un fichier de paroles

Tu mets en forme **un** fichier de paroles fourni par l'utilisateur et tu le ranges dans `guide-chanson-2027/02-paroles/`. Le format décrit ici est la **source de vérité** pour tout le plugin : les autres composants citent les paroles par numéro de ligne (`L12`, `L12-L15`) à partir de ces fichiers.

Ce skill est le seul composant autorisé à manipuler le texte des paroles, et uniquement pour mettre en forme le fichier de l'utilisateur. Ce rangement prépare tous les dossiers : il n'a pas à être rattaché à un élément particulier du plan du guide.

## Règles absolues

- Ne jamais corriger, compléter, traduire ni « améliorer » les paroles. Orthographe, ponctuation, majuscules, argot, fautes apparentes : tout reste tel quel.
- Ne jamais inventer une information : titre, artiste, année, source, repère. Ce qui n'est pas dans le fichier ni donné par l'utilisateur vaut `à compléter`. Ne complète pas avec tes propres connaissances, même si tu crois reconnaître la chanson.
- Ne jamais écraser un fichier existant (ni dans `_brut/`, ni un fichier rangé) sans accord explicite.
- Ne jamais recopier de paroles dans le rapport ni dans ta réponse à l'utilisateur : cite seulement des numéros de ligne.
- Réponses courtes, une seule question à la fois.

## Étapes

### 1. Lire la convention de nommage

Ouvre `02-paroles/_rapport-formatage.md`. S'il existe et contient une section `## Convention de nommage`, applique la convention qui y est écrite. Sinon, applique la convention par défaut (étape 3).

Si l'utilisateur fixe une nouvelle convention dans la conversation, écris-la dans cette section (crée le fichier s'il n'existe pas, voir étape 9) **avant** de ranger, puis applique-la. Ne renomme pas les fichiers déjà rangés sans demande explicite.

### 2. Identifier le fichier et son format

- `.txt` : lis le texte. Si des caractères paraissent abîmés (ex. `Ã©` à la place de `é`), relis le fichier avec un autre encodage courant (Windows-1252). Si c'est toujours abîmé, garde le texte tel quel et signale-le.
- `.docx` : lis-le avec le skill docx s'il est disponible ; sinon avec python-docx ; sinon ouvre-le comme une archive zip et lis `word/document.xml` (un `<w:p>` = un paragraphe, un `<w:br/>` = un retour à la ligne simple). Si rien ne fonctionne, demande à l'utilisateur d'enregistrer le fichier en `.txt` depuis Word. Une ligne de paroles = un paragraphe Word **ou** un retour à la ligne simple à l'intérieur d'un paragraphe : sépare les deux. Note si le document contient des éléments que cette lecture a pu perdre (tableaux, zones de texte, colonnes, en-têtes ou pieds de page, notes, commentaires, modifications suivies, images).
- Texte collé dans la conversation : il sera enregistré tel quel dans `_brut/` à l'étape 4.
- Tout autre format (`.pdf`, `.odt`, `.rtf`, image, `.doc`…) : dis-le à l'utilisateur et arrête-toi. Ne devine pas le contenu. Tu peux lui dire qu'un `.txt` ou un `.docx` fonctionne.
- Fichier vide ou texte inexploitable : dis-le et arrête-toi.

### 3. Déterminer le repère et le titre (nom du fichier rangé)

Convention par défaut : `<repère>_<titre>.md`.

- **Repère** : le code que donne l'utilisateur ou la convention du rapport. Accepte tout code. Mets-le en majuscules, sans autre modification. Plusieurs chansons peuvent partager un repère : c'est le titre qui distingue les fichiers. Si l'utilisateur dit qu'une chanson n'a pas de repère, demande-lui quoi mettre à la place.
- **Titre** dans le nom : minuscules, sans accents, sans ponctuation (apostrophes supprimées sans espace : `Don't Stop` → `dont-stop`), mots séparés par des tirets, pas de tiret en début ou en fin.
- Sources acceptées, dans l'ordre : ce que dit l'utilisateur ; une indication explicite dans le nom du fichier d'origine ou dans son contenu (ligne « Titre : … », repère écrit en clair). Si tu l'as tiré du nom ou du contenu du fichier, note-le dans le rapport (« repère déduit du nom de fichier »).
- Si le repère ou le titre manque : pose **une** question à l'utilisateur (les deux à la fois si les deux manquent) et attends. Ne les invente pas.

Si le fichier `02-paroles/<nom>.md` existe déjà : demande à l'utilisateur s'il faut le remplacer, créer `<nom>_v2.md` à côté, ou annuler. N'écris rien, pas même dans `_brut/`, avant sa réponse.

### 4. Copier l'original dans `_brut/`

Avant toute mise en forme, copie le fichier **tel quel** (copie de fichier, pas de réécriture du texte) dans `02-paroles/_brut/`, en gardant son nom. Crée `_brut/` s'il manque. Pour un texte collé, enregistre-le tel quel dans `_brut/<repère>_<titre>.txt`, puis continue.

- Si `_brut/` contient déjà un fichier du même nom avec le même contenu : ne recopie pas, réutilise-le.
- Si le nom existe avec un contenu différent : ne l'écrase pas ; copie sous `<nom>_2.<ext>` (puis `_3`…).
- Si la copie à l'identique est impossible : arrête-toi et dis-le. Ne range rien sans copie de l'original.

Laisse le fichier d'origine à sa place : tu ne le supprimes ni ne le déplaces.

### 5. Construire l'en-tête

Renseigne uniquement ce que donnent le fichier ou l'utilisateur. Le reste vaut `à compléter`.

- `titre` : titre tel qu'écrit (avec majuscules et accents).
- `artiste`, `annee`, `source` (d'où viennent ces paroles : livret, site, transcription personnelle…).
- `original` : chemin de la copie dans `_brut/`.
- `range-le` : date du jour (AAAA-MM-JJ).
- `lignes` : nombre total de lignes numérotées.

Mets entre guillemets doubles toute valeur qui contient un deux-points, un `#` ou qui commence par un guillemet (ex. `titre: "Love: Part II"`), en écrivant `\"` pour un guillemet double intérieur.

Si une ligne du fichier d'origine sert uniquement d'information (ex. « Titre : … », « Artiste : … », mention de source), utilise-la pour l'en-tête et ne la numérote pas. Signale-le dans le rapport.

### 6. Repérer les sections (prudemment)

- Si le fichier indique explicitement les sections (`[Chorus]`, `Refrain :`, `Verse 2`, `Bridge`…), reprends-les en français : couplet 1, couplet 2…, refrain, pré-refrain, pont, intro, outro. Ces indications deviennent des titres de section et ne sont pas numérotées.
- Sinon, découpe selon les lignes vides du fichier. Nomme une strophe `Refrain (déduit)` seulement si elle revient au moins deux fois à l'identique. Toutes les autres : `Section n`, n étant la position de la strophe dans le morceau.
- En cas de doute : `Section n`. Jamais de libellé deviné.
- Si le fichier n'a ni indication ni ligne vide : une seule section, `Section 1`.

### 7. Numéroter les lignes

- Numérotation **continue sur tout le morceau** : L1, L2, L3… sans repartir à 1 à chaque section.
- Une ligne de texte du fichier d'origine = une ligne numérotée. Les lignes vides ne sont pas numérotées.
- Répétitions : chaque ligne répétée dans le texte est numérotée à chaque occurrence. Une mention comme `(x2)` ou `Refrain ×3` reste telle quelle sur sa ligne (ou comme indication de section) : tu ne développes pas la répétition. Signale-la dans le rapport.
- Chœurs, parenthèses, passages parlés, langues mélangées : ce sont des lignes comme les autres.
- Alignement : l'identifiant (`L1`, `L12`) est suivi d'espaces pour que le texte commence toujours à la même colonne dans tout le fichier (largeur du plus long identifiant + deux espaces). Pas de zéros devant les nombres : on cite `L7`, pas `L07`.
- Ligne illisible, tronquée, douteuse (mot manquant, caractère étrange, ligne qui semble appartenir à autre chose) : garde-la telle quelle à sa place, numérote-la, et liste-la dans la section `Signalements` du fichier et dans le rapport.

### 8. Écrire le fichier rangé

Écris `02-paroles/<nom>.md` exactement selon ce format :

~~~markdown
---
format: ranger-paroles/1
repere: <repère>
titre: <titre tel qu'écrit>
artiste: <artiste ou « à compléter »>
annee: <année ou « à compléter »>
source: <source ou « à compléter »>
original: _brut/<nom du fichier d'origine>
range-le: <AAAA-MM-JJ>
lignes: <nombre total de lignes numérotées>
---

# <titre>

## <Section>

```
L1  <ligne>
L2  <ligne>
```

## <Section suivante>

```
L3  <ligne>
```

## Signalements

- <Ln : nature du doute> (ou « Aucun. »)
~~~

Points fixes :

- La ligne `format: ranger-paroles/1` permet aux autres composants de reconnaître un fichier déjà rangé. Ne la change pas.
- Chaque section est un titre `##` suivi d'un bloc délimité par trois accents graves (les lignes restent ainsi séparées et alignées à l'affichage).
- La section `## Signalements` est toujours la dernière. Elle ne contient aucune parole, seulement des numéros de ligne et la nature du problème.

Exemple avec des paroles **inventées** :

~~~markdown
---
format: ranger-paroles/1
repere: C09
titre: Paper Lanterns
artiste: à compléter
annee: à compléter
source: à compléter
original: _brut/paper lanterns.docx
range-le: 2026-11-26
lignes: 11
---

# Paper Lanterns

## Couplet 1

```
L1   We folded boats from yesterday's news
L2   And sailed them down the gutter blues
L3   Nobody waved, nobody knew
```

## Refrain

```
L4   Paper lanterns, paper lanterns
L5   Light the way back home
L6   Paper lanterns, paper lanterns
L7   We don't walk alone (x2)
```

## Section 3

```
L8   Rain on the window, rain on the ???
L9   Counting the minutes till the morning
```

## Refrain

```
L10  Paper lanterns, paper lanterns
L11  Light the way back home
```

## Signalements

- L7 : répétition indiquée « (x2) », non développée.
- L8 : fin de ligne illisible dans l'original, conservée telle quelle.
- Section 3 : aucune indication dans l'original, libellé neutre.
- Le second refrain est plus court que le premier : conservé tel quel.
~~~

### 9. Compléter le rapport

Si `02-paroles/_rapport-formatage.md` n'existe pas, crée-le avec la structure ci-dessous. Elle est identique au modèle `_rapport-formatage.md` installé par `/prep:initialiser` : les deux doivent rester alignés.

```markdown
# Rapport de formatage des paroles

> Tenu à jour au rangement des paroles de `02-paroles/`. On signale ce qui manque ; on n'invente rien. Aucune parole n'est recopiée ici.

## Convention de nommage

`<repère>_<titre>.md` : titre en minuscules, mots séparés par des tirets, sans accents ni ponctuation.

Dans la v0 du guide, le repère est la lettre du pack suivie de deux chiffres (ex. `C09`), mais tout autre code est accepté.

Vous pouvez modifier cette convention : elle s'appliquera aux prochains fichiers rangés.

## Passes

Récapitulatif de chaque passe complète, le plus récent en haut (`### Passe du AAAA-MM-JJ`).

## Journal

Colonne « Fichier produit » : `rangé : <fichier>`, `en attente : <question>` ou `non rangé : <raison>`.

| Date | Fichier source | Fichier produit | Manques / signalements |
| --- | --- | --- | --- |
```

`## Journal` est la dernière section : ajoute une ligne à la fin du fichier (n'efface rien). Date ; nom du fichier d'origine (ou « texte collé ») ; `rangé : <fichier produit>`, `en attente : <question>` ou `non rangé : <raison>` ; en quelques mots ce qui manque (artiste, année, source…) et les signalements (numéros de ligne seulement, aucune parole).

### 10. Répondre à l'utilisateur

En deux ou trois phrases : le fichier produit, le nombre de lignes, ce qui manque, les signalements éventuels et, pour un `.docx`, l'avertissement de mise en page seulement si tu as noté des éléments perdus à l'étape 2. Aucune parole citée. Ne propose pas de ranger d'autres fichiers.

## Quand l'agent `formateur-corpus` t'applique en lot

Il ne pose pas de question fichier par fichier. Si une information bloquante manque (repère, titre) ou si le fichier rangé existe déjà (étape 3) : ne range pas ce fichier, ne copie rien dans `_brut/`, inscris-le « en attente » dans le journal avec la question à poser, et passe au suivant. L'agent regroupe les questions en fin de lot. Les éléments de mise en page perdus vont dans la colonne signalements du journal ; l'avertissement n'est donné qu'une fois, dans le récapitulatif de l'agent.
