### Qu'est-ce que la classification ?
C'est le regroupement de ligne de données en classes. Le regroupement s'effectue par similarité. On parle de cluster.
### Qu'est-ce que la classification croisée ?
C'est le regroupement de lignes de données en classes couplé au regroupement de colonnes en classe.
### Comment fonctionne coClust ?
CoClust permet de faire de la classification croisée en passant par des matrices carrées, c'est-à-dire des matrices avec le même nombre de lignes et de colonnes. Le résultat est alors une matrice à blocs diagones.
### Comment fonctionne Spectro ?
Il permet de faire de la classification croisée sur des matrices non carrées. Le résultat est une matrice s'apparentant à un damier. 
### Quels document faut-il rendre à la fin du PPD ? 
Il faut rendre le projet et une présentation.
### Quelles fonctionnalités doivent être implémentées de gCluto ?
Il y a trois fonctionnalités à implémenter :
+ Mod
+ Spec
+ Info

### Exemple de jeu de données
Les jeux de données à tester sont des matrices creuses.
**Aghiles doit nous donner un jeu de test.**
### Formats à prendre en compte
Les formats matlab (.mat) et csv doivent être pris en compte.
A là fin, l'ensemble des formats présentés dans la doc doivent être pris en charge.
### La gestion des fichiers doit-elles être local ou en ligne ?
Dans un premier temps, la gestion des fichiers doit être local.
Dans un second temps, il faut faire une gestion des fichiers en ligne couplée à une gestion des utilisateurs.
### Initialisation des jeux de données
L'initialisation doit se faire à partir de vecteurs **(Aghiles va fournir le code)**.