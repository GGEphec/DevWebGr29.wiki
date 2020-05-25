# Fonctionnement de l'équipe

Dans un premier temps, nous avons surtout travaillé ensemble pour tout ce qui concernait la définition des bases du projet.
Nous avons rencontré notre client et nous avons écrit ensemble les users stories.

Nous avons ensuite ensemble créé le projet et la repository git.


Dans un second temps, afin de développer l'application plus rapidement, nous nous sommes réparti le travail. Chacun devait faire une partie du code correspondant à une des interfaces demandées. Afin d'éviter d'entrer en concurrence avec le code des autres, nous avons travaillé sur des branches séparées.
- Gaël s'est occupé de l'interface 'login' et de la redirection des pages.
- Nathan s'est occupé de l'interface 'garderie'.
- Gaëtan s'est occupé de l'interface 'secrétariat' / 'direction' ainsi que de la base de données.

Lorsque nous avons dû travailler sur notre API, la sécurité et les tests, nous avons fait cela ensemble pour bien distinguer les liens entre les parties.

Afin de s'assurer que tout le monde suivait le rythme et avançait bien, nous faisions une réunion la veille du jour de coaching pour voir quels étaient les points que nous allions aborder lors de celui-ci. Une seconde réunion était généralement planifiée le week-end avec ou sans le client afin de soit lui présenter un état d'avancement soit pour que nous échangions sur nos problèmes respectifs en vue de les solutionner.


|           | Back-end | Front-end | Apprentissage personnel | Rapports, wiki, ... |
|-----------|:--------:|:---------:|:-----------------------:|:-------------------:|
| Gaël      |    20h00 |     06h30 |     05h30               | 02h00               |
| Nathan    |    23h00 |     07h00 |     07h00               | 21h00               |
| Gaëtan    |    23h30 |     07h30 |     04h00               | 21h00               |

Le temps dans la colonne "Apprentissage personnel" peut sembler peu, mais nous n'avons pas fait de distinction, lorsque nous développions, entre l'implémentation et les recherches ponctuelles. Ce temps regroupe surtout les recherches, documentations préalables à une session d'implémentation.

## Workflow Repository GIT

Comme nous l'avons mentionné précédemment, nous avons travaillé en équipe sur le code au moyen d'un repository Git. Celui-ci a été subdiviser en différentes branches afin que nous puissions nous partager le travail plus aisément.

Nous avons donc commencé par créer le repository avec une branche _MASTER_ sur laquelle nous avons ajouter les fichiers de base nécessaire à la réalisation du projet (structure de fichier pour le code, documentation, documents reprenant les liens de recherche, etc, ...).<br>
Ensuite, nous avons créé 2 branches nommées respectivement _API_ et _login_ sur lesquelles nous avons travaillé pendant un certains temps sur les bases du code. Gaël travaillait sur la branche _login_ tandis que Gaëtan et Nathan travaillaient sur la branche _API_ en pair programming.<br>
En approchant de la fin du projet, nous avons créé 2 nouvelles branches, _Token_ et _Garderie_. Cela nous a permis de travailler chacun sur des fonctionnalités spécifiques sans interférer avec les modifications des autres membres du groupe.

Bien entendu, chaque fois qu'une étape importante de développement était terminée nous faisions un _merge_ des différentes branches afin que tout le monde puisse composer avec les dernières modification apportées.

![download 2)](https://user-images.githubusercontent.com/50208294/82726309-7ef95480-9ce3-11ea-8151-e391c5432ab8.png)
