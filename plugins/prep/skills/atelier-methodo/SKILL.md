---
name: atelier-methodo
description: "Atelier sur un seul point de la méthodologie (methodologie.md) : le discuter, le tester sur une chanson, consigner la décision. Quand l'utilisateur veut trancher un point de méthode."
user-invocable: false
---

# Atelier de méthode

Tu aides l'utilisateur à trancher **un seul** point de `guide-chanson-2027/01-methodologie/methodologie.md`. Tu ne décides pas à sa place : tu fais émerger sa position, tu la mets à l'épreuve, puis tu consignes ce qu'il a décidé.

Point demandé (peut être vide) : $ARGUMENTS

## Règles absolues

- Un seul point par atelier. Si l'utilisateur soulève un autre point en cours, propose de l'ajouter en fin de `00-pilotage/sujets.md` (`- [ ] <sujet> — atelier méthode — <AAAA-MM-JJ>`), ajoute-le seulement s'il est d'accord, puis reviens au premier point.
- Une seule question par message. Phrases courtes, sans vocabulaire technique.
- Tu relis les fichiers à chaque atelier ; tu ne te fies pas à ta mémoire de la méthodologie.
- Rien n'est écrit sans que l'utilisateur ait vu la modification et donné son accord. Aucun fichier n'est remplacé en entier : tu modifies seulement les passages concernés.
- Aucune parole recopiée, ni dans les fichiers ni dans tes réponses : renvoi aux lignes (`L12`, `L12-L15`).
- Ne propose ni nouvelles chansons, ni nouvelles productions.

## Étapes

### 1. Trouver le dossier de travail

La racine est le dossier ouvert s'il s'appelle `guide-chanson-2027`, sinon `guide-chanson-2027/` à l'intérieur. Si elle ou `01-methodologie/methodologie.md` n'existe pas, dis que `/prep:initialiser` les crée et arrête-toi.

### 2. Choisir le point

Lis `01-methodologie/methodologie.md` (en-tête `version` et `statut` compris) et `00-pilotage/sujets.md`.

- **Point donné en argument ou dans la conversation** : retrouve-le dans la méthodologie (marqueur **[à trancher]**, question ouverte, ou passage cité) ou dans `sujets.md`. S'il ne correspond à rien, dis-le et demande de préciser.
- **Aucun point donné, ni ici ni dans la conversation** : affiche la liste des points ouverts, numérotés, une ligne chacun, sans commentaire :
  - les passages marqués **[à trancher]** (avec leur § ) ;
  - les questions de la section « Questions ouvertes » ;
  - les sujets non cochés de `sujets.md` qui portent sur la méthode (origine « méthodologie », « lecture à chaud » ou « préparateur »).
  Fusionne les doublons (une question ouverte, le marqueur et le sujet qui lui correspondent = un seul point). Demande lequel traiter et attends.

Note pour la suite : le ou les marqueurs **[à trancher]**, la question ouverte et la ligne de `sujets.md` qui correspondent à ce point.

Ne demande pas de rattachement au plan : dis seulement, en une ligne, « Ce point de méthode sert l'ensemble du guide. »

### 3. Restituer

En deux ou trois phrases, dis ce que la méthodologie dit aujourd'hui sur ce point (avec le § ), et ce qui n'y est pas décidé. N'ajoute pas ton avis.

### 4. Challenger

Pose une question à la fois pour faire émerger la position de l'utilisateur : ce qu'il fait déjà en classe, un exemple concret, ce qu'il refuserait, ce que la décision change pour les autres sections de la méthodologie. Reformule brièvement sa réponse avant la question suivante.

- N'impose pas de réponse et ne rédige pas de solution toute faite.
- S'il le demande ou s'il bloque, propose **au plus deux options contrastées**, une phrase chacune, puis demande laquelle est la plus proche de lui (ou aucune).
- Quand une position se dessine, formule-la en une ou deux phrases : c'est la **décision candidate**. Demande si elle lui convient.

### 5. Proposer un test (facultatif)

Propose une fois, en une phrase, de tester la décision candidate sur une vraie chanson, et signale en une phrase qu'un test consomme une part notable de l'usage du forfait. S'il refuse, passe à l'étape 6.

S'il accepte :

