Notre application étant destinée à être utilisée en interne, au sein de l'école, peu de moyen de sécurité sont réellement nécessaire. Cependant il nous a semblé utile d'en implémenter quelques uns.

Les principales données à protéger sont les données concernant les enfants et les parents. Celles-ci se trouvent dans la base de données. Avec la loi RGPD, ces données sont d'autant plus précieuses. Le plus gros risque serait que ces données soient volées et/ou publiées. 
Le risque que cela arrive est assez faible étant donné l'utilisation de l'application uniquement en interne, sur des machines internes, mais pas nul.

Les données liées aux comptes utilisateurs sont aussi importantes étant données que des droits sont attribués en fonction du compte avec lequel on se connecte. C'est pourquoi les mots de passe stockés seront hachés.

Avoir un token pour obliger la connexion d'un utilisateur, et ce afin de savoir retracer quelles ont été ses actions.
Limiter la validité de ce token à 12h pour les rôles de secrétaires et de direction, et à 2h pour le rôle de garderie.



Pour limiter les mauvaises manipulation de la base de données, celle-ci disposera de groupe d'utilisateur ayant des droits spécifiques selon les tables.
- Garderie : READ sur eleves et WRITE sur garderie
- Secrétariat : READ et WRITE sur eleves
- Direction : READ et WRITE sur toutes les tables exceptées la table utilisateurs

De plus des logs de la base de données seront sauvegardés. La base de donnée sera sauvegardée tous les soirs et sera récupérable durant une semaine.

Afin d'éviter des SQL injections, nous limiterons et validerons les données entrées via des patterns dans le formulaire ainsi qu'une vérification dans l'API avant l'envoi de la requête. 

