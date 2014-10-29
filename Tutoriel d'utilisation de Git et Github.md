# Cloner le dépôt Git

On peut cloner le dépôt Git en exécutant la commande suivante : 
`git clone https://github.com/fbouquet/sogifty.git`

# Commandes de base

`git status` permet de voir le statut de sa version locale du dépôt, en particulier les modifications apportées à commiter.

Le premier réflexe à avoir avant toute modification du projet, c'est d'effectuer un :

`git pull`

C'est l'équivalent d'un `svn up`. Lorsqu'on a apporté des modifications au dépôt, on peut d'abord les enregistrer _localement_ avec la commande suivante : 

`git commit -m "Un message **vraiment** explicatif`

ou bien 

`git commit --all -m "Un message **vraiment** explicatif` s'il y a des suppressions à prendre en compte.