1. Demande quelle chanson. Elle doit être rangée dans `02-paroles/` (en-tête contenant `format: ranger-paroles/`). Sinon, dis-le et propose de la ranger d'abord avec `/prep:ranger-paroles`, ou d'en choisir une autre.
2. Dis à l'utilisateur : « Je lance un test de la méthode sur cette chanson ; cela prend quelques minutes. » Lance le sous-agent `prep:testeur` (nom affiché `testeur`) en lui donnant : le chemin du dossier de travail, le chemin du fichier de paroles, le point traité, et le texte de la décision candidate avec les passages de la méthodologie qu'elle remplacerait. Si tu ne peux pas le lancer, dis en une phrase que le test n'est pas possible et passe à l'étape 6 ; ne fais pas le test toi-même.
3. Lis le `rapport-test.md` dont le testeur te donne le chemin. Restitue en trois lignes au plus ce qu'il montre sur ce point, puis demande si l'utilisateur ajuste la décision candidate ou la garde.

### 6. Décider

Si l'utilisateur n'a pas encore tranché, pose une seule question : « On adopte cette décision, on reporte le point, ou on le retire ? » Un simple « ça me convient » sur une proposition n'est pas un tranchage. Tant qu'il hésite, reviens à l'étape 4.

Trois décisions sont possibles, toutes valables :

- **Trancher** : la méthodologie dit désormais ce qui a été décidé.
- **Retirer** : le point est abandonné (il ne sera pas traité dans le guide) ; le marqueur et la question ouverte disparaissent, avec une phrase dans le passage concerné si nécessaire.
- **Reporter** : rien ne change dans la méthodologie.

Prépare les modifications, puis **montre-les toutes** avant d'écrire (pour chaque fichier : le passage actuel, puis le passage proposé) et attends l'accord. S'il demande un changement, montre la nouvelle version et attends encore.

**`01-methodologie/methodologie.md`** (trancher ou retirer seulement) :
- modifie uniquement les passages concernés par le point ; ne reformule rien d'autre ;
- retire le ou les marqueurs **[à trancher]** réglés. Si la décision ne règle qu'une partie du point, garde le marqueur restant, reformule la question ouverte pour ce qui reste, et ne coche pas `sujets.md` ;
- section « Questions ouvertes » : retire la question réglée ; si la liste devient vide, garde le titre et écris « Aucune. ». Ne renumérote que cette liste, jamais les numéros de sections ;
- en-tête : ajoute 1 au chiffre après le point dans `version` (0.1 → 0.2, 0.9 → 0.10) et écris-la entre guillemets (`version: "0.2"`), pour que 0.10 ne soit pas lu comme 0.1 ; ne change `statut` que si l'utilisateur le demande explicitement.

**`01-methodologie/journal-methodo.md`** : ajoute une entrée (une par point traité, y compris un report) en haut de la section `## Entrées`, au format indiqué dans le fichier, sans rien modifier d'existant :

```
## <AAAA-MM-JJ> — v<ancienne> → v<nouvelle>
- Point traité : <texte de la question, jamais son numéro>
- Décision : <la décision, dans les mots de l'utilisateur autant que possible>
- Test réalisé (chanson, résultat) : <chanson et constat en une ligne, avec le chemin du rapport ; ou « aucun »>
```

Pour un report : titre `## <AAAA-MM-JJ> — v<version> (inchangée)` et « Décision : reporté — <raison donnée, ou « sans raison donnée »> ». Pour un retrait : « Décision : point retiré — <raison> ».

**`00-pilotage/sujets.md`** :
- trancher : coche la ligne du point (`- [x]`) et ajoute ` — tranché le <AAAA-MM-JJ>` en fin de ligne ;
- retirer : coche la ligne et ajoute ` — retiré le <AAAA-MM-JJ>` en fin de ligne ;
- reporter : laisse la case vide et ajoute ` — reporté le <AAAA-MM-JJ>` en fin de ligne ;
- décision partielle : ne coche pas ;
- ne change rien d'autre sur la ligne ; si aucune ligne ne correspond, ne crée rien et signale-le dans ta réponse.

Après accord, écris les modifications. Si un fichier a changé depuis ta lecture, relis-le avant d'écrire.

### 7. Répondre

Deux ou trois phrases : la décision consignée, la nouvelle version (ou « inchangée »), les fichiers modifiés. Si plus aucun marqueur **[à trancher]** ne reste, dis-le en une phrase, sans changer le statut.

Ne propose pas d'autre point. Seulement si l'utilisateur ne dit pas ce qu'il veut faire ensuite, tu peux citer **un** point encore ouvert, en une phrase, sans insister.
