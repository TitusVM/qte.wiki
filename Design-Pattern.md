# Command Pattern
Selon [Wikipedia.org](https://en.wikipedia.org/wiki/Command_pattern), le patron de conception "Command pattern" permet la séparation du code d'une action et le code qui appelle cette action. Il s'agit de séparer les actions de la logique du programme afin de rendre le code exécuteur d'actions générique et indépendant des actions. Cette fonctionnalité est très utilie dans le cadre de l'éditeur de niveaux dans Qt-E afin de permettre à l'utilisateur de revenir en arrière sur ses actions (undo) et de refaire des actions (redo). 

Une représentation peut-être étudiée dans le diagramme ci-dessous.

![image](uploads/9e7ff80f20dd0456295c56e6fbd29f7f/image.png)

Les deux piles servent à enregistrer les actions performées ou "défaites". L'interface Event est peu définie pour l'instant mais servira pour créer les évènements et actions à stocker dans les piles d'enregistrement.


