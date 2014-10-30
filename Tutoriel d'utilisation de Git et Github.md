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

On peut également mettre des labels sur les issues de Github, très utiles pour déterminer visuellement s'il s'agit d'un bug à fixer ou d'une amélioration à effectuer, si le travail concerne le serveur ou l'application Android ... Dans l'exemple suivant, l'issue concerne un bug qui devrait être facile à résoudre ("low hanging fruit") ; il est aisément possible d'ajouter des tags personnalisés, y compris si l'on veut franciser certains labels tels qu'"enhancement".

![Labels issues](http://pcconviction.com/sogifty/issues_labels.png)

Avant de passer à une présentation des pulls requests, précisons qu'il est possible d'assigner chaque issue à un contributeur : cela permet à chacun de déterminer rapidement ce qu'il/elle a à faire, et cela évite que deux personnes travaillent sur la même chose pour se rendre compte à la fin qu'elles ont restitué le même travail et qu'elles se retrouvent avec un conflit à régler.