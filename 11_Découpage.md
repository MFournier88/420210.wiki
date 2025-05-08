
# Principes de la Programmation Orientée Objet (POO)

La programmation orientée objet repose sur quatre grands principes fondamentaux : **l’héritage**, **le polymorphisme**, **l’encapsulation** et **l’abstraction**. Ces concepts permettent de structurer le code de manière modulaire, réutilisable et évolutive.

---

## Héritage

L’héritage permet à une classe de **hériter des propriétés et des comportements** d’une autre classe.  
La classe dérivée bénéficie ainsi de tout ce que la classe parente possède, tout en pouvant **ajouter ou modifier** certains éléments.  
Ce mécanisme favorise la **réutilisation du code** et une meilleure organisation hiérarchique des objets.

*Exemple :* Une classe `Voiture` peut hériter d’une classe `Véhicule`.

---

## Polymorphisme

Le polymorphisme permet à plusieurs objets de **réagir différemment à une même action**.  
On peut utiliser une même interface ou méthode avec des comportements qui varient selon l’objet concerné.  
C’est un outil essentiel pour **rendre le code plus flexible et évolutif**.

*Exemple :* Une méthode `afficher()` peut produire une sortie différente selon qu’elle est appelée sur un `Document` ou une `Image`.

---

## Encapsulation

L’encapsulation consiste à **protéger les données** d’un objet en restreignant leur accès direct.  
Les attributs sont généralement rendus **privés** et manipulés uniquement via des **méthodes publiques**.  
Cela permet de garantir **l’intégrité des données** et d’éviter les comportements imprévus.

*Exemple :* On accède à une variable `solde` via `getSolde()` plutôt qu’en y accédant directement.

---

## Abstraction

L’abstraction permet de **cacher les détails d’implémentation** et de ne montrer que les **fonctionnalités essentielles**.  
Elle permet de modéliser des entités complexes par des concepts simples, en mettant l’accent sur **le "quoi" plutôt que le "comment"**.  
On utilise souvent des **interfaces ou des classes abstraites** pour cela.

*Exemple :* Une interface `Paiement` définit une méthode `effectuer()`, sans préciser comment le paiement est traité.

---

# Décomposition d'un problème

La **décomposition d’un problème en classes** est une étape fondamentale quand on conçoit un programme orienté objet. Elle consiste à **analyser un problème**, identifier les **entités principales**, et les **modéliser sous forme de classes**.

---

## 🔍 Qu'est-ce que la décomposition en classes ?

Décomposer un problème en classes, c’est **transformer une description du monde réel (ou d’un besoin logiciel)** en une structure de code composée d’objets.  
Chaque objet représente une **entité ayant un état (attributs)** et des **comportements (méthodes)**.

L’objectif est de **représenter le plus fidèlement possible la réalité** du système à développer.

---

## 🧱 Étapes de la décomposition

### 0. Compréhension du problème
Lire et analyser l'énoncé. Identifier les **acteurs**, les **objets manipulés**, les **règles**, et les **actions**.

> *Exemple : Dans un système de gestion de bibliothèque, on gère des livres, des lecteurs, des emprunts...*

---

### 1. Identification des classes
Repérer les **noms** d'entités importantes → ce sont souvent des **noms communs** ou **concepts métiers**.

> *Classes possibles : Livre, Lecteur, Bibliothèque, Emprunt*

---

### 2. Définir les attributs
Chaque classe doit contenir des **données caractéristiques** de l’entité.

> *Livre → titre, auteur, ISBN*  
> *Lecteur → nom, numéro d’abonné*

---

### 3. Définir les méthodes
Quels sont les **comportements** ou les **actions** que chaque classe peut faire ou subir ?

> *Livre → être emprunté, être retourné*  
> *Lecteur → emprunter un livre, rendre un livre*

---

### 4. Identifier les relations entre classes
- **Association** : une classe "utilise" une autre  
- **Agrégation** : une classe "contient" une autre  
- **Composition** : la "survie" d'une classe dépent d'une autre
- **Héritage** : une classe "est un type de" (relation hiérarchique)

