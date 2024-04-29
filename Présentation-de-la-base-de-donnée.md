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

## Requêtes Achievements

* Get : api/Achievements : renvoie la liste de tout les achievements dans la bd
* Get : api/Achievements/{id} : renvoie l'achievement avec l'identifiant id
* Put : api/Achievements/{id} : modifie l'achievement avec l'identifiant id
* Post : api/Achievements : ajoute un achievement à la bd
* Delete : api/Achievements/{id} : retire l'achievement de la bd

## Requêtes Auth

## ...
