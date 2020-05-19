# Diagramme base de données

Notre base de données est organisée en 5 tables.
Tout d'abord, nous avons une table _utilisateurs_ qui contient tous les utlisateurs pouvant se connecter à notre application. Dans cette table, nous retrouvons : 
- L'_idUtilisateur_
- Le _login_ qui permet à l'utilisateur de se connecter
- Le _motDePasse_ qui permet à l'utilisateur de se connecter
- Le _nomUtilisateur_ qui permet de savoir quel est l'utilisateur qui se connecte
- Le _prenomUtilisateur_ qui permet de savoir quel est l'utilisateur qui se connecte
- Le _role_ qui permet de savoir quel est le rôle de la personne dans l'organisation de l'école
- Les _droits_ qui permet de savoir quels sont les droits dont cette personne dispose

Ensuite, nous avons les différentes tables permettant de stocker les élèves, leur classes, leur parents et les entrées dans la garderie.
* La table _parents_
   - L'_idParent_ qui permet d'identifier le parent avec son id et permet de faire des clés étrangères
   - Le _nomParent_ qui permet de savoir l'identité du parent
   - Le _prenomParent_ qui permet de savoir l'identité du parent
   - L'_adresse_ qui permet de savoir où envoyer les couriers
   - Le _telephonne_ qui permet de contacter le domicile du parent
   - Le _GSM_ qui permet de contacter le téléphonne portable du parent
   - L'_email_ qui permet d'envoyer des e-mails au parent
* La table _classes_
   - L'_idClasse_ qui permet d'identifier la classe sur base de son id et de faire une clé étrangère
   - L'_annee_ qui permet de représenter textuellement l'année dans laquelle un élève se trouve
* La table _eleves_
   - L'_idEleve_ qui permet d'identifier l'élève et sert dans une clé étrangère
   - Le _nomEleve_ qui permet de savoir l'identité de l'élève
   - Le _prenomEleve_ qui permet de savoir l'identité de l'élève
   - La _naissance_ qui permet de savoir la date de naissance de l'élève
   - La _nationalite_ qui permet de savoir la nationalité de l'élève, par défaut cette valeur est "BELGIUM"
   - L'_idClasse_ qui permet de savoir dans quelle classe l'élève est via la clé étrangère
   - Le _parent1Id_ qui permet de savoir le premier parent de l'élève via la clé étrangère
   - Le _parent2Id_ qui permet de savoir le second parent de l'élève via la clé étrangère 
* La table _garderie_
   - L'_idGarderie_ qui permet d'avoir un id unique pour chaque entrée
   - L'_idEleve_ qui permet de savoir quel est l'élève qui est arrivé / parti de la garderie 
   - Le _jour_ qui permet de savoir quand l'élève est arrivé / parti de la garderie
   - La _dateoutin_ qui permet de savoir quand l'élève est arrivé / parti de la garderie
   - L'_heure_ qui permet de savoir quand l'élève est arrivé / partit de la garderie
   - L'_outin_ qui permet de savoir si l'élève est parti ou arrivé de la garderie

![Schéma](https://user-images.githubusercontent.com/50208294/82354797-9abddb80-9a01-11ea-9cdc-71b0742df8a4.PNG)

Comme on peut le voir sur le schéma, nous utilisons des clés étrangères afin de pouvoir faire le lien entre 
  - un élève et ses parents via l'id du parent
  - un élève et sa classe via l'id de la classe
  - une entrée dans la garderie et l'élève via l'id de l'élève 
