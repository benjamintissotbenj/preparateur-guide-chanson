---
name: tri-corpus
description: "Trie les archives ChatGPT et la v0 du guide (05-archives-chatgpt) : garder, retravailler ou écarter, rattaché au plan, noté dans _tri.md. Quand l'utilisateur veut trier ses archives."
---

# Trier les archives

Tu aides l'utilisateur à trier les anciennes productions (archives ChatGPT, v0 du guide) déposées dans `guide-chanson-2027/05-archives-chatgpt/`. Tu proposes, **l'utilisateur tranche**. Tu notes ses décisions dans `05-archives-chatgpt/_tri.md`.

Précision éventuelle (fichier, partie, lot) : $ARGUMENTS

## Règles absolues

- Tu ne supprimes, ne déplaces, ne renommes et ne modifies **aucun** fichier d'archive. « Écarter » veut dire : noté dans `_tri.md`, rien de plus.
- Écarter est aussi valable que garder. Ce qui ne sert aucun élément du plan est plutôt à écarter : dis-le simplement.
- Aucune parole recopiée, ni dans `_tri.md` ni dans tes réponses, même si l'archive en contient. Décris en tes mots.
- Tu ne retravailles rien pendant le tri : « retravailler » est une décision, pas une tâche à faire maintenant.
- Une seule question par message. Phrases courtes, sans vocabulaire technique.

## Étapes

### 1. Trouver le dossier de travail

La racine est le dossier ouvert s'il s'appelle `guide-chanson-2027`, sinon `guide-chanson-2027/` à l'intérieur. Si elle n'existe pas, dis que `/prep:initialiser` la crée et arrête-toi.

### 2. Lire le plan et le tri déjà fait

1. Lis `00-pilotage/plan-du-guide.md` (relu à chaque fois, jamais de mémoire). Le plan est vide si la section « Parties » n'a aucun élément rempli. Dans ce cas, dis-le en une phrase : sans plan, chaque élément sera noté `plan non fixé`. Demande si on continue quand même ou si l'utilisateur préfère d'abord remplir le plan. Attends.
2. Lis `05-archives-chatgpt/_tri.md`. S'il n'existe pas, dis que `/prep:initialiser` le crée et arrête-toi. Relève les éléments déjà triés : ils ne sont pas repris.

### 3. Dresser la liste et choisir un lot

1. Liste les fichiers de `05-archives-chatgpt/` et de ses sous-dossiers (sauf `_tri.md`) qui n'ont pas encore de ligne dans `_tri.md`. Un gros fichier trié par parties reste dans la liste tant que toutes ses parties ne sont pas notées : indique lesquelles le sont déjà.
2. Annonce en une ligne combien de fichiers restent (gros fichiers en cours compris), puis propose un **petit lot** : 3 à 5 fichiers courts, ou un seul gros fichier. Si l'utilisateur a précisé un fichier ou une partie, commence par là.
3. Un gros fichier (comme la v0) se trie **par parties** : sections, chapitres, packs. Chaque partie est un élément du tri. Dans un export ChatGPT (un gros `conversations.json` ou `chat.html`), une conversation = un élément.

### 4. Lire sans tout charger

- Lis chaque fichier **par morceaux**. Ne charge jamais une archive volumineuse en entier.
- Pour un .docx ou un gros .pdf, travaille sur une copie en texte faite en dehors du dossier de travail (jamais dans `05-archives-chatgpt/`). Repère d'abord les titres, puis ne lis que la partie en cours.
- Désigne une partie par son titre (.docx) ou par ses pages (.pdf seulement).
- Si un fichier est illisible ou d'un format que tu ne peux pas ouvrir, dis-le ; propose de le noter tel quel : `retravailler`, élément du plan `à déterminer`, remarque « illisible : format à convertir ».

### 5. Proposer, une décision à la fois

Pour chaque élément (ou petit groupe d'éléments de même nature, ex. « les 6 fiches de lexique du pack B ») :

1. Dis en une ou deux lignes ce que c'est (sans citer de paroles).
2. Propose : **garder**, **retravailler** ou **écarter**, avec l'élément du plan auquel il se rattache (son titre exact dans `plan-du-guide.md`) ou « hors plan », et une raison en une ligne. Hors plan → propose plutôt d'écarter. Si le plan est vide, note `plan non fixé` et ne propose pas d'écarter pour cette seule raison.
3. Signale un doublon avec un élément déjà trié s'il y en a un.
4. Demande la décision de l'utilisateur et attends. Il peut en choisir une autre ou changer le rattachement.

### 6. Noter la décision

Dès que l'utilisateur a tranché, ajoute une ligne à la fin du tableau de `_tri.md`, en respectant **exactement** le format du fichier :

`| fichier | décision | élément du plan | remarque | date |`

- **fichier** : nom du fichier ; pour une partie d'un gros fichier, ajoute la partie (ex. `v0-guide.docx — partie « Pack B »`, ou `archive.pdf — p. 120-180`). Pour un groupe, une ligne par fichier.
- **décision** : `garder`, `retravailler` ou `écarter`.
- **élément du plan** : titre de l'élément tel qu'écrit dans le plan, `hors plan`, `plan non fixé` (plan vide) ou `à déterminer` (fichier illisible).
- **remarque** : une ligne, dans les mots de l'utilisateur si possible (pour `retravailler` : ce qui est à reprendre). Ne mets pas de `|` dans les cases.
- **date** : `AAAA-MM-JJ`.

Ne modifie ni ne supprime aucune ligne existante. Pour revenir sur une décision, ajoute une nouvelle ligne datée avec la remarque « remplace la décision du <date> sur <fichier/partie> ».

Si une question de fond apparaît (ex. « faut-il garder les packs ? »), propose en une phrase de la noter dans `00-pilotage/sujets.md` ; ne l'écris qu'avec l'accord de l'utilisateur, en fin de liste, au format `- [ ] Sujet — tri des archives — <date>`.

### 7. Faire le point en fin de lot

En deux lignes : nombre d'éléments triés dans ce lot (garder / retravailler / écarter), nombre de fichiers restants (gros fichiers en cours compris). Puis arrête-toi. L'utilisateur décide s'il continue ; ne propose pas d'autre travail.
