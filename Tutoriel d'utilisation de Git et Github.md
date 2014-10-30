# Cloner le dépôt Git

On peut cloner le dépôt Git en exécutant la commande suivante : 

`git clone https://github.com/fbouquet/sogifty.git`

# Commandes de base

`git status` permet de voir le statut de sa version locale du dépôt, en particulier les modifications apportées à commiter.

Le premier réflexe à avoir avant toute modification du projet, c'est d'effectuer un :

`git pull`

C'est l'équivalent d'un `svn up`. Lorsqu'on a apporté des modifications au dépôt, on peut d'abord les enregistrer _localement_ avec les commandes suivantes : 

`git add --all .` (--all nécessaire uniquement s'il y a des suppressions de fichiers à prendre en compte)

`git commit -m "Un message **vraiment** explicatif"`

Attention : un commit ne va pas mettre à jour directement le dépôt sur Github. Pour appliquer ses commits au dépôt, il faut penser à taper la commande suivante.

`git push`

**Attention :** un simple `git push` va mettre à jour la branche principale du dépôt (master). Pour travailler proprement à plusieurs, on préférera utiliser des branches. La partie "Gestion des branches" plus loin explique la manière dont il faut s'y prendre.

# Les issues

## Todo list

Un grand avantage d'utiliser Github est d'avoir une liste de choses à faire interactive et liée au code. En cliquant (entre autres) sur l'icône ![Icône issues](http://pcconviction.com/sogifty/issues_icon.png), on accède à la page suivante :

![Accueil issues](http://pcconviction.com/sogifty/issues_home.png)

Voici ce à quoi ressemble une issue :

![Exemple d'issue](http://pcconviction.com/sogifty/issues_example.png)

A noter que lorsqu'il y a du neuf du côté des issues ou des pull requests (que nous allons détailler plus loin), les contributeurs du dépôt reçoivent des notifications par e-mail, sauf paramétrage contraire de leurs comptes (pour éviter la pollution de sa boîte mail, on peut mettre un filtre pour recevoir les mails de Github dans un dossier spécial). C'est une bonne façon de se tenir au courant de tout ce qui se passe sur le projet.

## Labels

On peut également mettre des labels sur les issues de Github, très utiles pour déterminer visuellement s'il s'agit d'un bug à fixer ou d'une amélioration à effectuer, si le travail concerne le serveur ou l'application Android ... Dans l'exemple suivant, l'issue concerne un bug qui devrait être facile à résoudre ("low hanging fruit") ; il est aisément possible d'ajouter des tags personnalisés, y compris si l'on veut franciser certains labels tels qu'"enhancement".

![Labels issues](http://pcconviction.com/sogifty/issues_labels.png)

## Assignation

Avant de passer à une présentation des pulls requests, précisons qu'il est possible d'assigner chaque issue à un contributeur : cela permet à chacun de déterminer rapidement ce qu'il/elle a à faire, et cela évite que deux personnes travaillent sur la même chose pour se rendre compte à la fin qu'elles ont restitué le même travail et qu'elles se retrouvent avec un conflit à régler.

# Les pull requests

## Un bon système de revue de code

Les pull requests sont un moyen très efficient de "merger" du code à la branche principale (nous verrons plus loin comment gérer les branches). Lorsqu'un contributeur a terminé son travail sur une issue dans une branche séparée et qu'il a fait un push de ses modifications, il peut très facilement créer une pull request sur son code. Comme on peut le voir sur l'exemple ci-dessous, une pull request met en évidence de façon très lisible toutes les modifications apportées, qu'on peut voir dans l'onglet "Files changed" de la pull request.

![Comparaison de code](http://pcconviction.com/sogifty/pull_code_comparison.png)

Dans l'onglet "Conversation" de la pull request, tout le monde peut ajouter un commentaire ; on peut même écrire un commentaire sur une partie bien précise du code ! Si tout semble correct, le "reviewer" peut écrire un commentaire disant juste "+1", ce qui signifie que la personne à l'origine de la pull request peut fusionner son code sur la branche principale.

![Commentaires dans une pull request](http://pcconviction.com/sogifty/pull_comments.png)

Lorsqu'il/elle a reçu un "+1" sur sa pull request, le contributeur peut cliquer sur un bouton en bas de la conversation, qui va permettre de fusionner le code automatiquement ; on peut difficilement faire plus simple pour la fusion du code.

![Bouton merge pull request](http://pcconviction.com/sogifty/pull_merge_button.png)

Comme on peut le voir sur l'image ci-dessus, Github permet également d'avoir recours à des outils d'intégration continue tels que Circle CI ; je n'ai cependant pas participé à l'installation de cette procédure. A voir si ce serait vraiment utile et pas trop complexe à mettre en place pour ce projet.

## Quelques bonnes pratiques à adopter

Il faut veiller au maximum à ce qu'_une pull request ne résolve qu'une issue_, de manière à avoir quelque chose de clair à tout moment. Lorsque l'on crée une pull request, on peut signaler "Fixe #[num_issue]" : cela lie la pull request à l'issue correspondante, et lorsque le contributeur fusionne le code en cliquant sur le bouton "Merge pull request", cela ferme automatiquement l'issue.

Stop au code obscur intégré à la branche principale ! Faire passer toutes les modifications par des pull requests est une bonne pratique pour assurer la qualité du code et sa pérennité. Il suffit pour cela de définir qui va faire la revue de code (tout le monde selon le temps disponible, binôme ?).

# Gestion des branches

## Les branches stables

Une bonne idée est d'utiliser la branche master comme branche la plus stable, pour laquelle le projet fonctionne assurément bien. On pourra utiliser la branche develop comme un "laboratoire" : on y fusionnera les modifications apportées. En cas de gros problème, cela permettra d'avoir toujours une version propre du projet : la branche master.

## Les branches de développement

Lorsqu'un contributeur veut résoudre une issue, il/elle va tout d'abord s'assurer qu'il/elle a la dernière version de la branche develop :

`git checkout develop
git pull origin develop`

Puis il/elle va créer une nouvelle branche :

`git checkout -b nouvelle_branche`

Il/elle pourra alors effectuer toutes les modifications nécessaires avant de les sauvegarder :

`cd racine_du_depot
git add --all .
git commit -m "Message explicatif"
git push origin nouvelle_branche`

Le contributeur peut alors se rendre sur Github pour créer une pull request en comparant nouvelle_branche à develop.

![Nouvelle pull request](http://pcconviction.com/sogifty/pull_new.png)