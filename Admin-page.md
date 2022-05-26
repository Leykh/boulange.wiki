# Afficher, mettre à jour et supprimer un ordinateur

Pour plus de facilité d'utilisation, ces trois actions ont été regroupé dans une page d'administration, qui sera accessible en cliquant sur "Administration" dans le menu :

![image](https://user-images.githubusercontent.com/80408227/170582345-21f544ac-54ed-4b27-82b5-5a1ecf45b0d5.png)

# Page administrateur

La page d'administrateur se présente ainsi, avec une liste des ordinateurs, et surtout trois boutons pour effectuer les trois actions sus cité

![image](https://user-images.githubusercontent.com/80408227/170583117-cb09a7e2-e12e-48d7-85db-9915d07d4c3d.png)

## 1 - Afficher / Lire
En cliquant sur le bouton "Lire", on affiche le détail de l'ordinateur sur une page avec : 
1. Sa désignation, en titre
1. L'image de l'ordinateur à gauche
1. "Prix" avec son prix
1. "Processeur" avec son processeur
1. "Ecran" avec la taille de l'écran
1. "Memoire vive" avec sa mémoire vive

![image](https://user-images.githubusercontent.com/80408227/170583975-055f4ba8-7739-41d2-a189-9de0bd856531.png)

## 2 - Mettre à jour / Modifier
En cliquant sur le bouton "Modifier", on affiche un formulaire, contenant les informations de l'ordinateur en question. Une fois les champs modifier, on clique sur le bouton "modifier" pour que les informations soient changés dans la base de donnée.

![image](https://user-images.githubusercontent.com/80408227/170585072-f29f3c16-17fa-4a8b-9d95-d4d9d0718b98.png)


**Contenu du formulaire :**
1. Dénomination
1. Prix
1. Processeur
1. Ecran
1. Memoire vive
1. Bouton "modifier"

![image](https://user-images.githubusercontent.com/80408227/170585288-d956eb0f-d842-4bed-bb79-d021bfa402ac.png)

## 3 - Supprimer un ordinateur

En cliquant sur le bouton "supprimer", on supprime tous simple l'ordinateur de la base de donnée

# Ajout d'un panneau Administrateur

Il est principalement utilisé dans la mise en place et l'[initialisation du projet](https://github.com/Leykh/boulange/wiki/Setup), mais permet de : 

1. Créer la table "ordi" dans la base de donnée boulange
1. Remplir la table "ordi" d'un set d'ordinateur, enregistré dans le fichier "init"
1. Supprimer le contenu de la table ordi
1. Supprimer la table ordi de la base de donnée boulange

![image](https://user-images.githubusercontent.com/80408227/170588920-b090e458-1a5c-45ee-a574-1fabb5563f0b.png)