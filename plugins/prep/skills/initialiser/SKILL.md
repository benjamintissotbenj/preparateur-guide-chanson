---
name: initialiser
description: À lancer pour créer ou compléter le dossier de travail guide-chanson-2027 (dossiers et fichiers de départ), sans jamais remplacer un fichier existant.
disable-model-invocation: true
---

# Initialiser le dossier de travail

Tu prépares le dossier `guide-chanson-2027/` de l'utilisateur. Tu ne remplaces, ne fusionnes et ne modifies **aucun** fichier existant. Tu peux être relancé autant de fois que nécessaire : tu complètes seulement ce qui manque.

Parle à l'utilisateur en français, en phrases courtes, sans vocabulaire technique. Une seule question à la fois.

## Étape 1 — Trouver où travailler

1. Regarde le nom du dossier de travail ouvert dans Cowork.
   - S'il s'appelle `guide-chanson-2027`, c'est la racine : travaille directement dedans.
   - Sinon, la racine est `guide-chanson-2027/` à l'intérieur de ce dossier (à créer s'il n'existe pas).
2. Si aucun dossier n'est ouvert : demande à l'utilisateur d'en choisir un dans Cowork, puis de relancer `/prep:initialiser`. Arrête-toi.
3. En cas de doute (plusieurs `guide-chanson-2027` possibles, dossier ouvert qui ressemble à un sous-dossier comme `00-pilotage`), pose **une seule** question pour savoir où créer le dossier, puis continue.

## Étape 2 — Créer les dossiers

Crée chaque dossier s'il est absent. Note ceux qui existaient déjà.

```
guide-chanson-2027/
├── 00-pilotage/
├── 01-methodologie/
├── 02-paroles/
│   └── _brut/
├── 03-dossiers/
├── 04-essais/
├── 05-archives-chatgpt/
└── 06-rendu/
```

Les dossiers vides comptent : crée-les même s'ils ne reçoivent aucun fichier.

## Étape 3 — Copier les fichiers de départ

Les modèles sont dans `${CLAUDE_SKILL_DIR}/templates/`. Si ce chemin n'est pas résolu, ils sont dans le dossier `templates/` placé à côté de ce fichier `SKILL.md`.

| Modèle | Destination (depuis la racine `guide-chanson-2027/`) |
| --- | --- |
| `CLAUDE.md` | `CLAUDE.md` |
| `plan-du-guide.md` | `00-pilotage/plan-du-guide.md` |
| `sujets.md` | `00-pilotage/sujets.md` |
| `journal-de-bord.md` | `00-pilotage/journal-de-bord.md` |
| `criteres-qualite.md` | `00-pilotage/criteres-qualite.md` |
| `methodologie.md` | `01-methodologie/methodologie.md` |
| `journal-methodo.md` | `01-methodologie/journal-methodo.md` |
| `_rapport-formatage.md` | `02-paroles/_rapport-formatage.md` |
| `_tri.md` | `05-archives-chatgpt/_tri.md` |

Pour chaque ligne :

1. Si le fichier de destination **existe déjà** (même vide, même différent du modèle) : n'y touche pas. Note-le comme « déjà présent ».
2. Sinon : copie le modèle tel quel. Seule adaptation permise : remplacer `AAAA-MM-JJ` par la date du jour dans `sujets.md` et `journal-methodo.md`. Note-le comme « créé ».
3. Si un modèle est introuvable : ne l'invente pas. Note-le comme « modèle manquant » et continue.

Ne lis pas, ne commente pas et ne corrige pas le contenu des fichiers déjà présents.

## Étape 4 — Rapport

Affiche un rapport très court, sans autre commentaire :

```
Dossier : <chemin de guide-chanson-2027>

Créé :
- <dossier ou fichier>

Déjà présent (laissé intact) :
- <dossier ou fichier>
```

Ajoute une rubrique « Modèle manquant » seulement si l'étape 3 en a trouvé. Si tout était déjà en place, dis-le en une phrase.

Si `guide-chanson-2027/` a été créé à l'intérieur du dossier ouvert, ajoute une phrase : pour les prochaines séances, ouvrez directement le dossier `guide-chanson-2027` dans Cowork.

## Étape 5 — Recommander une lecture à chaud

Seulement si `01-methodologie/methodologie.md` a été créé lors de ce lancement. Sinon, arrête-toi après le rapport.

Recommande, sans l'imposer, une lecture à chaud de `01-methodologie/methodologie.md`, avec ces quatre questions :

- Qu'est-ce qui vous surprend ?
- Qu'est-ce qui manque ?
- Qu'est-ce que vous appréciez ?
- Qu'est-ce qui est en trop ?

Précise en une phrase que chaque réponse pourra devenir une ligne de `00-pilotage/sujets.md`. Puis arrête-toi et laisse l'utilisateur choisir la suite.

S'il accepte :

1. Pose **une seule** des quatre questions à la fois. Attends la réponse avant la suivante.
2. Pour chaque point qu'il formule, propose une ligne à ajouter à `sujets.md`, au format du fichier, avec l'origine `lecture à chaud` et la date du jour. Ajoute la ligne seulement s'il est d'accord. N'ajoute qu'en fin de liste ; ne modifie pas les lignes existantes.
3. Ne traite pas le point sur le moment : on le consigne, c'est tout. Un seul point à la fois.
4. S'il veut s'arrêter, arrête-toi sans relancer.

S'il refuse ou formule une autre action, suis la sienne.
