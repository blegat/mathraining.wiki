Bienvenue sur le wiki du repository du site web de l'OMB training

Pour aider, soumettez un bug sur le [bug tracker](https://github.com/blegat/LINMA1702-exercices/issues) ou corriger/rajouter des solutions vous-même.

Pour cela, rien de bien compliqué.

Commencez par installer les outils nécessaire. Pour cela, suivez [ceci](https://help.github.com/articles/set-up-git) et puis [celui ci](https://help.github.com/articles/generating-ssh-keys) que le précédent vous conseille.

Vous voilà prêt, suivez [ceci](https://help.github.com/articles/fork-a-repo) pour savoir comment contribuer.

## Développement

### Installation
Il vous sera nécessaire d'installer Ruby on Rails. Pour cela, suivez le chapitre 1.2 du [RailsTutorial](http://ruby.railstutorial.org/ruby-on-rails-tutorial-book#sec-up_and_running).
Le reste du livre est pas mal aussi pour débuter en Ruby on Rails.

### Local set up
Une fois cela fait, allez dans le dossier `<dossier_où_vous_avez_fait_le_git_clone>/ombtraining`.
Créez vous d'abord un gemset

    $ rvm use 1.9.3@ombtraining --create --default
puis installez les gems nécessaires

    $ bundle install --without production
Vous devrez relancer cette commande à chaque fois que vous changez (ou que vous faite un `git pull` qui change) le fichier `Gemfile`.

Il faut maintenant créer la base de donnée.

    $ rake db:create # Crée la base de donnée
    $ rake db:schema:load # Migre la base de donnée au bon état
    $ rake db:seed # La rempli de donnée importantes
    $ rake db:populate # Ajoute des données exemples pour tester le layout
    $ rake db:test:prepare # Prépare la base de donnée pour les tests

### Testing
Pour lancer les tests, écrivez

    $ rspec

### Try it
Pour essayer le site en local, lancer

    $ rails server # ou rails s
Cette commande lance un serveur. La commande ne se terminera pas. Pour arrêter le serveur, vous devez faire `Ctrl+C` (non, ce n'est pas copier, copier (resp. coller) dans un terminal, c'est `Ctrl+Shift+C` (resp. `Ctrl+Shift+V`)).

Ouvrez alors un navigateur et allez à l'url `localhost:3000`.

## Les axiomes de OMBtraining
Un chapitre a deux statuts : en ligne et en construction. Lorsqu'on rajoute un chapitre, il est bien sûr en construction. Et lorsqu'on le met en ligne, il est visible par les étudiants et on ne peut plus le modifier autant que lorsqu'il était en construction (pour éviter des bugs du genre : un élève a résolu tous les exercices, mais on lui en rajoute encore un, un chapitre A est prérequis de B, un élève finit le A, et un administrateur décide que maintenant, B est prérequis de A...). Je pense que les points suivants règlent tous les problèmes :

### Théorie et Problèmes
Ceux-ci seront toujours modifiables, supprimables, ajoutables, même si le chapitre est en ligne. Ils auront aussi droit à un boutton "mettre en ligne", de sorte qu'un point théorique ou un problème qui n'est pas encore finalisé ne soit pas tout de suite accessible aux étudiants.

### Exercices et QCMs
* Si le chapitre est en construction, ils sont modifiables, supprimables, ajoutables
* Si le chapitre est en ligne, ils sont éventuellement supprimables (ce n'est pas très grave si on supprime un exercice que quelqu'un a déjà fait), mais pas ajoutables. On peut toujours les modifier, mais dans une moindre mesure. Si on commence à ajouter des choix à un QCM alors que des gens sont en train d'essayer de le faire, ca va faire un peu bizarre. Donc ils seront juste légèrement modifiables dans le sens où on peut corriger leur énoncé ou l'énoncé des réponses dans le cas d'un QCM, mais plus les réponses à proprement parlé. Si un exercice est vraiment faux et qu'il n'y a pas moyen de le modifier légèrement pour le rendre correct, on n'a plus qu'à le supprimer (il faut tout de même faire attention à mettre des trucs corrects dans un chapitre en ligne, où va le monde?)

### Pour mettre un chapitre en ligne
* Tous ses prérequis doivent être en ligne
* Un chapitre essentiel ne peut avoir pour prérequis un chapitre fondamental

### Restriction lorsqu'un chapitre est en ligne
* Comme dit plus haut, on ne peut plus modifier grandement ses exercices et QCMs
* On ne peut plus modifier, ajouter, supprimer des prérequis essentiels (j'entends par là non-fondamentaux)
* On peut toujours modifier, ajouter, supprimer des prérequis fondamentaux (pourvu qu'ils soient en ligne)
* On peut éventuellement le changer de sections, à condition de ne pas le faire passer du statut d'essentiel à fondamental (ou vice versa). Si on veut le faire passer de Géométrie à Algèbre, il suffit de d'abord le rajouter à Algèbre et puis de l'enlever de Géométrie.