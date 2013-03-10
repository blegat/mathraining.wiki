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
- Conclure les changements de sections que tu as entamés (et que j'ai remis correctement dans le nouveau contexte). J'ai un big challenge pour toi, qui ferait en sorte que tu n'aies à peu près qu'une page à faire, qui faciliterait la vie des encodeurs, et qui serait plus intuitif. Mon idée est de juste avoir une page update_sections en gros. Etant donné un chapitre, ca t'affiche un choix entre les 4 sections (cases où on peut en cocher plusieurs à la fois là). Les cases sont préremplies selon les sections dans lesquelles le chapitre se trouve pour le moment. Tu peux cocher ou décocher ce que tu veux (tu précises que ne rien cocher revient à mettre le chapitre dans Fondements, et que s'ils veulent supprimer le chapitre il y a un autre bouton pour ça), tu appuies sur le bouton et ca fonctionne! Ce qui serait bien, c'est qu'à l'ajout d'un chapitre, si succès, on redirige non pas vers le chapitre, mais cette page que tu auras créée (et dont les cases seront donc non cochées puisqu'il n'appartient encore à aucune section). Voilà, je pense avoir été clair... Tu devras sûrement un peu modifier ce que tu as fait pour le moment, mais bon je pense que ca vaut le coup. J'ai confiance en toi, tu peux le faire Benoît! Et puis ca t'entrainera pour les QCMs, car on devra sûrement en refaire plus tard pour les exercices dans les chapitres :-D
EDIT: C'est fait je pense. En fait je l'avais déjà fait hier soir mais j'avais par rajouté la view. Du coup, c'est pas des cases à cocher mais dit moi ce que t'en penses avant que je change :P

- Instaurer le système de prérequis (juste une table reliant deux chapitres), la possitilibté d'ajouter/supprimer des prérequis à un chapitre, et ajouter en dessous de chaque chapitre, en petit ou quoi, les prérequis (en essayant de faire en sorte que si on est sur le chapitre 7, et qu'il a pour prérequis les chapitres 5 et 6 mais que le 5 est aussi prérequis du 6, alors on affiche juste le 6)

- Rajouter une colonne bool "En construction" dans Chapter, de sorte qu'un chapitre en construction ne s'affiche pas chez les étudiants (vu qu'il n'est pas complet, qu'il n'a pas les bons prérequis, etc). Chez les étudiants, on ne prendra donc jamais en compte les chapitres en construction dans leur affichage. Et pour les administrateurs, je propose que dans l'index de chapters, on affiche deux trucs: ce que voit l'étudiant et ce qu'il verrait si les chapitres en constructions ne l'étaient pas (comme ca, celui qui est en train de contruire le chapitre peut le mettre en ligne (on rajoute juste une case "en construction" là où on peut changer le level et la description du chapitre) en sachant ce que ca va donner, et pas à l'aveugle totale. Enfin on peut encore en discuter.

- Trier les chapitres d'une section non plus par niveau, mais selon les prérequis et ensuite selon les niveaux. Pour cela, il faut "télécharger" tous les chapitres de la section, et faire un algorithme trouvant le premier chapitre, puis le deuxième, etc. Au début, les chapitres prétendants à la première place sont ceux sans prérequis. On choisit celui avec le niveau le plus faible. On fais -1 au nombre de prérequis des chapitres ayant ce chapitre pour prérequis, on rajoute les chapitres ayant 0 prérequis à notre liste de possibilités, et on choisit comme deuxième chapitre celui de la liste ayant le plus bas niveau. Etc :-). Pas trop compliqué pour des pros de prologin :-)

- Commencer à se demander comment instaurer du LaTeX, car on pourrait déjà en inclure dans la description d'un chapitre, et alors ajouter une "preview" du texte, qui convertit en LaTeX :)

Du boulot en perspective!