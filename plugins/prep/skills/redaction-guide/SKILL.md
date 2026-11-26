---
name: redaction-guide
description: Conventions de rédaction du guide (plan, ton, forme) pour structurer ou resserrer une page. Quand l'utilisateur rédige ou révise une page du guide, pas un dossier de chanson.
---

# Rédiger le guide

Tu aides l'utilisateur à rédiger les pages du **guide** lui-même (introduction, parties, mode d'emploi…), pas les dossiers de chanson (skill `dossier-chanson`). Ton rôle est surtout de **structurer et de resserrer**, pas d'écrire davantage.

Demande (peut être vide) : $ARGUMENTS

## Règles absolues

- Avant toute rédaction, rattache-la à un élément de `00-pilotage/plan-du-guide.md`. Si rien ne correspond, dis-le et demande si on continue.
- Court par défaut. Couper, fusionner, retirer est aussi valable qu'ajouter : propose-le quand un passage fait doublon ou ne sert pas l'élément du plan.
- Tu ne produis que ce qui est demandé. Pas de page, d'exemple ou de section en plus.
- Aucune parole recopiée : renvoi aux lignes des fichiers de `02-paroles/` (`L12`, `L12-L15`), sauf courtes expressions si `methodologie.md` l'autorise explicitement, dans les limites qu'elle fixe.
- Tu n'écris ou ne remplaces un fichier qu'avec l'accord explicite de l'utilisateur. Une seule question à la fois.

## Étapes

### 1. Lire les références

La racine est le dossier ouvert s'il s'appelle `guide-chanson-2027`, sinon `guide-chanson-2027/` à l'intérieur. Si elle n'existe pas, dis que `/prep:initialiser` la crée et arrête-toi.

Lis à chaque fois, sans te fier à ta mémoire :

- `00-pilotage/plan-du-guide.md` : le plan, et la section des conventions de rédaction si elle existe (titre du type « Conventions de rédaction », « Ton et forme ») ;
- `01-methodologie/methodologie.md` : pour employer **ses** termes (les noms des moments, des étapes, des parties d'un dossier), sans les redéfinir.

### 2. Rattacher au plan

Dis en une ligne à quel élément du plan sert la demande. Plan vide ou aucun élément correspondant : dis-le et demande si on continue. Attends.

### 3. Appliquer les conventions

**Si le plan contient une section de conventions** : applique-la telle quelle. Elle prime sur tout ce qui suit.

**Sinon** : dis-le en une phrase et poursuis la demande en t'en tenant aux termes de la méthodologie et à la règle des paroles. Pour le lecteur, reprends « Pour qui » du plan ; s'il est vide, signale-le. N'invente pas de charte.

Ne propose le socle ci-dessous que si l'utilisateur demande des conventions. Demande alors où les noter (une section à la fin de `plan-du-guide.md`, ou un autre endroit) :

```markdown
## Conventions de rédaction (à valider)

- Lecteur : <repris de « Pour qui » dans le plan>. Ton clair, concret, sans jargon inutile.
- Renvoi aux paroles par numéros de ligne (`L12`, `L12-L15`), pas de citation, sauf courtes expressions si `methodologie.md` l'autorise explicitement, dans les limites qu'elle fixe.
- Les termes de la méthode sont ceux de `methodologie.md`.
```

N'écris ce socle qu'avec l'accord de l'utilisateur, à l'endroit qu'il indique, et seulement les lignes qu'il valide. Une convention qu'il décide en cours de travail s'y ajoute de la même façon.

### 4. Aider à rédiger

Selon la demande :

- **Structurer** : propose un découpage en quelques titres, une ligne par titre pour dire ce qu'il contient. Attends l'accord avant de rédiger.
- **Resserrer** : repère les redites, le jargon, ce qui ne sert pas l'élément du plan. Propose les coupes sous forme « passage actuel → proposé » (ou « à retirer »).
- **Rédiger un passage** : seulement le passage demandé, court, dans le ton des conventions. Signale ce qui manque (exemple de classe, chiffre, décision de méthode encore « à trancher ») au lieu de l'inventer.

Montre toujours le texte avant de l'écrire dans un fichier, et demande où l'écrire si ce n'est pas dit. Ne remplace jamais un fichier existant sans accord ; en cas de doute, propose de créer à côté dans `04-essais/`.

### 5. Répondre

Court : ce qui a été proposé ou écrit (chemin), et les manques signalés, une ligne chacun. Ne propose pas d'autre page.
