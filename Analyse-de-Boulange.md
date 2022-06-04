# Déroulement du projet

## Modèle [agile](https://github.com/Leykh/boulange/wiki/Agile-Scrum), sprint et cards

Le projet a été séparer en plusieurs itérations, qui ont été elles mêmes séparé en plusieurs cards, ou fonctionnalités

### Sprint 1

![image](https://user-images.githubusercontent.com/80408227/171998860-1292e8ba-b96a-4f4f-a2bb-46011844f0c2.png)

Initialisation de l'index et de la structure générale du projet, selon le [MVC](https://github.com/Leykh/boulange/wiki/MVC).

Fonctions créer : 
* Contrôleur créer;
* afficherAcceuil() créer dans le controleur;
* Index créer , qui appelle dans la vue la page acceuil;
* Création du fichier acceuil, qui ensuite appelle le template (le menu de boulange)

Ce qui donnera dans le site boulange :

![image](https://user-images.githubusercontent.com/80408227/172001203-76392905-281a-4120-b6da-60f95f9f8c65.png)

### Sprint 2

![image](https://user-images.githubusercontent.com/80408227/172001642-9f387d6f-5cae-41fd-a5b6-49dc876682d4.png)

Ce sprint sera consacré au commencement de la page d'administrateur.

Fonctions créer : 

* Création de la bd boulange dans phpMyAdmin;
* Création de la fonction ajouterOrdiBd($denomination, $prix, $processeur, $ecran, $vive, $image, $lien) qui préparera la requête sql de création d'ordinateurs;
* Création d'une fonction init, qui préparera dans une requête la création des ordinateurs que l'on ajoutera ensuite via ajouterOrdiBd;
* Création d'une fonction qui prépare une requête sql lireOrdiBd() pour récupérer tous les ordis de la bd;
* Création de la fonction afficherOrdis() qui appellera la fonction lireOrdiBd(), puis qui affichera la vue afficherOrdis;
* Création d'une fonction qui prépare une requête sql afficherOrdi() pour récupérer un seul ordinateur à partir de son ID;
* Création de la fonction afficherOrdi(id) dans le controlleur qui appellera la fonction lireOrdiById(id), puis qui affichera la vue afficherOrdi;

### Sprint 3

![image](https://user-images.githubusercontent.com/80408227/172003415-5dc2db35-cc77-4eb0-8567-c822065975f0.png)

Ce sprint est consacré à la finalisation de la page Administrateur.

Fonctions créer : 

* Création de la fonction supprimerOrdiBD($id), fonction qui prépare une requête sql pour supprimer un ordi de la base;
* Création de la fonction modificationOrdiBD($id,$denomination, $prix, $processeur, $ecran, $vive, $image, $lien), fonction qui prépare une requête sql pour modifier les champs d'un ordi de la base;
* Appel des deux fonctions sus cité dans le controleur, modifiervalidationOrdi() et supprimerOrdi($id);
* Appel des fonctions supprimerOrdi($id) et  modifiervalidationOrdi() dans l'index, en utilisant le $_GET pour récupérer les champs qui nous intéressent, puis appelle des pages de la vue;
* Création des pages appellées par l'index dans la vue

### Sprint 4

![image](https://user-images.githubusercontent.com/80408227/172004411-1c618654-1bf4-4c45-bfe6-5d528bb73a0f.png)

Ce sprint sera consacré à la page de création d'ordinateur

Fonctions créer : 

* Création de la fonction creerValidationOrdi() qui appellera ajouterOrdiBd() et qui à l'aide de la méthode $_POST récupérera les différents constructeurs lorsque l'on validera le formulaire;
* Création dans la vue de la page créer ordinateur;
* Création du formulaire;
* Ajout dans l'index des actions et l'appelle des fonctions créer précédement;

### Sprint 5

![image](https://user-images.githubusercontent.com/80408227/172005904-739641d3-ca8f-41d6-b24f-cff3d394ed78.png)

Ce sprint sera consacré à la création de la page Catalogue

Fonctions créer : 

* Ajout de afficherCardOrdi(), qui appellera lireOrdiBd() (requête pour afficher tous les ordis de la bd), et qui appellera la vue cardOrdi;
* Création de la page cardOrdi, qui sera donc notre page de catalogue;
* Ajout dans cardOrdi les boutons pour ajouter au panier et pour avoir le détail;
* Création du panier d'un utilisateur, une liste d'ordi qui lui sera attribué via son ID de session : ajouterOrdiPanier(idOrdi)
* Ajout dans l'index les actions lire (qui appelle la fonction afficherOrdi(id)) et addpanier (qui appelle ajouterOrdiPanier(id);

### Sprint 6

![image](https://user-images.githubusercontent.com/80408227/172006921-142c4b55-81a8-47d1-a8fc-fd34a79a07a3.png)

Ce sprint concernera la page Commande, et finalisera le panier de commande

Fonctions créer : 

* Ajout de la page afficherCommande et afficherCommandeVide dans la vue;
* Ajout de la fonction afficherCommande() qui affichera chaque ordinateur présent dans la liste du panier de l'utilisateur;
* Ajout de la fonction supprimerCommande() qui réinitialisera la liste d'ordinateur du panier de commande à zéro;
* Ajout de l'appel de ces fonctions dans l'index;
