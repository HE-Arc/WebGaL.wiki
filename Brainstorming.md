23-Feb-2017

répartition de taches:
* tutoriel: avancer / finir
* conception:
1. design BDD
2. workflow
 1. navigation
 2. functionalities
3. mockup
4. development:
 1. login
 2. logless (guest)
 3. gestion upload projets
 4. affichage des projets
 5. NtH: affichage au sein du site (IFrame)
   1. Commentaires / chat - BDD commentaires
    2. arborescence projets
					 

> Django étant compartimenté en applications, vous pouvez vous répartir le boulot en fonction. E.g. gestion utilisateurs, gestion projets, gestion import/export.
>
> Le design de la BDD, au delà d'un schéma entités-associations est trop car c'est un élément qui peut grandir organiquement via les modèles.
>
> Il y a des liens sur des bouquins dans le wiki, si vous ne les trouvez pas, demandez.
>
> Faites deux/trois mockups, découpez ça en "applications" et allez-y. Tout en gardant un œil sur un bouquin pour vous aider.
> Gardez du temps pour l'habillage en fin.
>
> _Yoan_