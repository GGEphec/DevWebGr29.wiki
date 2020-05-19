# API

## Méthode de création
Pour notre API, nous avons créé un fichier _"api.js"_ dans lequel nous avons regroupé l'ensemble de notre code permettant d'avoir accès à nos ressources.

## Documentation

### Racine de l'API
La racine URL de notre API est la suivante: <br> `http://localhost:3000/api/v1`

Si une erreur 404 venait à apparaitre lors de l'accès à une ressource, commencez par vérifier que l'adresse URL de la racine est bien correcte. 

### Accès aux élèves
Pour accéder à la liste de l'ensemble des élèves, il faut compléter l'adresse URL de la racine de l'API avec _/eleves_.<br>
L'adresse complète est la suivante : <br> `http://localhost:3000/api/v1/eleves`

Lorsque l'on fait appel à cette branche de l'API, on reçoit une liste de donnée au format JSON reprenant l'ensemble des élèves avec leurs informations personnels. C'est-à-dire leur id, nom, prénom, date de naissance, nationalité, id de classe, année dans laquelle ils sont et ids de leurs parents.

### Accès aux élèves avec l'id de l'élève
Pour accéder aux données d'un élève en fonction de son id, il faut compléter l'adresse URL de la racine de l'API avec _/eleves_ suivi d'un paramètre reprenant son id.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?id=6<br>`

Lorsque l'on effectue cet appel à l'API, on reçoit un ensemble de données au format JSON reprenant les informations connue pour le parent désigné. Ces données sont les suivantes, id de l'élève, nom, prénom, date de naissance, nationalité, id de classe, année dans laquelle ils sont et ids de leurs parents.

### Accès aux parents en fonction de leur id
Pour accéder aux données d'un parent en fonction de son id, il faut compléter l'adresse URL de la racine de l'API avec _/parents_ suivi d'un paramètre reprenant son id.<br>
L'adresse complète est la suivante : <br> `http://localhost:3000/api/v1/parents?id=xx`

Lorsque l'on effectue cet appel à l'API, on reçoit un ensemble de données au format JSON reprenant les informations connue pour le parent désigné. Ces données sont les suivantes, id du parent, nom, prénom, adresse, téléphone, numéro de GSM et adresse email.

### Modification/Création de parents
Pour effectuer une modification des données d'un parent existant ou ajouter un parent dans la base de donnée, il faut passer par l'intermédiaire d'un formulaire à insérer sur la page servant à envoyer les informations de modification ou de création.
Pour ce faire il faut créer un formulaire ayant au minimum les paramètres suivants : <br>
`form(method='POST' action='api/v1/parents' ...)`<br>

Ce formulaire doit également contenir des champs spécifiques permettant d'entrer les valeurs nécessaire à l'exécution du _POST_. <br>
Ces champs étant les suivants : <br>
- un champ permettant d'entrer l'id du parent
- un champ permettant d'entrer le nom
- un champ permettant d'entrer le prénom
- un champ permettant d'entrer l'adresse
- un champ permettant d'entrer le numéro de téléphone
- un champ permettant d'entrer le numéro de GSM
- un champ permettant d'entrer l'adresse email

Une fois le POST effectué correctement, un status _200_ rafraichi les données ce qui permet d'avoir celle-ci à jour dans la base de donnée.

### Modification/Création d'élèves
Pour effectuer une modification des données d'un élève existant ou ajouter un élève dans la base de donnée, il faut passer par l'intermédiaire d'un formulaire à insérer sur la page servant à envoyer les informations de modification ou de création.
Pour ce faire il faut créer un formulaire ayant au minimum les paramètres suivants : <br>
`form(method='POST' action='api/v1/eleves' ...)`<br>

Ce formulaire doit également contenir des champs spécifiques permettant d'entrer les valeurs nécessaire à l'exécution du _POST_. <br>
Ces champs étant les suivants : <br>
- un champ permettant d'entrer l'id de l'élève
- un champ permettant d'entrer l'id du parent 1 de l'élève
- un champ permettant d'entrer l'id du parent 2 de l'élève
- un champ permettant d'entrer le nom
- un champ permettant d'entrer le prénom
- un champ permettant d'entrer la date de naissance
- un champ permettant d'entrer la nationalité
- un champ permettant d'entrer l'id de la classe
- un champ permettant d'entrer l'année dans laquelle se trouve l'élève

Une fois le POST effectué correctement, un status _200_ rafraichi les données ce qui permet d'avoir celle-ci à jour dans la base de donnée.

### Modification/Création d'élèves
Pour effectuer une modification des données d'un élève existant ou ajouter un élève dans la base de donnée, il faut passer par l'intermédiaire d'un formulaire à insérer sur la page servant à envoyer les informations de modification ou de création.
Pour ce faire il faut créer un formulaire ayant au minimum les paramètres suivants : <br>
`form(method='POST' action='api/v1/eleves' ...)`<br>

Ce formulaire doit également contenir des champs spécifiques permettant d'entrer les valeurs nécessaire à l'exécution du _POST_. <br>
Ces champs étant les suivants : <br>
- un champ permettant d'entrer l'id de l'élève
- un champ permettant d'entrer l'id du parent 1 de l'élève
- un champ permettant d'entrer l'id du parent 2 de l'élève
- un champ permettant d'entrer le nom
- un champ permettant d'entrer le prénom
- un champ permettant d'entrer la date de naissance
- un champ permettant d'entrer la nationalité
- un champ permettant d'entrer l'id de la classe
- un champ permettant d'entrer l'année dans laquelle se trouve l'élève

Une fois le POST effectué correctement, un status _200_ rafraichi les données ce qui permet d'avoir celle-ci à jour dans la base de donnée.