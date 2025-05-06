# UML (Unified Modeling Language)

Le **diagramme de classes** est l'un des diagrammes les plus utilisés dans UML. Il permet de représenter la structure statique d'un système en modélisant les **classes**, leurs **attributs** (propriétés), leurs **méthodes** (ou opérations) et les **relations** entre elles. Ce diagramme est particulièrement utile pour illustrer la conception orientée objet d’un système, en montrant comment les différentes entités du système interagissent. Dans le plan de cours, cette section s'appelle représentation graphique.

### Éléments d'un diagramme de classes

Un diagramme de classes se compose de plusieurs éléments clés :
0. **Visibilité** : 
   - Les éléments d'une classe peuvent être rendus accessibles ou non à d'autres classes grâce aux modificateurs de visibilité :
     - `+` public : Accessible de n'importe où. C'est la visibilité par défaut dans les interfaces.
     - `-` privé : Accessible uniquement au sein de la classe.
     - `#` protégé : Accessible dans le package et les sous-classes.
     - `~` package : Accessible dans le package. C'est la visibilité par défaut dans les classes et les classe abstraite.


1. **Classe** : 
   - Représentée par un rectangle divisé en trois sections :
     - **Nom de la classe** : Le nom de la classe (par exemple, `Personne`).
     - **Attributs** : Les propriétés ou données associées à la classe (par exemple, `nom : String`, `âge : Integer`).
     - **Méthodes** : Les fonctions ou opérations associées à la classe (par exemple, `sePresenter(nom : String) : void`).
   
   Exemple de structure de classe :

   <p align="center">
      <img src="annexe/uml/personneth1.png" alt="Description" width="400" />
   </p>

2. **Attributs** : 
   - Les attributs sont précédés par un modificateur d'accès (`+` pour public, `-` pour privé, `#` pour protégé et `~` pour package). Un attribut a aussi un type qui est spécifié à la fin après les ":".
   
3. **Méthodes** : 
   - Les méthodes ont des modificateurs d'accès pour indiquer leur visibilité : `+` pour public, `-` pour privé,  `#` pour protégé et `~` pour package. On indique les paramètres entre parenthèses et à la fin le type de retour.
   
4. **Relations entre les classes** :
   - Il existe plusieurs types de relations entre les classes dans un diagramme de classes :
     - **Association** : Une association montre une relation entre deux classes.

     Question : Est-ce que l'une des 2 classes à connaissance de l'autre classe?

     Si oui alors je dois aller vérifier si c'est une agrégation, si non, alors il n'y a pas de lien entre les 2 classes.
 
     - **Agrégation** : Une forme spéciale d'association où une classe fait partie d'une autre mais peut exister indépendamment. Elle est représentée par une ligne avec un losange vide à l'extrémité de la classe "conteneur".

     Question : Est-ce que l'une des 2 classes possèdes un attribut qui contient l'autre classe?

     Si oui, alors il faut vérifier si c'est une composition, si non, alors c'est une association.

     - **Composition** : Un type d'agrégation forte, où la classe "partie" ne peut pas exister sans la classe "conteneur". Représentée par une ligne avec un losange plein.

     Question : Est-ce que la classe qui possède l'autre peut exister si je détruis la classe possédée?

     Ou

     Question : Si je les isole l'une de l'autre, est-ce que le tout reste cohérent?

     Si oui, alors c'est une agrégation, si non alors c'est une composition.


     - **Héritage (généralisation)** : Représente la relation "est un" entre une classe parent (super-classe) et une classe enfant (sous-classe). Il est représenté par une ligne avec un triangle à l'extrémité de la classe parent.
     
     Question : Est-ce qu'il y a un extends? Si oui alors c'est une relation d'héritage, sinon ce ne l'est pas.

<p align="center">
   <img src="annexe/uml/venne.png" alt="Description" width="600" />
</p>


### Exemple d'un diagramme de classes

Prenons un exemple simple d'un diagramme de classes pour un système de gestion de bibliothèque :



<p align="center">
   <img src="annexe/uml/livreAuteurth1.png" alt="Description" width="600" />
</p>

- **Livre** a les attributs privés `titre`, `isbn`, et `datePublication`. Il possède également les méthodes publiques `emprunter()` et `retourner()`.
- **Auteur** a les attributs privés `nom` et `nationalité`.
- La relation **<>** entre `Livre` et `Auteur` indique une **agégation** : un livre peut avoir un auteur, mais l'auteur peut exister indépendamment du livre.






----

## Exemple



<p align="center">
   <img src="annexe/uml/projetEmployeth1.png" alt="Description" width="800" />
</p>



Voici le tableau mis à jour avec l'ajout de la **composition** et la comparaison entre **Association**, **Agrégation** et **Composition** :

| **Caractéristique**               | **Association**                                      | **Agrégation**                                       | **Composition**                                      |
|-----------------------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------------|
| **Type de relation**              | Relation générale entre objets                      | Relation **partie-tout**, où la partie peut exister indépendamment du tout | Relation **partie-tout forte**, où la partie **ne peut pas exister sans le tout** |
| **Dépendance de durée de vie**    | Aucun lien de durée de vie entre les objets. Chaque objet est indépendant. | L'objet "partie" peut exister indépendamment de l'objet "tout". | L'objet "partie" existe uniquement tant que l'objet "tout" existe. |
| **Relation de propriété**         | Aucun lien de propriété particulier entre les objets | L'objet "tout" (par exemple, une équipe) contient des objets "partie" (employés), mais les objets "partie" existent indépendamment. | L'objet "tout" possède l'objet "partie". Si l'objet "tout" est supprimé, les objets "partie" le sont aussi. |
| **Exemple**                       | Un **Client** achete des **Bananes**.               | Une **Équipe** contient des **Employés**.            | Une **Maison** contient des **Pièces**. |
| **Suppression de l'objet "tout"** | La suppression de l'objet "tout" n'affecte pas les objets "partie" | La suppression de l'objet "tout" n'affecte pas non plus les objets "partie". | Si l'objet "tout" est supprimé, les objets "partie" sont également supprimés. |
| **Notation UML**                  | Ligne simple entre les classes                       | Ligne avec un losange vide au bout de l'objet "tout" (par exemple, une équipe) | Ligne avec un losange plein au bout de l'objet "tout" (par exemple, une maison) |
