Notre base de données est organisée en 5 tables.
Tout d'abord, nous avons une table _utilisateurs_ qui contient tous les utlisateurs pouvant se connecter à notre application. Dans cette table, nous retrouvons : 
- L'_idUtilisateur_
- Le _login_ qui permet à l'utilisateur de se connecter
- Le _motDePasse_ qui permet à l'utilisateur de se connecter
- Le _nomUtilisateur_ qui permet de savoir quel est l'utilisateur qui se connecte
- Le _prenomUtilisateur_ qui permet de savoir quel est l'utilisateur qui se connecte
- Le _role_ qui permet de savoir quel est le rôle de la personne dans l'organisation de l'école
- Les _droits_ qui permet de savoir quels sont les droits que cette personne a

Ensuite, nous avons les différentes tables permettant de stocker les élèves, leur classes, leur parents et les entrées dans la garderie.
* La table _parents_
   - L'_idParent_ qui permet d'identifier le parent avec son id et permet de faire des clés étrangères
   - Le _nomParent_ qui permet de savoir l'identité du parent
   - Le _prenomParent_ qui permet de savoir l'identité du parent
   - L'_adresse_ qui permet de savoir où envoyer les couriers
   - Le _telephonne_ qui permet de contacter le domicile du parent
   - Le _GSM_ qui permet de contacter le télphonne portable du parent
   - L'_email_ qui permet d'envoyer des e-mails au parent
* La table _classes_
   - L'_idClasse_ qui permet d'identifier la classe sur base de son id et de faire une clé étrangère
   - L'_annee_ qui permet de représenter textuellement l'année dans laquelle un élève se trouve
* La table _eleves_


*La table _garderie_
![Schéma](https://user-images.githubusercontent.com/50208294/82346056-49f4b580-99f6-11ea-91a2-b8fc19db7f65.PNG)
