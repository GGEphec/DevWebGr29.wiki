# Sécurité

Notre application étant destinée à être utilisée en interne, au sein de l'école, peu de moyens de sécurité sont réellement nécessaires. Cependant il nous a semblé utile d'en implémenter quelques uns.

Les principales données à protéger sont les données concernant les enfants et les parents. Celles-ci se trouvent dans la base de données. Avec la loi RGPD, ces données sont d'autant plus précieuses. Le plus gros risque serait que ces données soient volées et/ou publiées. 
Le risque que cela arrive est assez faible étant donné l'utilisation de l'application uniquement en interne, sur des machines internes, mais ce risque n'est pas nul.

Les données liées aux comptes utilisateurs sont aussi importantes étant donné que des droits sont attribués en fonction du compte avec lequel on se connecte. C'est pourquoi les mots de passe stockés seront hachés.

Avoir un token pour obliger la connexion d'un utilisateur, et ce afin de savoir retracer quelles ont été ses actions.
Limiter la validité de ce token à 12h pour les rôles de secrétaires et de direction, et à 2h pour le rôle de garderie.



Pour limiter les mauvaises manipulations de la base de données, lors de l'utilisation d'une fonction de l'API, celle-ci vérifiera, via le token, que la personne qui essaie de l'utiliser dispose des droits nécessaires.

De plus, des logs de la base de données seront sauvegardés. La base de données sera sauvegardée tous les soirs et sera récupérable durant une semaine.

Afin d'éviter des injections SQL, nous limiterons et validerons les données entrées via des patterns dans le formulaire ainsi qu'une vérification dans l'API avant l'envoi de la requête. 

# Version des logiciels et modules utilisés

Version webstorm utilisée pour le dévelloppement<br>
- 2020.1
	
Version NodeJS<br>
- v12.16.1
	
Version MySQL<br>
- Ver 14.14 Distrib 5.7.29

Version module NodeJS<br>
- cookie-parser: ~1.4.4,
- debug: ~2.6.9,
- express: ~4.16.1,
- express-session: ^1.17.0,
- http-errors: ~1.6.3,
- jsdom: ^16.2.1,
- login: ^0.8.0,
- morgan: ~1.9.1,
- mysql: ^2.18.1,
- pug: 2.0.0-beta11,
- vue: ^2.6.11
	
Version Postman test<br>
- 7.24.0

# Sécurité de la base de données
Pour améliorer la sécurité de notre base de données, nous avons créer un utilisateur avec un mot de passe spécifique qui n'accepte que les requêtes du _Docker_ de l'application. Et celui-ci n'a comme seules permissions que le _SELECT_, le _INSERT_ et le _UPDATE_.<br>
Ainsi nous évitons qu'un utilisateur ne fasse de mauvaise manipulations sur la base de données.