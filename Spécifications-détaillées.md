# Interface et utilisation
## UI
Selon les [maquettes](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g3/-/wikis/Maquettes), il sera nécessaire de concevoir une interface facile et intuitive. Ceci sera accompli grace au framework [Qt](https://www.qt.io). Le choix a été fait d'utiliser [Qt Creator](https://www.qt.io/product/development-tools) comme outil de développement et la version [6.1.2](https://www.qt.io/blog/qt-6.1.2-released) de Qt. Ces outils sont nécessaire pour la création de l'interface ainsi que le développement général du jeu.

## Logging
Il sera aussi nécessaire de prévoir un mécanisme de connexion pour différentier les utilisateurs. Pour cela, il aura besoin de créer un nouveau compte, y associer un mot de passe et se connecter avec. Une fois connecté, l'utilisateur aura accès à la création et modification de ses propres niveaux et il peut jouer aux niveaux des autres joueurs locaux. Cela n'est pas "en-ligne", c'est-à-dire que le partage de niveaux ne peut se faire que manuellement (en partageant directement le fichier niveau avec un autre utilisateur). Les niveaux ne seront pas mis sur une base de donnée accessibles à tous les joueurs. Les niveaux seront stockés localement uniquement.

## Capture des inputs
Il faut trouver un moyen de récupérer les inputs de l'utilisateur, que ce soit un click de souris (et ses coordonnées) ou encore une touche du clavier enfoncée. Le programme d'entraînement à la précision souris teste non-seulement les aspect de pointage de souris mais aussi la motorique des doigts sur le clavier.

# Gameplay
## Le but du jeu
L'application est mieux désignée par un "outil d'entraînement" qu'un jeu. L'utilisateur peut s'entraîner à la précision des clicks ainsi que la motorique des touches de clavier tout cela au même endroit et de manière intuitive et simple. 
La fenêtre de jeu est divisée en deux parties. D'un côté se présentera un affichage d'une touche clavier à actionner et de l'autre une cible à cliquer avec le pointeur de souris. Lorsque l'utilisateur aura réussi à effectuer les deux tâches, il avance dans le niveau et reçoit éventuellement un score temporaire sur la précision.
Lorsque le niveau est achevé, l'utilisateur reçoit un score définitif sur le niveau. Pour pouvoir avancer dans les niveaux, un certain score de réussite doit être atteint.

# L'éditeur de niveaux
## Fonctionnalité
L'utilisateur a la possibilité de créer ses propres niveaux de jeu, grâce à l'éditeur de niveaux. Ce dernier permet l'ajout, la modification (et éventuellement le partage) de niveaux. En ajoutant des évènements à une barre de déroulement, les possibilités sont infinies.
Lorsque l'utilisateur a fini la création d'un niveau, libre à lui de le modifier ou de simplement jouer le niveau, un score sera aussi calculé en fonction de sa réussite.

Pour l'éditeur de niveaux il faudra certainement implémenter un moyen de stockage de données propriétaire qui fera affaire d'échange avec le programme et l'utilisateur. (Cette thématique sera plus développée lors des prochaines sessions de conception).

## Spécifications Techniques
Afin de faciliter l'édition de niveau, une fonctionnalité supplémentaire sera implémenté dans l'éditeur, le "undo-redo", permettant à l'utilisateur de revenir en arrière dans ses actions et repartir en avant. Cette fonctionnalité sera implémentée grâce au patron de conception "Command Pattern" présenté dans le diagramme ci-dessous.

![image](uploads/e3a28e98705e85f6b7d9ce7337fd6d4f/image.png)

En effet, les actions seront enregistrées sur une pile "UndoEventStack" et lorsque l'utilisateur actionne le "undo", elles seront enlevées de cette pile et mises sur une autre pile "RedoEventStack". Les évènements seront aussi "défaites" et exécuter en fonction de l'action de l'utilisateur (undo ou redo).


## Les niveaux de difficultés
Lors de la selection du niveau de difficulté, plusieurs facteurs de jeu changent. L'utilisateur doit pouvoir selectionner la difficulté et ensuite ressentir un réel changement lors du gameplay. Un exemple serait : les sibles bougent, sont plus petites ou apparaissent pendant moins longtemps à l'écran. 

## Données
Pour pouvoir progresser dans l'entraîneur de précision et motorique, il faut pouvoir voir les données sur la performance actuelle de l'utilisateur. Pour implémenter ceci, il est question d'imaginer un système de point qui note la précision et les reflexes (pour appuyer sur une touche du clavier) de l'utilisateur. (Cette thématique sera plus développée lors des prochaines sessions de conception)

# Les objectifs évolutifs
## Bande de son
Il s'agit d'implémenter la possibilité de jouer avec un fond musical qui collerait avec les évènements QTE ([Wikipedia](https://en.wikipedia.org/wiki/Quick_time_event)).

## Gamification 
Rendre l'application plus attractive en ajoutant des éléments connus de jeux vidéos comme par exemple ceux cités :
* Achievements (des récompenses pour diverses succès que le joueur a pu accomplir)
* Des skins différents des cibles ou même des effets de cibles cassés lors de la réussite
* Entre-autre une monétisation...