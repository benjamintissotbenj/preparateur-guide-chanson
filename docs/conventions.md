# Conventions de développement du plugin `prep`

Ce document fixe les règles communes à tous les composants. À lire avant d'en écrire ou d'en modifier un.

## Cible

- Utilisateur : enseignant non développeur, dans **Cowork** (application Claude pour Windows), plan Pro.
- Tout le contenu destiné à l'utilisateur est **en français**, phrases courtes, sans jargon technique (pas de « frontmatter », « regex », « script » dans ce que Claude lui dit).
- Le plugin contient la **façon de travailler**. Le contenu (méthodologie, paroles, dossiers) vit dans le dossier de travail `guide-chanson-2027/` de l'utilisateur. Une mise à jour du plugin ne touche jamais ce dossier.

## Structure

```
plugins/prep/
├── .claude-plugin/plugin.json
├── skills/<nom>/SKILL.md          (+ templates/ si besoin)
├── agents/<nom>.md
└── commands/<nom>.md              (raccourcis seulement)
```

- Nom du plugin : `prep`. Dans Cowork, tout s'invoque avec le préfixe : `/prep:initialiser`, `/prep:dossier`…
- Pas de dossier `bin/` (Cowork refuse le plugin). Pas de `CLAUDE.md` à la racine du plugin (non chargé).
- Fichiers bundlés : dans le dossier du skill qui les utilise, référencés par `${CLAUDE_SKILL_DIR}/templates/<fichier>`.

## Skills

Frontmatter :

```yaml
---
name: <nom-kebab-case>
description: <français, moins de 200 caractères, dit QUAND l'utiliser>
---
```

- `disable-model-invocation: true` pour les skills à effet de bord important que seul l'utilisateur doit lancer (ex. `initialiser`).
- Corps : instructions à Claude, à l'impératif, structurées en étapes numérotées. Pas de remplissage.
- Un skill lit les fichiers de référence du dossier de travail **à chaque exécution** (méthodologie, critères, plan) et ne code jamais leur contenu en dur.

## Agents

Frontmatter : `name`, `description` (< 200 caractères), éventuellement `tools`. Le corps décrit le rôle, ce que l'agent lit, ce qu'il produit, et ce qu'il ne fait pas. Les agents de passe massive travaillent **par lots** (ex. 10 fichiers) et font un point entre chaque lot (limites d'usage du plan Pro).

## Commandes

`commands/<nom>.md` : raccourcis vers un skill ou un agent. Frontmatter `description` (< 200 caractères), `argument-hint` si un argument est attendu. Corps : une ou deux phrases qui délèguent, plus `$ARGUMENTS`.

## Règles de comportement transverses (à respecter dans chaque composant)

1. Réponses courtes, une seule question à la fois.
2. Ne jamais proposer de produire davantage sans demande explicite.
3. Avant toute production, rattacher à un élément de `00-pilotage/plan-du-guide.md` ; sinon le signaler.
4. Retirer est aussi valable qu'ajouter.
5. L'utilisateur fixe la prochaine action ; n'en suggérer une que s'il n'en formule pas.
6. Un seul point de `00-pilotage/sujets.md` à la fois.
7. **Aucun composant ne recopie de paroles** dans ce qu'il produit (dossiers, fiches, rapports) : renvoi aux lignes numérotées des fichiers de `02-paroles/`. Seul `ranger-paroles` manipule le texte des paroles, pour mettre en forme le fichier de l'utilisateur lui-même.
8. Ne jamais écraser un fichier existant du dossier de travail sans accord explicite. En cas de doute, créer à côté ou demander.
9. Signaler ce qui manque plutôt que l'inventer (artiste, année, source, ligne illisible…).

## Dossier de travail (créé par `/prep:initialiser`)

```
guide-chanson-2027/
├── CLAUDE.md               rappel des règles (complément des instructions de projet)
├── 00-pilotage/            plan-du-guide.md, sujets.md, journal-de-bord.md, criteres-qualite.md
├── 01-methodologie/        methodologie.md, journal-methodo.md
├── 02-paroles/             _brut/, _rapport-formatage.md, <repère>_<titre>.md
├── 03-dossiers/            <repère>_<titre>/ : fiche-identite.md, eleve.md, prof.md, lexique.md, activites.md, grammaire.md
├── 04-essais/
├── 05-archives-chatgpt/    _tri.md
└── 06-rendu/
```

## Format d'un fichier de paroles rangé

Défini par le skill `ranger-paroles` (source de vérité). Les autres composants citent des lignes sous la forme `L12` ou `L12-L15`.
