# Choix Technologiques

## Back-End : NodeJS [R4]
Nous avons choisi d’utiliser Node.Js comme language principal pour notre projet avec comme infrastructure Express.
Notre choix c’est porté sur différents points positifs :
1. Node.js est relativement nouveau. Il fournit donc un large choix de nouveaux plugins qui sont conçus selon l’approche architecturale moderne.
2. Node.js fournit une structure de programmation qui rend facile à comprendre et à entretenir le code. Cela facilite la structure et l’organisation des tâches des programmeurs.
3. Node.js possède une vitesse (en performance) très élevée et c’est le principal avantage de l’utiliser.
4. Node.js est utile lorsqu’il il y a de nombreuses connexions car il ne nécessite que peu de mémoire ce qui accélère la vitesse.

Nous hésitions avec le langage PHP mais Node était le bon choix pour nous car :
* Node.js est plus sécurisé que PHP. En fait, le principal problème avec PHP est la sécurité et beaucoup d’alternatives ont été lancées au cours des dernières années pour surmonter avec cela.
* La majorité du groupe ne connaissait pas le PHP et se sentait plus à l’aise avec le JavaScript pour ce projet.

Pourquoi choisir Express ?
Lors du workshop sur Node.js, le framework Express.js a été mis en valeur pour des attraits qui nous intéressent sur ce projet :
* Le routage "dynamique"
* Les middlewares
* Les templates EJS


***

## Back-End : Base de données [R7]
Nous avons donc décidé de l’utiliser pour ce projet.
Pour la Gestion des bases de données, nous avons choisi d’utiliser MySQL, voici 10 raisons :
1. Evolutivité et diversité d’emploi
2. Performances élevées
3. Haute fiabilité et Facile d’accès
4. Outil déjà maitrisé par les élèves.
5. Standard pour la plupart des sites
6. Bonne Sécurité des bases de données
7. Application compréhensive
8. Facilité de Gestion
9. Liberté de l’Open Source 
10. Adapté à notre projet, fonctionne bien avec le node.js


***


## Front-End : Vue [R3]
Pour la partie front-end de notre application, nous avons décidé de nous tourner vers Vue qui nous semble le plus adapté pour diverses raisons que nous allons détailler ci-dessous. Ce choix technologique s’est fait principalement entre 2 possibilités parmi tant d’autres qui se présentaient à nous, c’est-à-dire entre Vue et Angular.

### Popularité
Tout d’abord, nous avons débuté nos recherches afin d’en apprendre un peu plus sur les Framework que sont Vue et Angular, et nous avons découvert qu’en terme de popularité ceux-ci étaient assez proche mais avec un léger avantage pour Vue.
De plus, ce dernier bénéficie d’une documentation très riche car étant développé sous licence Open-Source. Il est également très bien entretenu et sa communauté grandissante ne cesse de le faire évoluer, c’est pourquoi il nous semble prometteur sur du long terme.

### Performance
Un avantage conséquent de Vue est qu’il utilise un DOM virtuel contrairement à Angular ! Ce qui signifie que plutôt que de travailler directement sur notre DOM dit réel, on travaille avec une copie du DOM original et qu’une fois les mises à jour effectuées dans le DOM virtuel, nous pouvons effectuer les modifications sur le DOM original de manière ciblée et optimisée.
Cela permet de gagner en efficacité et en rapidité même si à notre niveau les gains possibles sont très minimes.

### Accessibilité globale
Dernier élément qui a été déterminant dans notre choix, la courbe d’apprentissage globale de ces Framework. En effet, Vue a une courbe d’apprentissage plus abordable et plus douce dans sa première partie comparée à Angular. Tandis que ce dernier possède une courbe plus douce passé un certain niveau déjà relativement avancé.

![](https://formationjavascript.com/wp-content/uploads/angular_vs_react_vs_vue.png)

Étant donné les délais que nous avons, il nous semble par conséquent plus judicieux de choisir quelque chose d’accessible et maitrisable plus rapidement afin de pouvoir nous concentrer pleinement sur l’ensemble du projet.