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

Fonctions créer : 

* Création de la bd boulange dans phpMyAdmin;
* Création d'une fonction sql pour initialiser la base de donnée;
* Création d'une fonction sql lireOrdiBd() pour récupérer tous les ordis de la bd;
* Création de la fonction afficherOrdis() qui appellera la fonction lireOrdiBd(), puis qui affichera la vue afficherOrdis;
* Création d'une fonction sql afficherOrdi() pour récupérer un seul ordinateur à partir de son ID;
* Création de la fonction afficherOrdi(id) dans le controlleur qui appellera la fonction lireOrdiBd(id), puis qui affichera la vue afficherOrdi;