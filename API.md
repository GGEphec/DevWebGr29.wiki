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

### Accès aux élèves avec paramètres
Il est également possible de rajouter des paramètres afin de rechercher de manière plus ciblée un étudiant.
Pour ce faire, vous pouvez rajouter _?name=value_ après _/eleves_ en remplaçant _value_ par le nom ou début de nom que vous souhaitez recherché.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?name=Greve`<br>
Si vous voulez également recherché un prénom en plus du nom, vous pouvez rajouter à la suite du paramètre de nom, _&surname=value_ en remplaçant à nouveau value par le prénom que vous souhaitez rechercher.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?name=Greve&surname=Tom`<br>
Enfin, il est possible de rechercher par id utilisateur en ajoutant à la suite de _/eleves_ le code suivant _?id=value_ ou value est un nombre entier.<br>
Exemple de requête: <br>`http://localhost:3000/api/v1/eleves?id=6<br>`

### Accès aux parents
Pour accéder à la liste de l'ensemble des parents, il faut compléter l'adresse URL de la racine de l'API avec _/parents_.<br>
L'adresse complète est la suivante : <br> `http://localhost:3000/api/v1/parents`