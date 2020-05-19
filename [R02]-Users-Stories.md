# Users Stories

## US01 - Utilisateur - Se Connecter
En tant qu'utilisateur de l'application, je souhaite pouvoir me connecter avec un mon identifiant et mon mot de passe quand je clique sur le bouton "se connecter".

## US02 - Utilisateur - Rediriger vers ma page
En tant qu'utilisateur, une fois connecté, je souhaite être redirigé vers ma page de travail en fonction de mes droits.

| Role | Droit | Page de travail |
|:------:|:-------:|:-----------------:|
| Directeur | 1 | Secretariat |
| Secrétaire | 2 | Secrétariat|
| Garderie | 3 | Garderie |

## US03 - Garderie - Arrivée & Départ
En tant que responsable de la garderie, je souhaite pouvoir ajouter une nouvelle entrée au tableau des garderies. Pour ce faire je dois pouvoir entrer le nom & prénom d'un élève, une date, une heure et une valeur déterminant si c'est une "arrivée" ou un "départ". Le tout doit être sauvegardé dans la DB lorsque je clique sur le bouton "Enregistrer".

## US04 - Garderie - Arrivée & Départ : Choix de l'élève
En tant que responsable de la garderie, pour plus de facilité je souhaite pouvoir sélectionner un élève particulier dans un menu déroulant lorsque je dois ajouter une arrivée ou un départ de la garderie.

## US05 - Garderie - Arrivée & Départ : Choix de la valeur d'arrivée ou de départ de la garderie
En tant que responsable de la garderie, je souhaite pouvoir entrer la valeur définissant une arrivée ou un départ lorsque je dois ajouter une entrée à la garderie, ceci afin d'être uniforme dans les valeurs d'entrée possibles (uniquement 2 choix possibles dans ce cas).

## US06 - Garderie - Consulter la liste des arrivées et des départs
En tant que responsable de la garderie, je souhaite pouvoir consulter, dans un tableau, l'ensemble des élèves qui ont été présents à la garderie pour une semaine spécifiquement choisie par l'utilisateur. Je dois pouvoir consulter les informations suivantes relatives à l'élève : Le nom, le prénom, l'année dans laquelle se trouve l'élève, la date et l'heure à laquelle l'arrivée ou le départ de la garderie est enregistrée, une indication quant à l'état d'arrivée ou départ de la garderie.

## US07 - Garderie - Gestion des erreurs d'encodage
En tant que responsable de la garderie, je souhaite qu'il y ait un message d'erreur qui s'affiche à l'écran si j'entre une valeur erronée pour la date, l'heure, la valeur d'arrivée ou de départ en fonction de l'heure.

## US08 - Secrétariat - Affichage élèves
En tant que secrétaire, je souhaite, sur ma page de travail, voir tous les élèves de l'école par ordre alphabétique

## US09 - Secrétariat - Gestion élèves : Afficher détails
En tant que secrétaire, je souhaite pouvoir visualiser les données précises d'un élève une fois celui-ci séléctionné via le bouton "Détails" de sa ligne

## US10 - Secrétariat - Gestion élèves : Modifier détails
En tant que secrétaire, je veux pouvoir modifier les données d'un élève ou de ses parents et que cela soit enregistré dans la base de données quand je clique sur le bouton "Sauvegarder".

## US11 - Direction - Gestion élèves : Création
En tant que directeur, je souhaite pouvoir ajouter un élève et ses parents à la base de données après avoir chargé la page permettant la création d'un nouvel élève et cliqué sur le bouton "Sauvegarder"