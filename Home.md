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

Pour le front, après avoir bataillé inutilement avec des console.log(), Google mon meilleur ami, m'a suggéré une bibliothèque nommée en toute circonstance... Blessed. Cette bibliothèque ( voir framework ) permettant une gestion fine et presque intuitive du stdr in/out console avec des tableaux scrollables, des listes sélectionnables, du multi-screen et même du curseur souris dans un terminal tty. Le tout configurable à souhait pour la couleur, typo, ect... Finalement c'est un peu surfait React et Angular.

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









 