# Page d'accueil

Page d'entrée de https://dvdzwck.github.io/, qui oriente vers les autres sites :

- Collège (6e à 3e) et primaire (CE1) : https://dvdzwck.github.io/maths-college/
- Mes cours de collège : carte « Bientôt » tant que https://dvdzwck.github.io/Mes-cours-de-college/ est vide
- Escape games : https://dvdzwck.github.io/maths-college/escape/ (la liste des jeux est dans le dépôt `maths-college`, `escape/index.html`)

Tout est dans `index.html` : une carte est une balise `<article>`. Pour ouvrir une carte « Bientôt », retirer sa classe `bientot` et remplacer l'étiquette par un lien `<a class="btn" href="…">`.

Le dessin est fait en SVG dans la page. Les polices Baloo 2 et Nunito (licence SIL OFL) sont dans `fonts/` : la page ne charge rien depuis un autre site et n'enregistre aucune donnée.
