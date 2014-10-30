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

Lorsque qu'en faisant un `git status` on se rend compte qu'on a modifié un fichier auquel on ne voulait pas toucher ou qu'on veut jeter notre travail sur un fichier en particulier, on peut restaurer le fichier à l'état dans lequel il se trouvait au dernier commit en tapant la commande suivante :

`git checkout fichier_en_question`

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

    git checkout develop
    git pull origin develop

Puis il/elle va créer une nouvelle branche :

`git checkout -b nouvelle_branche

Il/elle pourra alors effectuer toutes les modifications nécessaires avant de les sauvegarder :

    cd racine_du_depot
    git add --all .
    git commit -m "Message explicatif"
    git push origin nouvelle_branche

Le contributeur peut alors se rendre sur Github pour créer une pull request en comparant nouvelle_branche à develop.

![Nouvelle pull request](http://pcconviction.com/sogifty/pull_new.png)

# Gestion des conflits

La plupart des conflits simples sont gérés automatiquement par git, de manière transparente. Le bouton "Merge pull request" est grisé ? Aïe, on a un conflit. Mais pas de panique, il est généralement simple de le régler.

## Résoudre les conflits "à l'ancienne"

Les méthodes de grand-mères marchent parfois très bien. C'est le cas à mon sens pour la gestion des conflits sur git, que je préfère faire manuellement plutôt qu'avec un outil. Pour ce faire, on va d'abord faire un merge de nouvelle_branche dans develop :

    git checkout develop
    git pull origin develop
    git merge nouvelle_branche

git nous informe alors des fichiers posant problème (sinon, on peut obtenir l'information via un `git status`). On peut ouvrir ces fichiers avec son éditeur habituel, on trouvera alors des zones de texte du style suivant :

    <<<<<<< HEAD 
    [... code de la branche develop] 
    ======= 
    [... code de la branche nouvelle_branche] 
    >>>>>>> nouvelle_branche

On remplace alors cet ensemble par un code correct (peut être celui de develop, de nouvelle_branche) ou un mix des deux selon les cas) et on vérifie qu'il ne reste plus de marqueurs de conflits dans les fichiers à problème. On peut alors terminer la fusion :

    cd racine_du_depot
    git add --all .
    git commit -m "Résolution du conflit pour [blabla]"
    git push origin develop

On ira également sur Github pour fermer manuellement l'issue via le bouton "Close issue" et la pull request via le bouton "Close pull request". Le conflit est alors résolu.

## Des solutions radicales

Si on est un peu bourrin, on peut directement choisir de garder la version de develop ou sa version pour un fichier. Pour garder la version de develop du fichier filename.java :

`git checkout --theirs filename.java`

Et pour garder la sienne :

`git checkout --ours filename.java`

## Avec un outil

On peut utiliser un outil pour résoudre les conflits en tapant la commande suivante :

`git mergetool`

On peut configurer git pour que cette commande fasse appel à un logiciel de résolution de conflits particulier. Chercher sur Google pour ce faire.

## Autre tutoriel

Voici un autre tutoriel sur la résolution de conflits, qui reprend ce que j'ai dit au niveau de la résolution manuelle, avec quelques bonus : [https://rtcamp.com/tutorials/git/git-resolve-merge-conflicts/](https://rtcamp.com/tutorials/git/git-resolve-merge-conflicts/).

# Interruption du travail

Un collaborateur travaille sur une branche mais doit changer de branche de suite pour une raison ou une autre ? Pas de problème. Il/elle va pouvoir garder les modifications sur le coude en tapant la commande suivante :

`git stash`

Le collaborateur peut alors changer de branche (`git checkout autre_branche`) et, au retour sur la branche sur laquelle le travail a été interrompu, récupérer les modifications en effectuant :

`git stash pop`

# Historique

git garde la trace de toutes les modifications apportées au dépôt. On peut en avoir un aperçu en tapant la commande suivante :

`git log`

En cas de problème extrême, on peut toujours trouver une solution, qui dans le cas le plus radicale va se faire à coup de `git rebase`. C'est quelque chose d'un peu complexe et dont on ne devrait pas avoir besoin, aussi je ne prends pas le temps de détailler cette solution ici. Mais il m'est arrivé de le faire une fois, aussi devrais-je être capable de le refaire en cas de besoin.

# Fichiers non versionnés

git permet d'empêcher la mise sur le dépôt de certains fichiers locaux, ce qui peut être utile pour ne pas mettre en ligne des fichiers binaires résultant de la compilation des sources ou encore pour cacher des informations non destinées au public : les identifiants de la base de données par exemple. Le fichier à éditer dans ce but est le .gitignore à la racine du dépôt.