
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

### 1. Compréhension du problème
Lire et analyser l'énoncé. Identifier les **acteurs**, les **objets manipulés**, les **règles**, et les **actions**.

> *Exemple : Dans un système de gestion de bibliothèque, on gère des livres, des lecteurs, des emprunts...*

---

### 2. Identification des classes
Repérer les **noms** d'entités importantes → ce sont souvent des **noms communs** ou **concepts métiers**.

> *Classes possibles : Livre, Lecteur, Bibliothèque, Emprunt*

---

### 3. Définir les attributs
Chaque classe doit contenir des **données caractéristiques** de l’entité.

> *Livre → titre, auteur, ISBN*  
> *Lecteur → nom, numéro d’abonné*

---

### 4. Définir les méthodes
Quels sont les **comportements** ou les **actions** que chaque classe peut faire ou subir ?

> *Livre → être emprunté, être retourné*  
> *Lecteur → emprunter un livre, rendre un livre*

---

### 5. Identifier les relations entre classes
- **Association** : une classe "utilise" une autre  
- **Agrégation** : une classe "contient" une autre  
- **Composition** : la "survie" d'une classe dépent d'une autre
- **Héritage** : une classe "est un type de" (relation hiérarchique)

> *Un Lecteur emprunte un Livre → association*  
> *Une Bibliothèque contient des Livres → composition*

---

### 6. Structurer et affiner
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
- `Séance`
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

Parfait, tu veux compléter les **principes de bonne pratique** en programmation. Voici une version claire et "cours magistral" pour chacun :

---

# Autres principes à respecter

## 🔁 DRY – *Don't Repeat Yourself*

> « Ne te répète pas »

Ce principe vise à **éviter la duplication de code**.  
Chaque morceau de logique doit être **écrit une seule fois** dans le programme, puis réutilisé.

✅ Cela rend le code :
- Plus lisible
- Plus facile à maintenir
- Moins sujet aux erreurs

🛠 Exemple :  
Si tu as plusieurs fois le même bloc de code pour calculer une remise, place-le dans une méthode réutilisable.

---

## ✨ KISS – *Keep It Simple, Stupid*

> « Garde ça simple, idiot »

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

> « Tu n’en auras pas besoin »

Ce principe rappelle qu’il ne faut **pas coder des fonctionnalités "au cas où"**.  
On ne développe que ce qui est **nécessaire maintenant**, pas ce qu’on pense être utile plus tard.

✅ Cela permet de :
- Éviter la surcharge inutile
- Réduire la complexité
- Gagner du temps

🛠 Exemple :  
Ne crée pas de classe "Manager" générique si ton application n’en a pas encore besoin.

