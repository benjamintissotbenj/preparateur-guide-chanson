---
name: dossier-chanson
description: Prépare le dossier d'une chanson déjà rangée dans 02-paroles (fiche d'identité et parties) en suivant methodologie.md. Quand l'utilisateur demande le dossier d'une chanson.
user-invocable: false
---

# Préparer le dossier d'une chanson

Tu prépares le dossier d'**une** chanson dans `guide-chanson-2027/03-dossiers/`. La structure du dossier vient **uniquement** de `01-methodologie/methodologie.md`, relue à chaque exécution : ce fichier ne la décrit pas et tu ne t'appuies pas sur ta mémoire d'une exécution précédente. Si la méthodologie change, le dossier suit.

Chanson demandée (peut être vide) : $ARGUMENTS

## Règles absolues

- **Aucune parole dans le dossier**, ni dans ta réponse : pas un vers, pas un morceau de vers, pas une expression recopiée. Tu renvoies aux lignes du fichier rangé (`L12`, `L12-L15`) et tu décris en tes propres mots (en français pour la partie prof, en anglais pour une consigne élève si la méthodologie le demande) ce qu'on y trouve : « le verbe au prétérit en L7 », « la question posée au refrain, L4-L5 ». Seule exception : si la méthodologie autorise explicitement de courtes citations (par exemple dans le lexique), applique ce qu'elle dit, dans les limites qu'elle fixe et dans le dossier seulement.
- Aucune information extérieure sur la chanson (artiste, année, contexte, sens « connu », clip) : seulement l'en-tête du fichier de paroles et ce que dit l'utilisateur. Sinon : `à compléter`.
- Ne jamais écraser un fichier existant. Ne rien écrire hors de `03-dossiers/`, `04-essais/` (variante) et `00-pilotage/journal-de-bord.md`.
- Phrases courtes, sans vocabulaire technique, une seule question à la fois. Ne propose jamais de faire d'autres chansons.

## Étapes

### 1. Trouver le dossier de travail et la chanson

1. La racine est le dossier ouvert s'il s'appelle `guide-chanson-2027`, sinon `guide-chanson-2027/` à l'intérieur. Si elle n'existe pas, dis que `/prep:initialiser` la crée et arrête-toi.
2. Si aucune chanson n'est donnée, ni ici ni dans la conversation, demande laquelle (titre ou repère) et attends.
3. Cherche dans `02-paroles/` (pas dans `_brut/`) le fichier `.md` dont le nom, le `titre` ou le `repere` de l'en-tête correspond. Un repère peut désigner plusieurs chansons : si plusieurs fichiers correspondent, demande lequel.
4. Le fichier est rangé seulement s'il commence par un en-tête contenant `format: ranger-paroles/`. Si aucun fichier rangé ne correspond (rien trouvé, ou seulement un original `.txt`/`.docx`), dis-le en une phrase, propose de le ranger d'abord avec `/prep:ranger-paroles`, et **arrête-toi**.

Le nom du dossier à produire est le nom de ce fichier sans `.md` (ex. `C09_paper-lanterns`).

### 2. Ne pas écraser un dossier existant

Si `03-dossiers/<nom>/` existe déjà (même incomplet), n'écris rien. Dis ce qu'il contient (noms de fichiers) et demande ce que l'utilisateur veut :

