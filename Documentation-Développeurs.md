# Pour développer avec Qt Creator
Il faut changer le default build directory à "../BUILD".

# Login
Le login est une version assez simplifiée avec juste un fichier qui contient les noms d’utilisateurs avec leurs mots de passe sans aucun chiffrement ou autre ajout de sécurisation. Nous avons décidé de ne pas investir beaucoup de temps sur cette partie car toute la partie comptes fait partie d’objectifs plus poussés et n’est pas nécessaire au bon fonctionnement de notre application.

# Éditeur de niveaux
Il est possible de créer un nouveau niveau mais aussi de modifier un niveau existant. L’utilisateur peut alors ajouter des évènements (Target ou QTE) à la seconde voulue. La position des Targets ainsi que le caractère des QTEs ne peuvent pas être choisi par l’utilisateur et sont complètement aléatoires lors de leurs affichages. L’utilisateur peut également à tout moment annuler une action, la refaire, sauvegarder ou encore revenir sur la page d’accueil. Cette fonctionnalité d’annuler ou d’exécuter à nouveau une action est possible grâce à la mise en place d’un pattern de conception, le command pattern.

# Implémentation du command pattern
Pour implémenter le command pattern, nous avons tout d'abord une interface "Event" qui correspond à toutes les actions qui sont faites dans l'éditeur de niveaux et qui peuvent être annulées (Undo) ou refaites (Redo). Il y a ensuite une classe "CommandManager" qui est celui qui contrôle le bon fonctionnement du pattern en délégant les actions aux classes enfants. Ces classes enfants représente les classes "UndoStack" et "RedoStack", elles contiennent une pile qui contient les différentes actions qui pourront par la suite être exécutées (Undo ou Redo).

![image](uploads/169735f6f65c6af06ac9fe5c81699e6c/image.png)

# Structure des niveaux
Les niveaux sont au format csv et sont construit de la sorte qu'on retrouve d'abord une suite de caractères qui prouve que ce niveau vient bien de notre programme, permettant à la lecture de vérifier qu'il y a bien cette chaîne de caractère et ainsi d'ajouter une certaine sécurité à cette dernière. On retrouve ensuite le total de secondes et finalement des paires de données qui contiennent le type d’évènements (Target ou QTE) et la seconde à laquelle ces derniers doivent apparaître.

# Jeu et nouvelle partie
L’utilisateur se voit offrir trois niveaux proposés par défaut, il peut également choisir un niveau personnalisé sur son ordinateur, le niveau se lance et l’utilisateur doit alors réaliser le défi. Il doit presser la bonne touche sur son clavier et tirer sur les Targets, le score obtenu est différent en fonction de la position du tir par rapport au centre de la Target.