> *Un Lecteur emprunte un Livre → association*  
> *Une Bibliothèque contient des Livres → composition*

---

### 5. Structurer et affiner
Créer un **diagramme de classes** (optionnel mais recommandé) pour visualiser les relations.  
Réfléchir à la **visibilité** des attributs (`private`, `public`), aux **constructeurs**, et à la **cohérence du modèle**.

---

## 🧠 Rappel : Une bonne classe…
✔ A un **nom clair**  
✔ Représente **une seule responsabilité**  
✔ Est **cohérente et autonome**  
✔ Ne dépend pas inutilement d’autres classes

---

## 📌 Exemple simplifié

**Problème :** Gérer les réservations d’une salle de cinéma.

→ Classes identifiées :
- `Film`
- `Salle`
- `Représentation`
- `Client`
- `Réservation`

→ Exemple d’une classe :
```java
class Film {
    private String titre;
    private String genre;
    private int duree;

    public void afficherInfos() { ... }
}
```

---


---

# Autres principes à respecter

## 🔁 DRY – *Don't Repeat Yourself*

Ce principe vise à **éviter la duplication de code**.  
Chaque morceau de logique doit être **écrit une seule fois** dans le programme, puis réutilisé.

✅ Cela rend le code :
- Plus lisible
- Plus facile à maintenir
- Moins sujet aux erreurs
 
Si tu as plusieurs fois le même bloc de code pour calculer une remise, place-le dans une méthode réutilisable.

---

## ✨ KISS – *Keep It Simple, Stupid*


Ce principe encourage à **rester simple dans la conception** du code et à **éviter la complexité inutile**.  
Un code simple est plus facile à :
- Lire
- Comprendre
- Déboguer
- Tester

✅ On privilégie la **clarté** et **l'efficacité** au lieu d'essayer d'être trop "intelligent" ou "créatif".

🛠 Exemple :  
Inutile d’utiliser une structure complexe quand une boucle simple suffit.

---

## 🧪 YAGNI – *You Aren’t Gonna Need It*

Ce principe rappelle qu’il ne faut **pas coder des fonctionnalités "au cas où"**.  
On ne développe que ce qui est **nécessaire maintenant**, pas ce qu’on pense être utile plus tard.

✅ Cela permet de :
- Éviter la surcharge inutile
- Réduire la complexité
- Gagner du temps

🛠 Exemple :  
Ne crée pas de classe "Manager" générique si ton application n’en a pas encore besoin.

# Exemples

## Exemple_1

---

### 🧾 Description du besoin (vue client, formulation claire et accessible)

---

J’ai des billets d’avion pour des vols qui peuvent être nationaux (à l’intérieur du pays) ou internationaux (vers un autre pays).

Chaque billet contient les informations suivantes :

* un **numéro d’identification**,
* le **nom du passager**,
* le **prix du billet**,
* et s’il a été **envoyé électroniquement** ou **imprimé en personne**.

---

### 📌 Ce que je veux :

#### 1. Calculer automatiquement le **prix réel d’un billet** :

* Si le billet est **électronique** et que le vol est **international vers la France**, alors il faut **ajouter la TPS** (taxe fédérale) **et la TVQ** (taxe du Québec).
* Si le billet est **électronique** et que le vol est **international vers un autre pays**, alors il faut **ajouter seulement la TPS**.
* Si le billet est **électronique** et que le vol est **national**, il faut **ajouter seulement la TVA**.

#### 2. Le gestionnaire de la compagnie veut pouvoir :

* **Voir la somme des prix réel de tous les billets**,
* **Filtrer et afficher les billets selon les vols nationaux ou internationaux**,


### 1. Identification des classes
- Billet
- ~~Avion~~
- Vol
- ~~Nationaux~~
- ~~Internationaux~~
- TypeVol
- ~~Taxe~~
- ~~Gestionnaire~~
- OutilsGestion


### 2. Définir les attributs
- Billet
    - idBillet : int
    - nom : String
    - prix : float
    - estElectronique : boolean