- compléter seulement les fichiers manquants (ceux que la méthodologie prévoit et qui n'existent pas encore) ;
- refaire une seule partie : laquelle ? Le fichier ne sera remplacé qu'après son accord explicite sur ce fichier précis ;
- créer une variante complète dans `04-essais/<nom>_variante-<AAAA-MM-JJ>/` (ajoute `-2`, `-3`… si ce nom existe) ;
- annuler.

Attends la réponse. Dans la suite, « le dossier cible » désigne l'emplacement choisi.

### 3. Rattacher au plan du guide

1. Lis `00-pilotage/plan-du-guide.md`.
2. Cherche l'élément du plan auquel ce dossier sert (partie, chapitre, chanson ou thème cité).
3. Si un élément correspond, retiens-le et cite-le en une ligne à l'utilisateur avant de produire.
4. Si le plan est vide, absent, ou si rien ne correspond : dis-le en une phrase et demande si on continue quand même. Attends. S'il continue, retiens « hors plan ».

### 4. Lire la méthodologie et en tirer la structure

Lis `01-methodologie/methodologie.md` en entier. Relève :

- l'en-tête du fichier : `version` et `statut` ;
- **ce que contient un dossier** : en général la section « Ce que contient un dossier ». C'est elle qui donne la fiche d'identité (liste de champs), s'il y en a une, et la liste des parties avec le contenu attendu de chacune ;
- **le cadre d'une séance** (durée, public, ingrédients, choix laissés aux étudiants, différenciation…) : en général la section « cadre d'une séance » ;
- les étapes de conception et le déroulé étudiant s'ils existent ;
- **les critères** d'un dossier réussi : en général la section « critères ». Lis aussi `00-pilotage/criteres-qualite.md` s'il existe ;
- tous les endroits marqués **[à trancher]** qui touchent le dossier.

Si ces titres ont changé, cherche les passages qui jouent ce rôle (une liste de parties ou de fichiers, une liste de champs d'identité, une durée et un public, une liste de critères). Si tu ne trouves pas de façon sûre ce que contient un dossier, dis-le, demande à l'utilisateur où le trouver dans la méthodologie et attends sa réponse : n'invente pas de structure.

Fichiers à produire, déduits de cette lecture :

- `fiche-identite.md`, seulement si la méthodologie prévoit une fiche d'identité ;
- un fichier par partie, nommé d'après le nom de la partie : minuscules, sans accents, mots séparés par des tirets (ex. « Élève » → `eleve.md`). Une partie ajoutée ou retirée dans la méthodologie ajoute ou retire un fichier.

### 5. Lire les paroles

Lis le fichier rangé : en-tête, sections, lignes numérotées, section `Signalements`. Relève ce que la méthodologie demande d'y chercher (formes de langue, indices pour vérifier une hypothèse, expressions réemployables, passages pour la première ou la deuxième écoute…), toujours sous forme de numéros de ligne. Tiens compte des signalements : ne t'appuie pas sur une ligne signalée douteuse sans le dire.

### 6. Rédiger

Avant de rédiger, si l'utilisateur n'a pas déjà donné ses choix pédagogiques dans la conversation, pose une seule question : « Avez-vous déjà en tête un objectif, une tâche ou un point de langue pour cette chanson ? » Attends sa réponse.

Pour chaque fichier, commence par l'en-tête ci-dessous. Mets une valeur entre guillemets doubles si elle contient un deux-points (souvent `plan` ou `partie`).

```markdown
---
chanson: <nom du fichier de paroles sans .md>
partie: <nom de la partie tel qu'écrit dans la méthodologie>
methodologie: <version>
plan: <élément du plan ou « hors plan »>
cree-le: <AAAA-MM-JJ>
---
```

Puis :

1. **Fiche d'identité** (si la méthodologie en prévoit une) : un champ par champ listé dans la méthodologie, dans le même ordre. Repère, titre, artiste viennent de l'en-tête des paroles (`à compléter` s'ils y valent `à compléter`). Les choix pédagogiques (objectif, destinataire, tâche, point de langue, niveau…) : reprends ceux que l'utilisateur a donnés. Seulement s'il a répondu non, propose-en, cohérents avec les paroles et le cadre de séance, chacun suivi de `(proposition à valider)` ; s'il n'en a donné qu'une partie, les autres restent `à compléter`. Pour un champ que la méthodologie laisse **[à trancher]**, écris `> [à trancher dans la méthodologie]` au lieu d'inventer.
2. **Chaque partie** : suis exactement le contenu attendu par la méthodologie pour cette partie, dans la langue qu'elle indique, en respectant le cadre de séance (durée, public, différenciation…). Renvoie aux lignes, jamais au texte (sauf autorisation explicite de la méthodologie, voir les règles).
3. **Partie ou élément marqué [à trancher]** : n'invente pas de contenu complet. Écris seulement ce que la méthodologie définit déjà (cadre, liens avec les autres parties), puis une ligne bien visible :
   `> [à trancher dans la méthodologie] <ce qui n'est pas décidé, en une phrase>`
   Tu peux ajouter au plus deux ou trois pistes courtes, présentées comme des questions, pas comme un contenu fini. Note chaque point rencontré.
4. **Critères** : relis le tout contre les critères relevés à l'étape 4. Si un critère n'est pas tenu et que tu ne peux pas le tenir sans inventer, écris dans la partie concernée `> [critère non tenu] <critère> : <pourquoi>`.

Si l'utilisateur a choisi de refaire une partie, ne rédige que ce fichier. S'il a choisi de compléter, ne rédige que les fichiers manquants.

Quand une partie contient à la fois un document pour les étudiants et son corrigé (par exemple fiche élève et corrigé de grammaire), place le corrigé après un titre `## Corrigé`, pour qu'on puisse distribuer ou faire relire la partie élève seule.

Crée le dossier cible s'il n'existe pas, puis écris les fichiers. Vérifie avant chaque écriture que le fichier n'existe pas (sauf remplacement accepté à l'étape 2).

### 7. Noter dans le journal de bord

Dans `00-pilotage/journal-de-bord.md`, n'efface et ne modifie rien d'existant. La ligne à ajouter :

`- Fait : dossier <nom> (<dossier cible>), méthodologie v<version>, <élément du plan ou « hors plan »>.`

- s'il y a déjà une entrée du jour `## <AAAA-MM-JJ>`, ajoute la ligne juste après la dernière ligne `- Fait :` de cette entrée ;
- sinon, crée l'entrée `## <AAAA-MM-JJ>` tout en haut de la section `## Entrées`, au format indiqué dans le fichier, avec cette ligne « Fait » ; laisse « Décision » vide sauf décision prise par l'utilisateur dans la conversation, et « Prochaine action » vide (c'est l'utilisateur qui la fixe).

Si le fichier n'existe pas, ne le crée pas : signale-le dans ta réponse.

### 8. Répondre

Réponse courte, sans parole citée :

- les fichiers créés ou remplacés (chemins) ;
- les points « à trancher » rencontrés, une ligne chacun ;
- les champs restés `à compléter` ou `(proposition à valider)`, en une ligne.

Si la méthodologie a `statut: en travail` et que tu as rencontré au moins un point « à trancher », termine par **une seule phrase**, sans insister : on peut en reprendre un en atelier de méthode (`/prep:atelier`), en citant le point qui te semble le plus bloquant pour ce dossier.

Rien d'autre : pas de résumé du contenu, pas de proposition d'autres chansons ni d'autres productions.
