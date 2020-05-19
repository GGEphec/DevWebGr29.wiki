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

### Accès aux élèves avec paramètres --------- TOUJOURS UTILE ? ---------
Il est également possible de rajouter des paramètres afin de rechercher de manière plus ciblée un étudiant.
Pour ce faire, vous pouvez rajouter _?name=value_ après _/eleves_ en remplaçant _value_ par le nom ou début de nom que vous souhaitez recherché.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?name=Greve`<br>
Si vous voulez également recherché un prénom en plus du nom, vous pouvez rajouter à la suite du paramètre de nom, _&surname=value_ en remplaçant à nouveau value par le prénom que vous souhaitez rechercher.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?name=Greve&surname=Tom`<br>
Enfin, il est possible de rechercher par id utilisateur en ajoutant à la suite de _/eleves_ le code suivant _?id=value_ ou value est un nombre entier.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?id=6<br>`

### Accès aux parents en fonction de leur id
Pour accéder aux données d'un parent en fonction de son id, il faut compléter l'adresse URL de la racine de l'API avec _/parents_ suivi d'un paramètre reprenant son id.<br>
L'adresse complète est la suivante : <br> `http://localhost:3000/api/v1/parents?id=xx`

Lorsque l'on effectue cet appel à l'API, on reçoit un ensemble de données au format JSON reprenant les informations connue pour le parent désigné. Ces données sont les suivantes, id du parent, nom, prénom, adresse, téléphone, numéro de GSM et adresse email.

