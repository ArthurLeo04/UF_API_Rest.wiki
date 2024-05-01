Pour stocker la plus grande partie de nos données, nous utilisons une base de donnée SQL.

# Schéma

## Table achievements

Cette table stocke les achievements du jeu.

* id : Identifiant unique généré automatiquement de type UUID.
* nom : Texte représentant le nom de la réalisation.
* description : Texte décrivant la réalisation.
* image : Texte représentant le chemin de l'image associée à la réalisation.

## Table friend_requests

Cette table stocke les demandes d'amitié entre les utilisateurs.
* sender : UUID de l'utilisateur qui envoie la demande.
* receiver : UUID de l'utilisateur qui reçoit la demande.

## Table friends

Cette table stocke les relations d'amitié entre les utilisateurs.
* user1 : UUID de l'utilisateur 1.
* user2 : UUID de l'utilisateur 2.

## Table ranks

Cette table stocke les différents rangs dans le jeu.
* rank : Texte représentant le nom du rang.

## Table roles

Cette table stocke les différents rôles des utilisateurs.
* role : Texte représentant le nom du rôle.

## Table user_achievements

Cette table stocke les réalisations obtenues par les utilisateurs.
* id_user : UUID de l'utilisateur.
* id_achievement : UUID de la réalisation obtenue.

## Table users

Cette table stocke les informations des utilisateurs.
* id : Identifiant unique généré automatiquement de type UUID.
* email : Chaîne de caractères représentant l'adresse e-mail de l'utilisateur.
* username : Chaîne de caractères représentant le nom d'utilisateur.
* password : Chaîne de caractères représentant le mot de passe de l'utilisateur.
* salt : Chaîne de caractères représentant le sel utilisé pour le hashage du mot de passe.
* kill_count : Nombre d'éliminations réalisées par l'utilisateur (par défaut : 0).
* death_count : Nombre de décès subis par l'utilisateur (par défaut : 0).
* rank : Texte représentant le rang de l'utilisateur (par défaut : "Bronze").
* role : Texte représentant le rôle de l'utilisateur (par défaut : "client").
* kd_ratio : Ratio des éliminations sur les décès de l'utilisateur (calcul automatique).


***


# Requêtes html

Pour intéroger notre base de donnée, nous passons par des requêtes html.

## Requêtes /Auth

### Post : /Auth/register

Cette requête permet de s'enregistrer sur notre api. Il est néscessaire d'envoyer un json contenant les clés suivantes : *email*, *username*, *password*.

### Post : /Auth/login

Cette requête permet de se connecter, en mettant dans son corps le json contenant un *username* et un *password*. Cette requête retourne un jeton JWt.

> [!NOTE]
> Nous n'avons pas tout à fait réussi à utiliser le système d'autorisation dans un premier temps. Au lieu d'ajouter le jeton JWT dans le header de chaque requête, nous l'ajoutons donc au body.

## Requêtes /FriendRequest

### Post : /FriendRequest/Received

Permet de récupérer la liste des demandes d'amis reçus par le joueur connecté sous la forme d'une liste des utilisateur qui lui ont envoyé une demande. Cette requête prend en corps le jeton JWT.

### Post : /FriendRequest/Send

Même fonctionnement que pour /Received mais avec toutes les requêtes d'amis que l'on a envoyé.

### Post : /FriendRequest

Ajoute une demande d'amis. Le corps doit contenir les attributs sender et receiver.

### Delete : /FriendRequest/{sender}/{receiver}

Retire une demande d'amis.

## Requêtes /Friends

### Post : /Friends/GetFriendsByUser

Donne tout les amis du joueur connecté. Il faut passer le token JWT dans le corps de la requête.

### Post : /Friends

Ajoute un doublon amis dans la base de donnée. Il faut ajouter dans le corps de la fonction les attributs user1 et user2 qui sont les clés des deux joueurs.

### Delete : /Friends/{user1}/{user2}

Retire de la BD le couple d'amis user1-user2.

## Requêtes /ServerCaching

Ces requêtes n'interroge pas seulement la base de donnée mais aussi *Redis* pour obtenir les serveurs.

### Get : /ServerCaching/entries

Cette requête renvoie tout les serveurs présent sur le *Redis* sous forme de dictionnaire.

### Post : /ServerCaching

Cette requête permet d'ajouter un serveur sur *Redis*. Le corps doit être de la forme ipServer, nbPlayer, avgRank étant respectivement string, int, string. Il est aussi à noter que avgRank doit correspondre à une valeur de rang présent dans la base de donnée.

### Delete : /ServerCaching/{key}

Cette requête retire un serveur avec la clé précisé du *Redis*.

### Post : /ServerCaching/Matchmaking

Cette requête a pour but de renvoyer le serveur optimal pour le joueur en fonction de son rang et de son ratio kill/death. Le corps de la requête doit contenir le token JWT.

> [!NOTE]
> Le matchmaking se fait de la manière suivante : chaque rang correspond à un certain score, le kill/death ratio fait fluctuer ce score. Lorsqu'un joueur cherche un serveur, il est dirigé vers celui avec un score le plus proche du sien.

### Patch : /ServerCaching/update/{key}

Cette requête permet de modifier une valeur dans le *Redis*, avec par exemple le nombre de joueur présent dans le serveur ou le rang du serveur (lorsqu'un joueur arrive dans le serveur, le rang moyen change).

## Requêtes /UserAchievements

### Post : /UserAchievements/GetAchievementsByUser

Cette requête renvoie tout les achievements du joueur connecté. La requête doit contenir dans le corps le token JWT.

### Post : /UserAchievements/{achievementId}

Cette requête ajoute au joueur connecté l'achievement correspondant à l'id précisé. La requête doit contenir le token JWT.

## Requêtes /Users

La table user contient des information sensible, c'est pourquoi les requêtes /Users ne renvoie que les informations suivantes : id, username, rank.

### Post : /Users/JWT

Cette requête permet de récupérer les informations d'un joueur connecté. Le corps de la requête doit contenir le jeton JWT.

### Post : /Users/Dead

Cette requête incrémente le nombre de compteur de mort du joueur connecté. Le corps de la requête doit contenir le token JWT.

### Post : /Users/Kill

Le même fonctionnement que /Users/Dead mais pour le nombre de joueurs tués.