- Vol
    - idVol : int
    - estInternational : Boolean
    - billets : ArrayList`<Billet>`

- OutilsGestion
    - TPS : float
    - TVQ : float
    - TVA : float
- TypeVol
    - INTERNATIONAL
    - NATIONAL

### 3. Définir les méthodes

Billet.setter/getter&constructeur

Vol.setter/getter&constructeur

OutilsGestion.calculPrixReelBillet(billet:Billet, vol:Vol)

OutilsGEstion.afficherInfoVolFiltre(vols:Vol[], typeVol:TypeVol)



### 4. Identifier les relations entre classes

Agrégation
- vol -> Typevol

Composition
- Vol -> Billet

Association
- OutilsGestion -> Vol
- OutilsGestion -> Billet

### 5. Structurer et affiner
![alt text](annexe/decoupageEo1.png)

## 🧠 Rappel : Une bonne classe…
✔ A un **nom clair**  
✔ Représente **une seule responsabilité**  
✔ Est **cohérente et autonome**  
✔ Ne dépend pas inutilement d’autres classes

### Exemple de sortie

Donnée :

Billet 101 avec un prix de base de 200$ (Papier)

Billet 102 avec un prix de base de 150$ (électronique)

Billet 201 avec un prix de base de 300$ (électronique)

Billet 301 avec un prix de base de 500$ (électronique)

Vol1 est à destination du Canada

Vol2 est à destination de la France

Vol3 est à destination du Mexique

```
💰 Prix total des billets : 1235.50$

✈️ Billets internationaux :
Vol : 2
                      201         348.00$
Vol : 3
                      301         530.00$

🏠 Billets nationaux :
Vol : 1
                      101         200.00$
                      102         157.50$
```


## Exemple_2

Vous devez développer un système complet permettant de gérer différents types de contacts. 

Un contact, quel qu’il soit, doit au minimum comporter un nom et une adresse électronique. Ces informations doivent être accessibles dès la création et pouvoir être affichées à tout moment.

Les individus possèdent, en plus des données communes, un âge et un numéro de téléphone. De leur côté, les entreprises ont un secteur d’activité ainsi qu’une adresse postale. L’affichage d’un contact doit toujours restituer l’ensemble des informations pertinentes à son type.

Le système doit permettre de centraliser la gestion de tous les contacts via un outil dédié. Cet outil doit :

Démarrer avec aucun contact enregistré.

Permettre l’ajout de nouveaux contacts, qu’ils soient des individus ou des entreprises. Il doit vérifier que le nom du contact est unique avant l'ajout et s'il ne l'est pas, il doit refuser l'ajout.

Afficher, à la demande, tous les contacts enregistrés dans leur intégralité.

Permettre la recherche d’un contact à partir de son nom exact, et en restituer les informations si trouvé.

Offrir la possibilité de retirer un contact en se basant sur son nom, et indiquer clairement si l’opération a abouti.

La structure de votre programme doit être modulaire, claire et cohérente avec une approche orientée objet. Assurez-vous d’exploiter les mécanismes de généralisation, de spécialisation, de redéfinition comportementale, et de polymorphisme lorsqu’ils sont pertinents.

Dans votre code principal, réalisez les opérations suivantes :

Ajoutez plusieurs contacts, représentant différents cas.

Affichez tous les contacts pour vérifier la bonne intégration.

Lancez une recherche ciblée par nom et affichez le résultat.

Supprimez un contact et affichez un message de confirmation ou d’échec.


### Exemple sortie

