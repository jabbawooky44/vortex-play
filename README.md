# Mon site — mode d'emploi

Ce dépôt contient ton site. Il y a **deux fichiers** :

- `index.html` : la page d'accueil, avec tes créations et tes défis ;
- `slime-clicker.html` : le jeu.

Quand tu modifies un fichier ici, ton site en ligne change tout seul, en général une à deux minutes après (parfois jusqu'à dix).

## Comment ça marche

1. Tes fichiers sont rangés ici, sur GitHub (ce rangement s'appelle un « dépôt »).
2. GitHub le publie sur Internet à l'adresse de ton site.
3. Chaque modification enregistrée s'appelle un « commit ». GitHub les garde toutes, donc tu peux toujours revenir en arrière.

## Ce qu'il y a dans chaque fichier

Les deux fichiers sont construits pareil, en trois parties, dans cet ordre :

| Partie | Où la trouver | À quoi ça sert |
|---|---|---|
| Le style (CSS) | Entre `<style>` et `</style>`, en haut | Les couleurs, les tailles, la mise en page |
| La page (HTML) | Juste après `<body>`, jusqu'à la ligne `<script>` | Ce qui s'affiche : titres, boutons, listes |
| Le fonctionnement (JavaScript) | Entre `<script>` et `</script>`, en bas | Ce qui se passe quand on clique |

Le `<script>` est rangé **à l'intérieur** du `<body>`, tout à la fin : la balise `</body>` se ferme juste après `</script>`, à l'avant-dernière ligne du fichier. C'est fait exprès : la page s'affiche d'abord, le reste démarre ensuite.

Dans le JavaScript, commence par le bloc **`1. RÉGLAGES`** : tu peux tout y changer sans rien casser.

## Modifier le site, étape par étape

1. Ouvre ce dépôt sur GitHub et clique sur `index.html`.
2. Clique sur le **crayon** en haut à droite du fichier (« Edit this file »).
3. Fais **une seule** modification. Par exemple, remplace `"Bienvenue chez moi"` par ton propre titre, en gardant les guillemets.
4. Clique sur le bouton vert **Commit changes**, écris en quelques mots ce que tu as changé (« nouveau titre »), puis valide.
5. Attends une minute, ouvre ton site et recharge la page.

Les boutons de GitHub sont en anglais et peuvent changer un peu de nom avec le temps.

## Brancher une de tes créations

Sur l'accueil, une case en pointillés « À brancher » attend son adresse. Dans `index.html`, bloc `1. RÉGLAGES`, trouve la ligne de la case et colle l'adresse entre les guillemets de `lien` :

```
{ nom: "Mon casino", emoji: "🎰", description: "Mon site de casino", lien: "https://adresse-de-mon-casino" },
```

La case devient alors cliquable.

## Le mode créateur (ton raccourci secret)

Sur l'accueil, clique ou tape **5 fois de suite** sur « Site créé par … » tout en bas. Un bouton **Modifier** apparaît en haut de la page : il t'amène directement ici, sur le fichier à modifier. Ça marche sur ordinateur comme sur téléphone, et il faut le faire une fois sur chaque appareil. Le même geste cache le bouton.

C'est une cachette, pas une protection : ce qui protège ton site, c'est ton mot de passe GitHub. Ne le donne à personne.

## Si tu ne vois pas ton changement

- Attends quelques minutes : la publication n'est pas instantanée et peut prendre jusqu'à dix minutes.
- Recharge la page en forçant : `Ctrl` + `F5` sur ordinateur (`Cmd` + `Maj` + `R` sur Mac).
- Vérifie dans le dépôt que ton commit apparaît bien dans la liste.

## Si le site est cassé

Ça arrive à tout le monde, et rien n'est jamais perdu.

1. **Trouve l'erreur.** Sur ton site, appuie sur `F12`, ouvre l'onglet « Console » : l'erreur est écrite en rouge, avec le numéro de la ligne.
2. **Les coupables habituels :** un guillemet `"` oublié, une virgule `,` en trop ou en moins, une accolade `}` supprimée par erreur.
3. **Reviens en arrière.** Dans le dépôt, ouvre `index.html`, clique sur **History**, ouvre une ancienne version qui marchait, copie son contenu et recolle-le dans le fichier actuel.

## Se faire aider par une IA

Une IA peut écrire le code à ta place. Pour apprendre quelque chose au passage :

- Colle-lui **tout** le fichier que tu veux changer, puis demande **une seule chose à la fois**.
- Demande-lui : « Explique-moi ce que tu as changé et pourquoi. »
- Avant de coller sa réponse, repère dans le code les lignes qui ont changé.
- Publie, puis teste le site après chaque modification. Si ça casse, tu sais d'où ça vient.
- Ne lui donne jamais d'informations personnelles (vrai nom, adresse, école, mots de passe).

## Tester sur ton ordinateur avant de publier

1. Dans le dépôt, télécharge les deux fichiers (bouton « Download raw file ») et range-les dans le même dossier.
2. Double-clique sur `index.html` : il s'ouvre dans ton navigateur, comme le vrai site.
3. Pour le modifier, ouvre-le avec un éditeur de texte (le Bloc-notes suffit).
4. Enregistre, recharge la page dans le navigateur, et recommence jusqu'à ce que ça te plaise.
5. Quand c'est bon, copie tout le contenu et colle-le sur GitHub avec le crayon.

## Mini-lexique

- **HTML** : le langage qui décrit ce qu'il y a sur la page.
- **CSS** : le langage qui décrit à quoi ça ressemble.
- **JavaScript** : le langage qui fait bouger et réagir la page.
- **Dépôt** (repository) : le dossier du projet sur GitHub.
- **Commit** : une modification enregistrée, avec un petit message.
- **Bug** : une erreur dans le code. En trouver fait partie du travail normal.
