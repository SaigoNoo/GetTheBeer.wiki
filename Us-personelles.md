# Résumé coaching 5.b
```diff
+ Chaque étudiant a bien décrit entièrement et soigneusement sa User story personnelle, comme attendu. 
+ Chaque étudiant indique ici quelle est sa US personnelle et indique le lien pour pouvoir accéder à sa description.
```

Pour rappel, les **US individuelles**, à valider avec un coach, sont :
* spécifiques à votre projet (pas générique comme une page de login ou de changement de mot de passe par exemple)
* "intéressantes", c'est-à-dire qui fait intervenir des compétences pertinentes, avec backend et frontend
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences
* relativement prioritaires, pour qu'elle soit réalisées tôt dans le projet
* pour lesquelles l'analyse et le testing seront particulièrement soignés
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)
(voir : https://github.com/EphecLLN/Dev-Web-2024/wiki/US-personelles-videos)

Pour rappel, une **US analysée** comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code ou numéro ou nom unique permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un (et un seul) ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également (probablement dans le gestionnaire de tâches) avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, ...
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

# 1. Liste des US personnelles par étudiant avec les liens pour y accéder

## Tristan
https://youtu.be/U__z3xdw0Vc

https://youtu.be/MoVbIZMkQq4

* Ajouter un ami #19

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=ami&pane=issue&itemId=99543522&issue=SaigoNoo%7CGetTheBeer%7C19)

En tant qu'utilisateur, je veux pouvoir ajouter un ami à ma liste d'amis afin de faciliter les interactions et le suivi de mes relations sur la plateforme.

Cette fonctionnalité permet à un utilisateur connecté de rechercher un autre utilisateur et de l'ajouter en ami
L’interface comprend :

     - Un champ de recherche par pseudo

     - Un bouton « Ajouter » visible

     - Une confirmation visuelle en cas de succès ou d’erreur


* Supprimer un ami #24

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=ami&pane=issue&itemId=99544791&issue=SaigoNoo%7CGetTheBeer%7C24)

En tant qu'utilisateur, je veux pouvoir supprimer un ami de ma liste d'amis afin de garder le contrôle sur mes relations.

Permet à un utilisateur de retirer quelqu’un de sa liste d’amis.

     - Début : L’utilisateur est connecté et accède à sa liste ou au profil d’un ami.

     - Fin : L’ami n’apparaît plus dans la liste.

* Voir mon profil #14

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=profil&pane=issue&itemId=99542869&issue=SaigoNoo%7CGetTheBeer%7C14)

En tant qu'utilisateur, je veux pouvoir consulter mon propre profil afin de vérifier et modifier mes informations personnelles si nécessaire.

L’utilisateur accède à une page affichant ses informations personnelles (pseudo, email, photo de profil, etc.).

     - Début : L’utilisateur est connecté.
     - Fin : Le profil s’affiche correctement, sans erreur.

* Voir ma liste d'amis #20

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=ami&pane=issue&itemId=99544317&issue=SaigoNoo%7CGetTheBeer%7C20)

En tant qu'utilisateur, je veux pouvoir accéder à la liste de mes amis afin de visualiser facilement les personnes avec lesquelles je suis connecté.

L’utilisateur accède à une page listant tous ses amis, avec leur nom, leur photo, et un lien vers leur profil.

     - Début : L’utilisateur est connecté.
     - Fin : La liste s’affiche avec tous les amis actuels.

## Thomas

* Lancer une partie #26

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1?pane=issue&itemId=99545135&issue=SaigoNoo%7CGetTheBeer%7C26)

En tant qu’utilisateur, je veux pouvoir démarrer une partie pour tenter de gagner des bières.

Cette US doit permettre de :

     - Rejoindre la page de jeu

     - Lancer une partie via un bouton

     - Faire tourner la roulette

* Systeme de hasard #27

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1?pane=issue&itemId=99545212&issue=SaigoNoo%7CGetTheBeer%7C27)

