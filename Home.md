Bienvenue sur ce wiki ayant pour but d'expliquer la réalisation du code fourni dans ce repository.

# Sommaire : 
- Introduction sur les choix technologiques 
- Infrastructure
- Installation et exécution (voir également le read.me racine)
- Explication de code
- Conclusion et feed-back

## Introduction sur les choix technologiques :

L'une des qualités premières d'un développeur est sa feignantise... heu... pardon son PRAGMATISME. Un sage à dit un jour ( probablement un dev qui fait du web ) : 'Inutile de réinventer la roue à chaque fois'. En vertu de cet adage magnifique, mon 1er reflex après avoir lu l'énoncé de l'exercice fut de faire une recherche Google. A ma grande surprise de voir bon nombre de tutoriel proposant des chats se reposant sur du Web Socket, j'ai décider de tout de même réinventer la roue à ma façon ( histoire ne pas passer pour une bille )...

En effet le 1er reflex serait de partir sur du WebSocket pour faire du temps réel. Or une application de chat ne nécessite aucunement ce genre de technologie. En cas pratique, une interaction réseau est nécessaire seulement lors de l'envoie du message. Durant la lecture ou les rédactions des messages, les flux WebSockets restent ouvert inutilement encombrant alors le réseau. La fameuse roue carrée. 

Et pourtant... Cela serait sans compter sur la technologie Apache CouchDB et son équivalant client javascript PouchDB. Grossièrement, couchdb est un backend no-sql embarquant des fonctionnalités http. Sa grande force repose essentiellement sur des mécanismes de réplication entre BDDs distantes et locales permettant ainsi une puissante gestion de la synchronisation. 

Pour le front, après avoir bataillé inutilement avec des console.log(), Google mon meilleur ami, m'a suggéré une bibliothèque nommée en toute circonstance... Blessed. Cette bibliothèque ( voir framework ) permet une gestion fine et presque intuitive du stdr in/out console avec des tableaux scrollables, des listes sélectionnables, du multi-screen et même du curseur souris dans un terminal tty. Le tout configurable à souhait pour la couleur, typo, ect... Finalement c'est un peu surfait React et Angular.

## Infrastructure : 

Une image vaut mieux que de grands discours...

[[https://github.com/fabdao/chat-centreon/blob/main/docs/chat-centreon%20infra-small.png|Schéma infrastructure]]

## Installation et exécution :

_**Il est nécessaire comme pré-requis d'avoir sur sa machine Nodejs et Git d'installés.**_

### Installation :
1 - La 1ère étape consiste à cloner le repository :

- `git clone https://github.com/fabdao/chat-centreon.git`

2 - Ensuite il faut se déplacer dans le dossier courant :

- `cd ./chat-centreon`

3 - Et enfin pour finir, installer les dépendances :

- `npm install`

### Exécution :
4.2 - Comme l'informatique est une science exacte, la commande suivante devrait exécuter le programme : 

- `node index.js`

[[https://github.com/fabdao/chat-centreon/blob/main/docs/chat.png|Capture écran chat]]

Petite astuce, durant l’initialisation du chat, des questions vous seront posées. Appuyer sur entrer en laissant le champ vide pour binder la valeur par défaut entre parenthèse.

[[https://github.com/fabdao/chat-centreon/blob/main/docs/init.png|Capture écran initialisation]]

Une instance maison de couchDB, avec son interface graphique Fauxton, est disponible à l'adresse suivante : http://frozen-coffee.ddns.net:5984/_utils

[[https://github.com/fabdao/chat-centreon/blob/main/docs/fauxton.png|Capture écran fauxton]]

# Explication de code :

### Intrastructure :

- src : contient les sources du programmes
- node_mobules : contient les dépendances & modules npm
- logs : contient les logs des adresses ip utilisateurs ( non versionné )
- docs : contient images pour illustrer ce wiki
- users : contient les fichiers de la base de données locales ( non versionné )
- messages : contient les fichiers de la base de données locales ( non versionné )
- config : contient un fichier de configuration

### Le code par fichier :

- index.js : Le point d'entrée du code. La procédure suit un schéma simple. On instancie les supers objects puis on lance la fonction askConfig() qui gère la surchage de la configuration. Ensuite on procède à un appel asynchrone en pyramide avec le login, puis la mise à jour du flag 'connected' en BDD, puis on fetch les infos utilisateurs et les messages pour enfin hydrater les buffers d'affichage.

- askConfig.js : Une fonction simple pour demander à utilisateur s'il souhaite surchargé la configuration par défaut contenu dans le dossier ./config/backend.js.

- logs.js : objet super simple pour les logs. L'inspiration n'était pas au rendez-vous sur le data mining à logger.

- display.js : Super objet pour la gestion de l'affichage via Blessed. Initialise les différents buffers et composant lié à l'affichage et aux inputs.

- users.js & messages.js : Ces deux fichiers correspondent au cœur du programme avec la gestion via PouchDB de la synchronisation et des appels en BDD respectifs.

# Conclusion et feedback :

Le codage d'un chat en ligne de commande en nodeJS, malgré l'apparente simplicité c'est montré plutôt challengeant. Néanmoins je suis confiant sur le choix des technos. Je recommande vivement l'utilisation de CouchDB et PouchDB pour la gestion du Backend. En terme de temps,
j'ai consacré 3-4 heures par jours du mardi au vendredi puis une nocturne le dimanche avec un ratio 60-40 entre veille et code. L'affichage notamment a été re-factorisé plusieurs fois pour finalement retenir la bibliothèque Blessed pour un rendu fonctionnel.

L'énoncé étant plutôt ouvert, j'espère avoir fournies les fonctionnalités demandées bien que certains points était sujet à interprétation notamment l'observabilité et les logs. La gestion du temps fut je pense le vrai challenge de cet exercice. 

Comme disait Montesquieu :
_Le mieux est le mortel ennemi du bien._

Je pense sincèrement avoir fait de mon mieux dans le temps imparti et j'espère que le résultat est bien (bon) et qu'il me permettra de continuer l'aventure avec Centreon.  

Dans l'attente de chatter prochainement avec vous...

Un grand merci pour votre lecture de ce wiki. :+1: 







 