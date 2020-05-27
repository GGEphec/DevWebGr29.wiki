# Sécurité

Notre application étant destinée à être utilisée en interne, au sein de l'école, peu de moyens de sécurité sont réellement nécessaires. Cependant il nous a semblé utile d'en implémenter quelques uns.

Les principales données à protéger sont les données concernant les enfants et les parents. Celles-ci se trouvent dans la base de données. Avec la loi RGPD, ces données sont d'autant plus précieuses. Le plus gros risque serait que ces données soient volées et/ou publiées. 
Le risque que cela arrive est assez faible étant donné l'utilisation de l'application uniquement en interne, sur des machines internes, mais ce risque n'est pas nul.

Les données liées aux comptes utilisateurs sont aussi importantes étant donné que des droits sont attribués en fonction du compte avec lequel on se connecte. C'est pourquoi les mots de passe stockés seront hachés.

Avoir un token pour obliger la connexion d'un utilisateur, et ce afin de savoir retracer quelles ont été ses actions.
Limiter la validité de ce token à 12h pour les rôles de secrétaires et de direction, et à 2h pour le rôle de garderie.



Pour limiter les mauvaises manipulations de la base de données, lors de l'utilisation d'une fonction de l'API, celle-ci vérifiera, via le token, que la personne qui essaie de l'utiliser dispose des droits nécessaires.

De plus, des logs de la base de données seront sauvegardés. La base de données sera sauvegardée tous les soirs et sera récupérable durant une semaine.

Afin d'éviter des injections SQL, nous utilisons des _placeholders_ pour faire nos requêtes SQL. Ce qui empêche l'injection des données SQL via les champs textes.

Dans le but d'éviter que les mots de passes puissent être vulnérables à d'éventuelles attaques, nous avons haché ceux-ci en _SHA3_ afin qu'ils ne puissent être lisibles par quiconque de mal intentionné.

# Token
 
Pour approfondir la sécurité et le routing de notre site, nous avons dû limiter l'accès aux pages garderie et secrétariat seulement pour les utilisateurs ayant accès à ces pages. Dans ce but, nous avons décidé d'implémenter un système de token.

A chaque nouvelle connexion, l'utilisateur introduit son nom d'utilisateur et son mot de passe, si ils sont corrects, il gagne l'accès à la page dédiée à cet utilisateur. pour ne pas que l'utilisateur aie accès à toutes les pages disponibles, la personne connectée se voit attribuer un token,un message cryptée, contenant son nom d'utilisateur.

A chaque appel de page, nous vérifions que les droits sont respectés et si la personne n'a pas accès à la page qu'elle souhait accéder, elle est déconnectée et renvoyée à la page de login.

Pour les tokens, nous avons utilisés JWT(JSON web token), et les tokens sont placés dans une base de données mySql puis supprimés à chaque fin d'utilisation. La vérification de ses token se fait via le middleware, une fonction appelée dès que l'on charge une page.

# HTPPS
Lors de notre dernier coaching, il nous a été demander de mettre le site en HTPPS, même si celui-ci ne sera utilisé qu'en interne.<br>
Nous avons ajouté cette sécurité et nous l'avons testée en local. Celle-ci fonctionne (voir branche [HTTPS](https://github.com/GGEphec/DevWebGr29/tree/HTTPS)). Cependant, nos navigateur nous informe que les certificats ne sont pas valides car non officiels.<br>
Afin de ne pas restreindre l'utilisation de l'application en ligne, nous n'avons pas mergé cette branche avec la master car des erreurs de certificats sont plus allarmantes pour un utilisateur qu'un site en http. En effet, quelques sites officiels sont encore en http sans que cela ne pose de problèmes aux utilisateurs.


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
Pour améliorer la sécurité de notre base de données, nous avons créé un utilisateur avec un mot de passe spécifique qui n'accepte que les requêtes du _Docker_ de l'application. Et celui-ci n'a comme seules permissions que le _SELECT_, le _INSERT_ et le _UPDATE_.<br>
Ainsi nous évitons qu'un utilisateur ne fasse de mauvaise manipulations sur la base de données.
Lorsque notre API fait une requête vers la base de données, la requête utilise des _placeholders_ afin d'éviter les SQL Injections.