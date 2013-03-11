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
    $ rake db:migrate # Crée toutes les tables, colonnes et index nécessaires
    $ rake db:populate # Ajoute des données bidons dedans
    $ rake db:test:prepare # Prépare la base de donnée pour les tests

### Testing
Pour lancer les tests, écrivez

    $ rspec

### Try it
Pour essayer le site en local, lancer

    $ rails server # ou rails s
Cette commande lance un serveur. La commande ne se terminera pas. Pour arrêter le serveur, vous devez faire `Ctrl+C` (non, ce n'est pas copier, copier (resp. coller) dans un terminal, c'est `Ctrl+Shift+C` (resp. `Ctrl+Shift+V`)).

Ouvrez alors un navigateur et allez à l'url `localhost:3000`.

## To do
- Pour les prérequis :
Mon idée est la suivante. Dans chaque section, les chapitres seraient ordonnés selon les prérequis, de haut en bas avec des flèches sur la droite indiquant ce qu'un chapitre permet de débloquer (les prérequis de quoi il est). Et il y aurait aussi des flèches provenant de la gauche (venant de nulle part) pour indiquer les prérequis extérieurs à la section dans laquelle on se trouve. Bon et alors on fait une page assez similaire au show de section, juste pour les administrateurs. Où les chapitres sont ordonnés de la même façon (disons dans des cases alignées de haut en bas). Et dans la case correspondant à un chapitre, il y a un bouton pour rajouter des prérequis (avec comme propositions les prérequis pas encore déjà mis), et un bouton pour enlever des prérequis (avec comme propositions ceux déjà mis). Mais tous ces prérequis en question ne pourraient être que dans la section dans laquelle on se situe. Si je tiens particulièrement à cette histoire de sections, c'est pour éviter que les gens doivent rajouter des prérequis pour le moment dans le flou le plus complet. Là ils se situent dans un chapitre, ils savent pas du tout où sont les autres chapitres pour le moment, ils savent pas trop pourquoi on va leur refuser (si y'a une boucle ou quoi). Alors que si on permet de changer les prérequis tous sur une même page sur laquelle tout est bien visible, ils pourront comprendre directement ce qu'ils font et verront directement l'impact de ce qu'ils font sur l'ordre des chapitres.

- Rajouter une colonne bool "En construction" dans Chapter, de sorte qu'un chapitre en construction ne s'affiche pas chez les étudiants (vu qu'il n'est pas complet, qu'il n'a pas les bons prérequis, etc). Chez les étudiants, on ne prendra donc jamais en compte les chapitres en construction dans leur affichage. Et pour les administrateurs, je propose que dans l'index de chapters, on affiche deux trucs: ce que voit l'étudiant et ce qu'il verrait si les chapitres en constructions ne l'étaient pas (comme ca, celui qui est en train de contruire le chapitre peut le mettre en ligne (on rajoute juste une case "en construction" là où on peut changer le level et la description du chapitre) en sachant ce que ca va donner, et pas à l'aveugle totale. Enfin on peut encore en discuter.

- Trier les chapitres d'une section non plus par niveau, mais selon les prérequis et ensuite selon les niveaux. Pour cela, il faut "télécharger" tous les chapitres de la section, et faire un algorithme trouvant le premier chapitre, puis le deuxième, etc. Au début, les chapitres prétendants à la première place sont ceux sans prérequis. On choisit celui avec le niveau le plus faible. On fais -1 au nombre de prérequis des chapitres ayant ce chapitre pour prérequis, on rajoute les chapitres ayant 0 prérequis à notre liste de possibilités, et on choisit comme deuxième chapitre celui de la liste ayant le plus bas niveau. Etc :-). Pas trop compliqué pour des pros de prologin :-)

- Commencer à se demander comment instaurer du LaTeX, car on pourrait déjà en inclure dans la description d'un chapitre, et alors ajouter une "preview" du texte, qui convertit en LaTeX :)

Du boulot en perspective!