# Mode d'emploi

La première chose à faire lorsque l'on veut utiliser notre programme est de se connecter via la page "login". [http://localhost:3000/login](http://localhost:3000/login)

## L'interface générale
Dans le bandeau supérieur de la page, on peut retrouver le logo de l'école, le nom de celle-ci et un bouton pour se déconnecter. Quand il presse celui-ci, l'utilisateur est déconnecté de sa session et se retrouve sur la page login.


## L'interface _login_
Pour s'authentifier sur la page login, l'utilisateur doit disposer de son nom d'utilisateur et de son mot de passe. Son nom d’utilisateur représente sa fonction dans l'école. Le nom d'utilisateur permettra également de rediriger l'utilisateur vers son interface de travail, si le mot de passe est correct. Le cas échéant, l'utilisateur sera redirigé vers une erreur et sera prié de se reconnecter.


## L'interface _garderie_
Cette page [http://localhost:3000/garderie](http://localhost:3000/garderie) permet à la dame de la garderie d'encoder le matin l'arrivée d'un enfant à la garderie et le soir le départ de celui-ci. <br>

Sur cette page, dans la partie supérieure, on trouve un bandeau permettant l'encodage du nom, de la date, de l'heure et d'un status pour dire s'il s'agit d'une arrivée ou d'un départ.
Afin de faciliter l'introduction des noms, on peut choisir dans le menu déroulant le nom en question ou taper les premières lettres du nom de famille pour accéder directement à la personne.
La date et l'heure sont pré-remplis à chaque rafraichissement de la page à la date et l'heure actuelle, ces données peuvent être changées à la main.
Le choix du status se fait également via une liste déroulante, ne proposant que les 2 choix possibles (soit _Arrivée_ et _Départ_).

En dessous du bandeau d'encodage, se trouve un tableau qui reprend quelles sont les données qui ont déjà été introduites pour cette semaine.

Afin de voir une autre semaine pour vérifier des données, on peut changer l'adresse afin d'accèder à une semaine spécifique. Pour consulter les données d'une semaine spécifique, il faut se rendre à l'url [http://localhost:3000/garderie?semaine=2020-04-28](http://localhost:3000/garderie?semaine=2020-04-28), où '2020-04-28' représente un des jours de la semaine que l'on veut regarder. Des boutons seront disponibles (prochainement) sur les côtés afin de naviguer entre les semaines.


## L'interface secrétariat - direction
### L'interface _secrétariat_ 
Cette interface permet aux personnes du secrétarait de rapidement visualiser tous les élèves de l'école. Ceux-ci sont triés par ordre alphabétique. Afin de pouvoir modifier les données spécifiques à un élève, l'utilisateur peut cliquer sur le bouton détail en bout de ligne. Une fois le bouton _Détail_ pressé, l'interface élève va s'ouvrir avec les données propres à cet élève et ses parents.
Afin d'accentuer la ligne à laquelle on se trouve dans le tableau, celle-ci est mise en légère surbrillance.
En dessous de ce tableau récapitulatif, se trouve un bouton _Nouvel élève_ permettant d'ajouter un élève. Lorsque celui-ci est pressé, on se retrouve sur une interface élève vide.

### L'interface _élève_
Cette interface permet au secrétariat de voir toutes les données d'un élève. Il s'agit de son nom, son prénom, sa date de naissance, sa nationalité, sa classe. Et également les données de ses deux parents, à savoir, leur nom, prénom, adresse, téléphonne, GSM et email.
Une fois une donnée modifiée, il suffit de cliquer sur le bouton _Enregistrer_ correspondant pour que les données soient sauvegardées dans la base de données.
En cas de nouvel élève, les données sont vides mis à part la nationalité qui est pré-remplie à "BELGIUM" mais modifiable ; une fois que les données sont complétées, un appui sur le bouton _Enregistrer_ enregistrera ces données dans la base de données.

Tout en bas de cette interface, se trouve un bouton _Retour_ pour revenir au tableau contenant tous les élèves.