```
----------------------------------------------------------------------

1. Ajouter un contact
2. Afficher tous les contact
3. Afficher les infos d'un contact
4. Retirer un contact
q. Quitter le programme

Votre choix :2

----------------------------------------------------------------------
1. Ajouter un contact
2. Afficher tous les contact
3. Afficher les infos d'un contact
4. Retirer un contact
q. Quitter le programme

Votre choix :1

Voulez-vous ajouter une entreprise(e) ou un individu(i)?e

Entrez le nom : FrisbeeInc
Entrez le courriel : discgolf@wouhou
Entrez le secteur d'activité : Sport
Entrez l'adressePostale : 213

-----------------------------------------------------------------------

1. Ajouter un contact
2. Afficher tous les contact
3. Afficher les infos d'un contact
4. Retirer un contact
q. Quitter le programme

Votre choix :2

Nom : FrisbeeInc
Secteur d'activié : Sport
Adresse postale : 213
Courriel : discgolf@wouhou

----------------------------------------------------------------------

1. Ajouter un contact
2. Afficher tous les contact
3. Afficher les infos d'un contact
4. Retirer un contact
q. Quitter le programme

Votre choix :q


Fin du programme
```
<!-- 

### 1. Identification des classes
contact

### 2. Définir les attributs
contact : 
- nom
- adresse électronique

Individu : 
- age
- numTelephone

Entreprise : 
- secteurActivite
- adressePostale

GestionContact
- contacts
### 3. Définir les méthodes
abstract Contact.afficheInfo()
Individu.afficheInfo
Entreprise.afficheInfo

GestionContact.afficheContacts()
GestionContact.trouveContactParNom(nom:String) : contact
GestionContact.retirerContactParNom(nom:String) : boolean



### 4. Identifier les relations entre classes
contact -> Individu (heritage)
contact -> Entreprise (heritage)



### 5. Structurer et affiner


### exemple de sortie


## Exemple_3


### 🏥 Extrait du cahier des charges (client non technique – domaine : gestion hospitalière)

---

Je suis le directeur d’un hôpital et j’ai besoin d’un système pour m’aider.

#### Voici les éléments de base :

Pour chaque individu admis ou suivi, nous devons conserver ses informations personnelles comme son nom, sa date de naissance, son groupe sanguin, son numéro d’assurance maladie, ainsi qu’un historique de ses problèmes de santé et suivis précédents.

Chaque professionnel de la santé a des informations associées comme son nom, son domaine d'expertise, le service dans lequel il travaille, et la liste des consultations ou interventions qu’il a effectuées.

Chaque rencontre entre un patient et un professionnel de santé doit être enregistrée avec des détails comme la date, la durée, le lieu, la personne rencontrée, le diagnostic émis, et les traitements ou médicaments prescrits. Ces rendez-vous peuvent avoir lieu en consultation externe ou dans un service d'hospitalisation.

L’hôpital est divisé en différentes unités (comme les urgences, la cardiologie, ou la pédiatrie). Chaque unité a une capacité limitée en termes de places, et l’on doit pouvoir connaître à tout moment quels lits sont disponibles.

Chaque place disponible dans une unité (lit ou chambre) doit être identifiée de manière unique, et on doit connaître son état (occupée ou non), ainsi que la date à laquelle elle a été nettoyée pour la dernière fois. Si un patient y est actuellement installé, ce lien doit aussi être visible.

Pour chaque personne suivie, il est important de pouvoir accéder à l’ensemble de son parcours médical : ses visites passées, ses diagnostics, ses allergies, ses traitements reçus, et les médicaments prescrits. Tout cela doit être regroupé pour offrir une vue complète et centralisée.

---

### 📌 Ce que je veux que le système permette de faire :


* Planifier une consultation avec un médecin à une date donnée pour un patient.
* Vérifier les disponibilités du médecin.
* Enregistrer le diagnostic et les prescriptions après la consultation.
* Assigner un lit à un patient.
* Vérifier si un lit est libre dans un service spécifique.
* Libérer le lit une fois le patient sorti.
* Ajouter automatiquement toute consultation au dossier médical.
* Consulter rapidement les allergies ou antécédents d’un patient.
* Générer un résumé PDF à remettre au patient ou à un autre établissement.
* Nombre de consultations par service et par médecin.
* Taux d’occupation moyen des lits par semaine.
* Temps moyen entre deux consultations pour un patient donné.
* Liste des patients hospitalisés actuellement.
 * Si un patient a été hospitalisé plus de 3 fois dans les 12 derniers mois **dans différents services**, une alerte doit être affichée dans son dossier médical pour suggérer une **évaluation complète**.

--- -->