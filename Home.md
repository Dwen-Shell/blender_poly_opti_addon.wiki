# Welcome to this short presentation of this WIP addon.

## Installation 

Cet addon est pour l'instant composé de plusieurs addons permettant de choisir quelles options sont voulus : 
* Reduce Polygon : Addon de base embarquant le panel de gestion, embarque les fonctionnalité de base d'optimisation du nombre de polygon
* Nomenclature Order : Permet d'organiser la hiérarchie des objets en fonction d'une nomenclature définis
* Optimize Cylinder : Partie en WIP, permet l'optimisation de polygon sur le cylindre (méthode différente des autres obj), demande encore des réglages
* Change Color By Parent : Addon indépendant avec son propre pannel de gestion, permet d'assigner aléatoirement des couleurs aux différents obj en fonction de leurs tris dans la hiérarchie (une couleur est choisi pour chaque parent et appliqué à ses enfants)

## Reduce Polygon

![reducePoly](https://user-images.githubusercontent.com/130780191/233318924-f9e89165-b013-4baa-ba2e-4e5ee41726b4.png)

La première option permet de choisir entre appliquer l’effet à tous les objets ou se limiter à celui actuellement sélectionné. On peut également ajouter le nom d’un parent dont les enfants seront ignorés par le “Use All Objects”. Les paramètres qui suivent permettent de gérer le Ratio du decimate, le Dissolve distance du Degenerate Dissolve et l’angle du Limited Dissolve. 

## Nomenclature Order

![NomenclatureOrder](https://user-images.githubusercontent.com/130780191/233319047-83687c5f-01d0-46cb-a8a9-010f9f291bdc.png)

Il convient de donner dans l’ordre : La nomenclature (ex : cylinder_ )
Puis de donner un Nom au parent (ex: cylinderParent)
Les objets ayant la nomenclature spécifié dans leurs noms seront alors assignés au parent créée

## Optimize Cylinder 

![OptiCylinder](https://user-images.githubusercontent.com/130780191/233319336-f1b8f595-9ec6-4fe4-b24a-61e4e2c7954e.png)

Ajout de l’option Optimize Cylinder, elle demande de choisir une edge et de fournir le nom du parent. Ensuite, tout les edge ½ sont sélectionné et supprimés. Il faut trouver une solution pour que le choix de la première edge soit contextuel à l’objet → Possible ensuite de l’appliquer à la scène complète d’où la présence du choix de parent
![BeforeCyl](https://user-images.githubusercontent.com/130780191/233319600-30f421ac-7c53-4bd7-8005-08073a6d93e3.png)
![AfterCyl](https://user-images.githubusercontent.com/130780191/233319616-8797b46a-692a-48bd-992c-8d6ef2d9f0ae.png)

Ici, on as réduit par 0.5 le nombre de polygon. Les trois champ disponible dans le menu servent à : 
* Indiquer le parents des cylindres
* Indiquer l’angle à partir duquel il faut exclure les edges (permet de ne pas impacté les Top and Down lors de la suppression)
* Permet de choisir le niveau d’optimisation 1 = Enlève la moitié des faces, 2 = Enlève 1 quart, etc

## Change Color By Parent 

![pannelPoly](https://user-images.githubusercontent.com/130780191/233319920-b68373ff-c413-4734-baa4-925f6b27b505.png)

Nouvel outil : Change color by parent 
En appuyant sur “Assign Color By Parent” l’addon liste dans la console les noms de chaque objet en fonctions de leurs parents
Ensuite, il applique à chacun une couleur aléatoire en fonction du groupe avec son parent
La matérial créer est nommé “parent_name”.material de manière uniforme

Ex : Ici 3 parents et donc 3 materials

![AfterMatApply](https://user-images.githubusercontent.com/130780191/233319991-0051c5c1-ef47-487a-a01c-a622db04238b.png)