En tant qu’utilisateur, je veux que le jeu repose sur un principe de hasard pour que chaque partie soit imprévisible.

Cette US comprend :

     - La methode de hasard (Liste de valeurs)

     - Truquer la roulette pour le debugging

     - Verifier si c'est une partie gagnante ou non

* Choix des adversaires #55

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1?pane=issue&itemId=99545212&issue=SaigoNoo%7CGetTheBeer%7C27)

En tant qu’utilisateur, je veux pouvoir choisir contre qui jouer.

Cette US comprend :

     - Le choix d'adversaire parmi les utilisateurs

     - La verification des conditions de jeu (nombre de bieres en reserve...)

* Choix des adversaires #55

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1?pane=issue&itemId=107270487&issue=SaigoNoo%7CGetTheBeer%7C55)

En tant qu’utilisateur, je veux pouvoir choisir contre qui jouer.

Cette US comprend :

     - Le choix d'adversaire parmi les utilisateurs

     - La verification des conditions de jeu (nombre de bieres en reserve...)



## Arnaud

* rajouter un utilisateur dans la base de données #48

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=assignee%3Aroquetar&pane=issue&itemId=105870953&issue=SaigoNoo%7CGetTheBeer%7C48)

En tant qu'utilisateur, je veux pouvoir avoir un compte avec mes bieres et mes amis.

Cette fonctionnalité permet à un utilisateur de créer un compte
Cette US comprend :

     - Créer son compte sur la page du site

     - Ajout d'un utilisateur dans la base de données (nom, prénom, pseudo, mdp crypter, biographie, amis)


* rester connecté #32

[Voir l’issue sur GitHub](https://github.com/users/SaigoNoo/projects/1/views/1?filterQuery=assignee%3Aroquetar&pane=issue&itemId=99546233&issue=SaigoNoo%7CGetTheBeer%7C32)

En tant qu'utilisateur, je souhaite rester connecté à mon compte même après avoir quitté le site.

Cette fonctionnalité permet à un utilisateur de rester connecté

Cette US comprend:

     - Création d'un cookie lors de la connection

     - Redirection vers la page de connection si un utilisateur non-connecté accède une page nécessitant une connexion

     - Redirection vers la page home si un utilisateur connecté essaye de retourner à la page de connexion

     - Se déconnecté


## Giorgios
## Dorian

* Voir mon profil #14

[Voir l’issue sur GitHub](https://github.com/SaigoNoo/GetTheBeer/issues/14)

En tant qu'utilisateur, je veux pouvoir consulter mon propre profil afin de pouvoir voir mes informations personnelles si nécessaire.

L’utilisateur accède à une page affichant ses informations personnelles (pseudo, email, photo de profil, etc.).

     - Début : L’utilisateur est connecté.
     - Fin : Le profil et les données de l’utilisateur s’affichent.

* Voir ma liste d'amis #20

[Voir l’issue sur GitHub](https://github.com/SaigoNoo/GetTheBeer/issues/20)

En tant qu'utilisateur, je veux pouvoir accéder à la liste de mes amis afin de visualiser facilement les personnes avec lesquelles je peux jouer.

Une liste d'ami affichant toutes les personnes rajouter dans ses amis, avec leur nom et leur photo de profil, est disponible sur la page principal après connexion.

     - Début : L’utilisateur est connecté.
     - Fin : La liste affiche tous les amis actuels.


* Se déconnecter #54

[Voir l’issue sur GitHub](https://github.com/SaigoNoo/GetTheBeer/issues/54)

En tant qu'utilisateur, je veux pouvoir accéder à la liste de mes amis afin de visualiser facilement les personnes avec lesquelles je suis connecté.

L’utilisateur accède à une page listant tous ses amis, avec leur nom, leur photo, et un lien vers leur profil.

     - Début : L’utilisateur est connecté.
     - Fin : L’utilisateur est déconnecté et renvoyer sur la page d'accueil/connexion.











































