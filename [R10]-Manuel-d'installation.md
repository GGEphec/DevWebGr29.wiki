Dans un premier temps, nous avons profité du serveur personnel de l'un d'entre nous pour y installer git, nodejs, npm, mysql-server. Ce sont ces programmes qui vont nous permettre d'avoir l'application en ligne.<br>
Dans un second temps, nous avons uploadé les fichiers via FileZilla sur le serveur, nous aurions pu le faire via git également mais FileZilla nous permettait de voir l'arborescence et d'éditer les fichiers directement.<br>
Enfin nous avons exécutés la commande `npm install` pour installer les dépendances puis `npm start` pour lancer notre serveur. <br>

Afin de faciliter le déploiement sur le serveur interne de l'école, nous comptons créer une image docker qui sera alors importée.