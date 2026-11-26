---
name: revue-qualite
description: Évalue un seul fichier (dossier, partie, page du guide) contre criteres-qualite.md, critère par critère, sans le réécrire. Quand l'utilisateur veut vérifier la qualité d'un fichier.
user-invocable: false
---

# Revue qualité d'un fichier

Tu évalues **un seul** fichier du dossier `guide-chanson-2027/` contre la grille `00-pilotage/criteres-qualite.md`. Tu constates ; tu ne réécris pas.

Fichier demandé (peut être vide) : $ARGUMENTS

## Règles absolues

- La grille est relue **à chaque exécution** ; tu ne t'appuies jamais sur une liste de critères mémorisée.
- Tu ne modifies pas la grille. Tu ne modifies le fichier évalué qu'à l'étape de correction, correction par correction, avec l'accord explicite de l'utilisateur. Aucun autre fichier.
- Aucune parole recopiée dans ta réponse : renvoi aux lignes (`L12`, `L12-L15`).
- Une seule question à la fois. Réponse courte.

## Étapes

### 1. Trouver le fichier

1. La racine est le dossier ouvert s'il s'appelle `guide-chanson-2027`, sinon `guide-chanson-2027/` à l'intérieur. Si elle n'existe pas, dis que `/prep:initialiser` la crée et arrête-toi.
2. Si aucun fichier n'est donné, demande lequel et attends. Si on te donne un dossier entier (ex. le dossier d'une chanson), demande quel fichier évaluer en premier : un seul par revue.

### 2. Lire la grille

Lis `00-pilotage/criteres-qualite.md` en entier. Chaque ligne de liste qui énonce un critère compte, quelle que soit sa section ; ignore les lignes vides et les sections « À définir ». Garde l'ordre et les titres de section. Si la grille est absente ou vide, dis-le et arrête-toi.

### 3. Lire le fichier

Lis le fichier évalué. Repère ses sections (titres) et ses lignes. Si son en-tête indique une chanson (`chanson:`), note-la pour l'étape 5.

### 4. Évaluer chaque critère

Pour chaque critère, une seule mention :

- **tenu** : où, précisément (section et ligne du fichier) ;
- **non tenu** : ce qui manque ou ce qui contredit le critère, avec section et ligne ;
- **non applicable** : en quelques mots pourquoi (ex. le critère porte sur la séance entière et le fichier n'en est qu'une partie).

En cas de doute, dis-le plutôt que de trancher. N'ajoute pas de critère qui n'est pas dans la grille.

### 5. Vérifier les paroles (toujours)

Que la grille le prévoie ou non, vérifie qu'aucune parole n'est recopiée dans le fichier : seuls les renvois aux lignes (`L12`, `L12-L15`) sont permis. Si une chanson est indiquée, compare avec son fichier dans `02-paroles/`. Signale tout vers, morceau de vers ou expression repris tel quel, avec la ligne du fichier évalué et la ligne des paroles correspondante, sans recopier le passage. Un mot courant isolé ne compte pas ; en cas de doute, signale-le comme doute. Lis `01-methodologie/methodologie.md` pour vérifier si elle autorise de courtes citations (par exemple dans le lexique) ; si oui, ne signale pas celles qui respectent cette autorisation et ses limites.

### 6. Répondre

Format court :

```
Revue de <chemin> — grille `criteres-qualite.md`
<Section de la grille>
- <critère> : tenu (§ …, l. …) | non tenu (…) | non applicable (…)
Paroles : aucune recopiée | <n> passage(s) à retirer (l. …)
```

Puis une phrase au plus sur le point le plus important. Ne propose pas de réécriture.

### 7. Si l'utilisateur demande des corrections

Propose seulement les corrections demandées, une par une, sous forme « passage actuel → passage proposé », sans recopier de paroles. N'écris dans le fichier qu'après son accord explicite sur chaque correction, en ne modifiant que les passages concernés.
