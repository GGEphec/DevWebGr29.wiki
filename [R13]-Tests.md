# Tests d'intégration
Dans le but de s'assurer du bon fonctionnement de notre API, nous avons réalisé des tests sur celle-ci à l'aide de l'application _Postman_.

Les tests que nous avons effectués ont été différents en fonction des méthodes de l'API appelées ainsi nos tests sur les méthodes _GET_ et _POST_ sont les suivants:

### Les tests effectués pour les méthodes _GET_ de l'API
Ceux-ci sont au nombre de 3 et permettent d'évaluer le fonctionnement correcte de notre API au travers de différents cas de figure.
- Le premier est un test vérifiant que le temps de réponse est inférieur à une valeur déterminée, dans ce cas 200ms. Cela nous permet de nous assurer que l'accessibilité se fait dans des délais raisonnables.
- Le second test vérifie que le code de status renvoyé par notre API est bien "200". Ce qui signifie que la requête effectuée a été exécutée avec succès.
- Le troisième et dernier test que nous avons effectué sur notre méthode _GET_ est un test vérifiant que la réponse renvoyée par l'API correspond bien à ce qui était attendu. Par exemple dans le cas d'un "GET eleve" cela nous renvois bien les informations détaillées des élèves. Pour ce test la vérification se fait sur les données d'un élève (déterminé aléatoirement).

### Les tests effectués pour les méthodes _POST_ de l'API
Pour la méthode _POST_ de notre API, nous avons implémenté un seul test similaire au premier test effectué sur la méthode _GET_.

Il s'agit donc d'un test vérifiant que le temps de réponse est inférieur à une valeur déterminée, dans ce cas 200ms. Cela nous permet de nous assurer que l'accessibilité se fait dans des délais raisonnables.

### Les tests effectués sur les méthodes _PUT_ de notre API
Concernant les méthodes _PUT_ de notre API, nous n'avons pas pu les tester directement à l'aide de _Postman_ car celles-ci nécessitaient l'utilisation des tokens afin d'octroyer les droits ou non à la modification. _Postman_ ne nous permettant pas de gérer les tokens, il nous était par conséquent pas possible de tester nos méthodes _PUT_.