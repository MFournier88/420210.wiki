# Série d'exercice 1
Exercices recommandés au minimum:
1->11
,15
,17
,18
,21
,22
,25
,26
,27
,28
,30
,33
,36
,37
,42
,46
,48
,49
,51
,53
,55->71
# Exo_1

Niveau : 1 ⭐

**Exercice** :

Faites un programme qui prend prénom et nom de famille en argument et affiche bonjour <<Le_nom_complet_de_la_personne>>.

**Exemple de sortie attendue** :

```
java Exo1 Maxime Fournier
bonjour Maxime Fournier
```
# Exo_2

Niveau : 1 ⭐

**Exercice** :

- Déplacer le fichier que vous avez créez à l'Exo_1 dans le dossier Documents/Hiver-2025/420-210

- Fermez tous les terminaux

- Double cliquer sur votre ficher **.bat** et faites rouler votre code de l'Exo_1.



**Exemple de sortie attendue** :

```
java exo1 Maxime Fournier
bonjour Maxime Fournier
```
# Exo_3
Niveau : 1 ⭐

**Exercice** :

```java
//--------------------------------------------------------------------
// Créer et afficher les variables avec le meilleur type possible
//--------------------------------------------------------------------
        
// Variable contenant l'âge d'une personne

// Population du cégep Marie-Victorin

// Variable comptant la population au Qc

// Variable pour calculer le revenu d'un individu

// Nombre de gouttes d'eau dans une piscine.

// Une variable qui se rappelle si le prof était bon ou pas

// Note en lettre qu'un étudiant obtient au cours
    
// Les mois de l'année sous format texte 

```

**Exemple de sortie attendue** :

```
20 ans
4000 personnes
8_000_000 d'habitants au Qc
154_452,43 $/année
960_000_000 gouttes d'eau dans une piscine
true
A
Janvier
```
# Exo_4
Niveau : 1 ⭐

**Exercice** :

```java
//--------------------------------------------------------------------
// Afficher le résulat de ces opérations sans l'écrire explicitement
//--------------------------------------------------------------------

// Additionne 50 et 34

// Soustrait 50 à 34

// Mutiplie 4 par 80

// Divise 80 par 4

// 50 modulo 3


int i = 9;
// Ajoute 1 à la variable i


// Retire 2 à la variable i
   
```

**Exemple de sortie attendue** :

```
84
16
320
20
2
10
8
```
# Exo_5
Niveau : 1 ⭐

**Exercice** :

```java
int demo = 0;
//--------------------------------------------------------------------
// Afficher le résulat de ces opérations sans l'écrire explicitement
//--------------------------------------------------------------------

// Assigne 8 à demo


// Augmente la valeur de  demo de 100


// Reduit la valeur de demo de 46


// Multiplie la valeur actuel de demo par 5


// Divise la valeur actuel de demo par 2


// Assigne à demo le modulo 4 de sa valeur actuelle


```

**Exemple de sortie attendue** :

```
8
108
62
310
155
3
```

# Exo_6

Niveau : 1 ⭐

**Exercice** :

```java
//--------------------------------------------------------------------
// Afficher le résulat de ces comparaisons sans l'écrire explicitement
//--------------------------------------------------------------------

// Enregistre dans une variable si 44 est égal à 66

// Enregistre dans une varible si 44 n'est pas égal a 66

// Enregistre dans une varible si 44 est plus grand que 66

// Enregistre dans une varible si 44 est plus petit ou égal à 66




boolean estSante = true;
boolean estAbordable = false;

// Affiche true si les variable estSante et estAbordable sont toutes les 2 true, false sinon


// Affiche true si estSante est fausse et estAbordable est true, false sinon



// Affiche true si estSante ou estAbordable est true, false sinon

```
**Exemple de sortie attendue** :

```
false
true
false
true

false
false
true
```


# Exo_7

Niveau : 2 ⭐

**Exercice** : 

- Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires entre 0 et 100.  (Voir [Math.random](1_basics/#mathrandom) dans les notes de cours)
- Affichez chaque valeur du tableau.

**Exemple de sortie attendue** :
```
45
30
56
77
34
```

---

# Exo_8

Niveau : 3 ⭐

**Exercice** :  

Afficher le tableau généré à la question précédente sous un format plus esthétique

**Exemple de sortie attendue** :
```
[45,30,56,77,34]
```

---

# Exo_9

Niveau : 2 ⭐

**Exercice** :  

Ajouter la somme des élément du tableau après l'affichage de celui-ci à l'exo 8.

**Exemple de sortie attendue** :
```
[45,30,56,77,34]
La somme des éléments du tableau : 242
```

# Exo_10
Niveau : 3 ⭐

**Exercice** :  

Trouver la valeur maximale et minimale d'un tableau.
 
- Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires entre 0 et 100. 
- Affichez le
- Trouvez le maximum et le minimum du tableau, puis affichez-les.

**Exemple de sortie attendue** :
```
[45,30,56,77,34]
Le maximum est : 77
Le minimum est : 30
```

---

# Exo_11

Niveau : 3 ⭐

**Exercice** :  

- Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires entre 0 et 100. 
- Affichez le
- Inverser l'ordre des éléments du tableau.
- Affichez le

**Exemple de sortie attendue** :
```
[45,30,56,77,34]
[34,77,56,30,45]
```

---

# Exo_12

Niveau : 3 ⭐

**Exercice** :  

- Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires entre 0 et 100. 
- Affichez le
- Calculez la moyenne des éléments du tableau et affichez-la.

**Exemple de sortie attendue** :

```
[45,30,56,77,34]
La moyenne des éléments du tableau est : 48.4
```

---

# Exo_13

Niveau : 6 ⭐

**Exercice** :  

- Supprimer les doublons du tableau suivant en supposant que vous ne savez pas d'avance les valeur dans le tableau: `[5,1,2,2,1,4,5,6,6,7,8]`.
  - Algorithme :
    - Pour chaque élément du tableau vérifier s'il est déjà présent dans les indices précédents
    - S'il n'est pas présent ajouter le dans un nouveau tableau sans doublon
- Affichez le nouveau tableau
**Exemple de sortie attendue** :
```
[5,1,2,4,6,7,8]
```

---

# Exo_14

Niveau : 3 ⭐

**Exercice** :  

Fusionner deux tableaux dans un seul tableau.
 
- Créez deux tableaux : un tableau d'entiers `[1, 2, 3]` et un autre `[4, 5, 6]`.
- Fusionnez ces deux tableaux pour créer un tableau unique et affichez le résultat.

**Exemple de sortie attendue** :
```
Tableau fusionné : [1, 2, 3, 4, 5, 6]
```

---

# Exo_15

Niveau : 3 ⭐

**Exercice** :  

- Créez un tableau d'entiers de taille 10. Remplissez le de 10 nombres aléatoires entre 0 et 100. 
- Affichez le
- Affichez le nombre de nombres pairs dans le
tableau.

**Exemple de sortie attendue** :
```
[5,1,2,2,1,4,5,6,6,7]
Il y a 5 nombres pairs dans ce tableau
```

# Exo_16

Niveau : 3 ⭐

**Exercice** :

Écrivez un programme qui initialise 2 tableaux d’entiers. Il affiche les 2 tableaux. Il affiche ensuite identique si les 2 tableaux ont le même nombre d’éléments et que tous
les éléments au même index sont égaux, sinon il affiche différent.

```
[5,1,2,2,1,4,5,6,6,7]
[5,1,2,2,1,4,5,6,6,7]
Identique
```
```
[5,1,2,2,1,4,5,6,6,7]
[5,1,2,2,0,4,5,6,6,7]
Différent
```

# Exo_17

Niveau : 3 ⭐

**Exercice** :

Compter combien de voyelles (`a, e, i, o, u, y`) il y a dans un tableau de caractères.

- Créez un tableau de caractères : `['a', 'b', 'e', 'f', 'i', 'o', 'u', 'p']`.
- Utilisez une boucle pour compter combien de voyelles il y a dans le tableau et affichez le résultat.

**Exemple de sortie attendue** :
```
Il y a 5 voyelles dans le tableau.
```

# Exo_18

Niveau : 4 ⭐

Compter combien de fois un élément apparaît dans un tableau.

**Exercice** :  
- Créez un tableau de 10000 nombre aléatoire.
- Sachant que les chiffres sont entre 0 et 10 inclusivement, comptez le nombre d'occurence de chaque chiffre.

**Exemple de sortie attendue** :
```
[5,1,2,2,1,4,5,6,6,7,8]
1 : 2
2 : 2
3 : 0
4 : 1
5 : 2
6 : 2
7 : 1
8 : 1
9 : 0
10 : 0
```
---

# Exo_19

Niveau : 7 ⭐

**Exercice** :  

- Créez un tableau d'entiers de taille 10. Remplissez le de nombres aléatoires entre 0 et 100. 

- Affichez le

- Trier le
    - Le principe est de parcourir le tableau et, pour chaque position i, trouver l'élément minimum parmi les éléments restants (à partir de l'indice i jusqu'à la fin du tableau).

    - Pour ce faire, une boucle interne compare les éléments du tableau et conserve l'indice de l'élément minimum trouvé.

    - Ensuite, l'élément minimum est échangé avec l'élément à la position i. Cette opération est répétée pour chaque élément du tableau.
    
- Afficher le tableau trié

**Exemple de sortie attendue** :
```
[54,23,78,4,73,88,43,22,75,77]
[4,22,23,43,54,73,75,77,78,88]

```
---
# Exo_20

Niveau : 10 ⭐

${\textbf{\textsf{\color{red}NIVEAU UNIVERSITAIRE PAS À L'EXAMEN}}}$

Implémenter [Quicksort](https://en.wikipedia.org/wiki/Quicksort)

**Exemple de sortie attendue** :
```
[54,23,78,4,73,88,43,22,75,77]
[4,22,23,43,54,73,75,77,78,88]
```

---

<br>
<br>
<br>

```java
// Déclaration de la classe principale du programme
public class Calculatrice {

    // Déclaration d'une constante pour le taux de taxe
    public static final double TAUX_DE_TAXE = 0.20;

    // Méthode principale qui sera exécutée lors du lancement du programme
    public static void main(String[] args) {
        // Déclaration de variables locales
        double prixInitial = 100.0; // Prix initial d'un produit
        double prixFinal = calculerPrixAvecTaxe(prixInitial); // Calcul du prix après taxe

        // Affichage du résultat
        System.out.println("Prix initial : " + prixInitial + "€");
        System.out.println("Prix final après application de la taxe : " + prixFinal + "€");
    }

    // Méthode pour calculer le prix final avec taxe
    // Cette méthode prend le prix initial comme paramètre et retourne le prix après ajout de la taxe
    public static double calculerPrixAvecTaxe(double prix) {
        // Calcul du prix final en ajoutant la taxe
        double taxe = prix * TAUX_DE_TAXE; // Calcul de la taxe
        double prixAvecTaxe = prix + taxe; // Calcul du prix total avec taxe

        return prixAvecTaxe; // Retourne le prix final
    }
}

```
# Exo_21

Niveau : 1 ⭐

**Exercice** :  

Ajoutez à la classe calculatrice : une méthode pour calculer un rabais sur un prix qui seront tous les 2 donnés en paramètre. 

**Exemple de sortie attendue** :
```
Le rabais de 20% sur 100$ est de 20$
```

---

# Exo_22

Niveau : 5 ⭐ si vous respectez le format de la réponse
Niveau : 3 ⭐ sinon

Ajoutez à la classe calculatrice : Ajouter un méthode pour afficher un reçu en prenant en paramètre le nom de l'item, le prix, le rabais, le taux de taxation.

**Exemple de sortie attendue** :
```
xbox                   500.00$
rabais(20%)           -100.00$
prix avant taxes       400.00$
taxe(16%)               64.00$   
------------------------------
Total                  464.00$
```

---

# Exo_23

Niveau : 3 ⭐ 

 Faites une méthode qui vérifie si un tableau de caractères (par exemple, un mot) est un palindrome (le mot est identique lorsqu'il est lu de gauche à droite ou de droite à gauche).

**Exercice** :
- Créez un tableau de caractères représentant un palindrome : `['L','a','v','a','l']`.
- Créez un autre tableau qui ne représente pas un palindrome.

- Faites une méthode qui prend 1 tableau de caractère en paramètre et qui affiche si ce tableau contient ou non un palindrome. 

- Testez pour vos 2 tableaux.
**Exemple de sortie attendue** :
```
Le mot est un palindrome.
```
---

# Exo_24

Niveau : 2 ⭐ 

**Exercice** :

 - Faites une méthode qui prend en paramètre un tableau de int et un int.
 - Renvoi true si le 2e paramètre est dans le tableau.

**Exemple de sortie attendue** :
```
true
```

# Exo_25

Niveau : 2 ⭐ 

**Exercice** :

```java
// Enregistre l'alphabet en minuscule dans une variable


// Affiche la longeur de la varibale alphabet


// Affiche l'alphabet en majuscule



// Trouve la position du f dans l'alphabet


```

**Exemple de sortie attendue** :

```
L'alphabet a 26 lettres
ABCDEFGHIJKLMNOPQRSTUVWXYZ
Le f est à la 6e position dans l'alphabet
```

# Exo_26

Niveau : 2 ⭐ 

**Exercice** :

```java
// Écrire ceci avec un seul System.out.println:
// L'apostrophe peut briser le code.
// Les guillemets "Sont dangereux".

```

**Exemple de sortie attendue** :
```
L'apostrophe peut briser le code.
Les guillemets "Sont dangereux".
```


# Exo_27

Niveau : 3 ⭐ 

Compter le nombre de voyelles (a, e, i, o, u, y) dans une chaîne de caractères donnée.

**Exercice** :
- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Comptez combien de voyelles elle contient et affichez le résultat.

**Exemple de chaîne** : `"Hello World"`

**Exemple de sortie attendue** :
```
Hello World
Le nombre de voyelles dans la chaîne est : 3
```

---

# Exo_28

Niveau : 3 ⭐ 

**Exercice** :

Inverser une chaîne de caractères.

- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Inversez cette chaîne sans utiliser la méthode `reverse()`.

**Exemple de chaîne** : `"Java"`

**Exemple de sortie attendue** :
```
Java inversée donne : avaJ
```

---

# Exo_29

Niveau : 3 ⭐ 

**Exercice** :

Vérifier si une chaîne est un palindrome (c'est-à-dire que la chaîne est identique lorsqu'on la lit de gauche à droite et de droite à gauche).

- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Vérifiez si elle est un palindrome et affichez un message en conséquence.

**Exemple de chaîne** : `"radar"`

**Exemple de sortie attendue** :
```
La chaîne est un palindrome.
```

---

# Exo_30

Niveau : 2 ⭐ 

**Exercice** :

Supprimer tous les espaces dans une chaîne de caractères.

- Faites une méthode qui prend en paramètre une chaîne de caractères contenant des espaces.
- Supprimez tous les espaces et affichez la chaîne résultante.

**Exemple de chaîne** : `"Hello World"`

**Exemple de sortie attendue** :
```
La chaîne sans espaces est : HelloWorld
```

---
# Exo_31

Niveau : 2 ⭐ 

Trouver le premier et le dernier caractère d'une chaîne de caractères.

**Exercice** :
- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Affichez le premier et le dernier caractère de la chaîne.

**Exemple de chaîne** : `"Java"`

**Exemple de sortie attendue** :
```
Le premier caractère est : J
Le dernier caractère est : a
```

---

# Exo_32

Niveau : 1 ⭐ 

Convertir une chaîne de caractères en majuscules et en minuscules.

**Exercice** :
- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Affichez la version de la chaîne en majuscules et en minuscules.

**Exemple de chaîne** : `"java"`

**Exemple de sortie attendue** :
```
Chaîne en majuscules : JAVA
Chaîne en minuscules : java
```

---

<!-- Semaine 2 -->

# Exo_33

Niveau : 3 ⭐ 

**Exercice** :

Faites un programme qui demande à l'utilisateur d'entrer un mot. 

Ensuite le programme demande à l'utilisateur d'entrer une lettre. 

Le programme indique les positions de la lettre dans le mot.

- Créez une chaîne de caractères.
- Trouvez et affichez la position d'un caractère donné (par exemple, `'a'`).

**Exemple de chaîne** : `"programming"`

**Exemple de sortie attendue** :
```
Le caractère 'a' se trouve à l'indice : 1
```

---

# Exo_34

Niveau : 3 ⭐ 

**Exercice** :

Remplacer un caractère donné dans une chaîne par un autre caractère.

- Créez une chaîne de caractères.
- Remplacez toutes les occurrences d'un caractère spécifique par un autre caractère.

**Exemple de chaîne** : `"banana"`  
**Remplacer `'a'` par `'o'`**

**Exemple de sortie attendue** :
```
La chaîne après remplacement est : bonono
```

---

# Exo_35

Niveau : 3 ⭐ 

Compter combien de fois un caractère apparaît dans une chaîne.

**Exercice** :
- Faites une méthode qui prend en paramètre une chaîne de caractères.
- Comptez et affichez combien de fois un caractère spécifique (par exemple `'o'`) apparaît dans la chaîne.

**Exemple de chaîne** : `"Hello World"`

**Exemple de sortie attendue** :
```
Le caractère 'o' apparaît 2 fois dans la chaîne.
```

---

# Exo_36

Niveau : 2 ⭐ 

Extraire une sous-chaîne d'une chaîne donnée, en spécifiant les indices de début et de fin.

**Exercice** :
- Faites une méthode qui prend en paramètre une chaîne de caractères, l'indice de début et l'indice de fin.
- Utilisez la méthode `substring()` pour extraire une sous-chaîne à partir d'un indice de début et de fin donnés.

**Exemple de chaîne** : `"Hello World"`  
**Extraire la sous-chaîne de l'indice 0 à 4**.

**Exemple de sortie attendue** :
```
La sous-chaîne extraite est : Hello
```

---

# Exo_37

Niveau : 2 ⭐ 

**Exercice** :

Comparer deux chaînes de caractères sans tenir compte de la casse.

- Faites une méthode qui prend en paramètre deux chaînes de caractères.
- Comparez-les en ignorant la casse.

**Exemple de chaînes** : `"Hello"` et `"hello"`

**Exemple de sortie attendue** :
```
Les chaînes sont égales (en ignorant la casse).
```

---

# Exo_38

Niveau : 3 ⭐ 

Supprimer un élément spécifique dans un tableau en créant un nouveau tableau sans cet élément.

**Exercice** :  
- Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires différents entre 0 et 100. 
- Affichez le
- Demandez à l'utilisateur de saisir un élément à supprimer, puis créez un nouveau tableau qui ne contient pas cet élément et affichez-le.

**Exemple de sortie attendue** :
```
[45,30,56,77,34]
Entrez un élément à supprimer : 56
Nouveau tableau après suppression : [45,30,77,34]
```

# Exo_39

Niveau : 3 ⭐ 

**Exercice** :

Créer et manipuler un tableau de chaînes de caractères.

- Faites une méthode qui prend en paramètre un tableau de chaînes de caractères. Exemple : `["Java", "Python", "C++", "JavaScript"]`.
- Affichez toutes les chaînes de caractères du tableau comme dans l'exemple ci-dessous:

**Exemple de sortie attendue** :
```
Java Python C++ JavaScript
```

---


# Exo_40

Niveau : 3 ⭐ 

**Exercice** :
- Faites une méthode qui prend en paramètre un tableau de caractères.Exemple : `['a', 'b', 'c', 'd', 'e']`.
- Utilisez une boucle `for` pour afficher chaque caractère du tableau.

**Exemple de sortie attendue** :
```
[ a, b, c, d, e ]
```


---

# Exo_41

Niveau : 3 ⭐ 

**Exercice** :

Vérifier si un caractère donné existe dans un tableau.

- Créez un tableau de caractères avec les valeurs suivantes : `['a', 'b', 'c', 'd', 'e']`.
- Demandez à l'utilisateur de saisir un caractère et vérifiez s'il existe dans le tableau.

**Exemple de sortie attendue** :
```
Entrez un caractère à rechercher : b
Le caractère 'b' a été trouvé dans le tableau.
```

---

# Exo_42

Niveau : 3 ⭐ 

**Exercice** :

Calculer la somme des valeurs ASCII des caractères dans un tableau.

- Créez un tableau de caractères : `['A', 'B', 'C', 'D']`.
- Utilisez une boucle pour additionner les valeurs ASCII de chaque caractère et afficher le résultat.

**Exemple de sortie attendue** :
```
La somme des valeurs ASCII est : 268
```

---


# Exo_43

Niveau : 2 ⭐ 

**Exercice** :

Remplacer toutes les occurrences d'un caractère dans un tableau par un autre caractère.

- Créez un tableau de caractères : `['a', 'b', 'c', 'a', 'd']`.
- Remplacez toutes les occurrences de `'a'` par `'x'` et affichez le tableau résultant.

**Exemple de sortie attendue** :
```
Tableau après remplacement : ['x', 'b', 'c', 'x', 'd']
```

---

# Exo_44

Niveau : 3 ⭐ 

Créer un tableau avec des caractères successifs, par exemple, de `'a'` à `'z'`.

**Exercice** :
- Créez un tableau de caractères pouvant contenir les lettres de l'alphabet de `'a'` à `'z'` (26 lettres).
- Utilisez une boucle pour remplir ce tableau et afficher son contenu.

**Exemple de sortie attendue** :
```
[a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z]
```

---

# Exo_45

Niveau : 3 ⭐ 

**Exercice** :

Inverser l'ordre des caractères dans un tableau.

- Créez un tableau de caractères : `['a', 'b', 'c', 'd', 'e']`.
- Utilisez une boucle pour inverser l'ordre des caractères du tableau et affichez-le.

**Exemple de sortie attendue** :
```
Tableau inversé : ['e', 'd', 'c', 'b', 'a']
```

Voici quelques exercices supplémentaires sur la **conversion de type** et les **ArrayLists** en Java.

---

### Exo_46

Niveau : 1 ⭐

**Exercice** :

**Conversion de type (cast)**

- Créez une variable de type `double` initialisée avec la valeur `9.78`.
- Convertissez cette valeur en `int` en utilisant un cast explicite.
- Affichez les deux valeurs avant et après la conversion.

**Exemple de sortie attendue** :
```
Valeur initiale (double) : 9.78
Valeur convertie (int) : 9
```

---

### Exo_47

Niveau : 1 ⭐

**Exercice** :

**Addition de différents types avec conversion implicite**

- Créez une variable `int` avec la valeur `7` et une variable `double` avec la valeur `3.5`.
- Effectuez une addition de ces deux variables.
- Affichez le résultat de l'addition.

**Exemple de sortie attendue** :
```
Résultat de l'addition : 10.5
```

---

### Exo_48

Niveau : 2 ⭐

**Exercice** :

**ArrayList de chaînes de caractères**

- Créez un `ArrayList` de type `String` et ajoutez les valeurs suivantes : `"Java"`, `"Python"`, `"C++"`, `"Ruby"`.
- Affichez la taille de l'ArrayList.
- Demandez à l'utilisateur de saisir une nouvelle valeur et ajoutez cette valeur à l'ArrayList.
- Affichez ensuite tous les éléments de l'ArrayList.

**Exemple de sortie attendue** :
```
La taille de l'ArrayList est : 4
Entrez un nouveau langage à ajouter : JavaScript
Les langages de programmation dans l'ArrayList sont :
Java
Python
C++
Ruby
JavaScript
```
---

### Exo_49

Niveau : 3 ⭐

**Exercice** :

**Vérification de la présence d'un élément dans un ArrayList**

- Créez un `ArrayList` de type `String` avec des valeurs comme `["apple", "banana", "cherry", "date"]`.
- Demandez à l'utilisateur de saisir un fruit et vérifiez s'il est présent dans l'ArrayList.
- Affichez si le fruit a été trouvé ou non.

**Exemple de sortie attendue** :
```
Entrez un fruit : banana
Le fruit 'banana' a été trouvé dans l'ArrayList.
```

---

### Exo_50

Niveau : 3 ⭐

**Exercice** :

**Supprimer un élément d'un ArrayList**

- Créez un `ArrayList` d'entiers avec les valeurs suivantes : `[1, 2, 3, 4, 5]`.
- Demandez à l'utilisateur de saisir un nombre à supprimer.
- Supprimez ce nombre de l'ArrayList et affichez l'ArrayList après suppression.

**Exemple de sortie attendue** :
```
Entrez un nombre à supprimer : 3
ArrayList après suppression : [1, 2, 4, 5]
```

---

---

### Exo_51

Niveau : 3 ⭐

**Exercice** :

**Trier un ArrayList**

- Créez un `ArrayList` d'entiers avec des valeurs non triées.
- Triez cet ArrayList dans l'ordre croissant.
- Affichez l'ArrayList avant et après le tri.

**Exemple de sortie attendue** :
```
ArrayList avant le tri : [50, 30, 20, 40, 10]
ArrayList après le tri : [10, 20, 30, 40, 50]
```

---


### Exo_52

Niveau : 2 ⭐

**Exercice** :

**Conversion de type avec des calculs**

- Créez deux variables : une `double` initialisée avec la valeur `10.5` et une `int` initialisée avec la valeur `3`.
- Multipliez la `double` par l'`int` et affichez le résultat.
- Convertissez explicitement le résultat en `int` et affichez-le.

**Exemple de sortie attendue** :
```
Résultat de la multiplication (double) : 31.5
Résultat après conversion en int : 31
```

---

### Exo_53

Niveau : 4 ⭐

**Exercice** :

**Calculer la moyenne d'un ArrayList d'entiers**

- Créez un `ArrayList<Integer>` avec les valeurs suivantes : `[80, 90, 70, 85, 100]`.
- Calculez la moyenne des valeurs dans l'ArrayList et affichez le résultat.
- Assurez-vous d'afficher la moyenne avec deux décimales.

**Exemple de sortie attendue** :
```
La moyenne des notes est : 85.00
```

---

### Exo_54

Niveau : 3 ⭐

**Exercice** :

**Conversion d'un ArrayList de `String` en tableau de `int`**

- Créez un `ArrayList<String>` avec les valeurs suivantes : `["10", "20", "30", "40", "50"]`.
- Convertissez cet `ArrayList` en un tableau d'entiers et affichez les éléments du tableau.

**Exemple de sortie attendue** :
```
Tableau : [10, 20, 30, 40, 50]
```

---


### Exo_55

Niveau : 3 ⭐

**Exercice** :

Vérification de l'année bissextile : Écrivez un programme qui demande à
l'utilisateur de saisir une année, puis affiche "Année bissextile" si l'année est
divisible par 4 et non divisible par 100, ou si elle est divisible par 400. Sinon,
affiche "Année non bissextile".

```
Entrez une année : 2025
Année non bissextile
```

---

### Exo_56

Niveau : 7 ⭐

**Exercice** :

**ArrayList de dates**

- Faites une fonction qui prend 2 dates en paramètres et renvoi le nombre de jour entre ces 2 dates (exclusivement) : `"2022-12-01"`, `"2023-01-15"`.


**Exemples de sortie attendue** :
```
Il y a 1 jour entre le 2024-02-04 et le 2024-02-06 (exclusivement)
```
```
Il y a 28 jour entre le 2024-02-04 et le 2024-03-05 (exclusivement)
```
---

### Exo_57

Niveau :  3⭐

**Exercice** :

**Manipulation avancée d'ArrayList**

- Créez un `ArrayList<Integer>` avec les valeurs suivantes : `[5, 10, 15, 20, 25, 30]`.
- Demandez à l'utilisateur de saisir un nombre et supprimez ce nombre de l'`ArrayList`. 
- Si le nombre est présent dans l'ArrayList, affichez-le et l'`ArrayList` mis à jour. Sinon, affichez un message indiquant qu'il n'est pas trouvé.

**Exemple de sortie attendue** :
```
Entrez un nombre à supprimer : 15
Le nombre 15 a été supprimé.
ArrayList mis à jour : [5, 10, 20, 25, 30]
```

---

### Exo_58

Niveau : 3 ⭐

**Exercice** :

**Échange de deux éléments dans un ArrayList**

- Créez un `ArrayList<String>` avec les valeurs suivantes : `["Alice", "Bob", "Charlie", "David"]`.
- Demandez à l'utilisateur de saisir deux indices, puis échangez les éléments aux indices donnés dans l'ArrayList.
- Affichez l'ArrayList avant et après l'échange.

**Exemple de sortie attendue** :
```
ArrayList avant l'échange : [Alice, Bob, Charlie, David]
Entrez l'indice du premier élément à échanger : 1
Entrez l'indice du second élément à échanger : 3
ArrayList après l'échange : [Alice, David, Charlie, Bob]
```

---



### Exo_59

Niveau : 5 ⭐

**Exercice** :

**Simulation de gestion de stocks d'un magasin**

- Créez un tableau ou un `ArrayList` de `String` représentant une liste d'articles en stock dans un magasin, avec des noms comme `"Laptop"`, `"Smartphone"`, `"Casque"`, `"Tablette"`, etc.
- Créez un tableau ou une `ArrayList` de `int` correspondant aux quantités de chaque article.
- Demandez à l'utilisateur de saisir le nom d'un article qu'il souhaite acheter.
- Vérifiez si l'article existe dans le stock et si la quantité est suffisante pour l'achat. Si l'achat est possible, réduisez la quantité de l'article acheté et affichez un message confirmant l'achat.
- Si l'article n'existe pas ou s'il n'y en a plus en stock, affichez un message d'erreur.
- Affichez ensuite l'état des stocks après l'achat (noms des articles avec leurs quantités).

**Exemple de sortie attendue** :
```
Stock actuel :
- Laptop: 5
- Smartphone: 10
- Casque: 7
- Tablette: 3

Entrez le nom de l'article à acheter : Smartphone
L'article 'Smartphone' a été acheté. Quantité restante : 9

Stock après achat :
- Laptop: 5
- Smartphone: 9
- Casque: 7
- Tablette: 3
```


---

### Exo_60

Niveau : 4 ⭐

**Exercice** :

**Gestion d'une liste de prix et calcul du total avec remises**

- Créez un tableau ou un `ArrayList` de `double` représentant les prix de différents articles dans un magasin.
- Créez un tableau ou une `ArrayList` de `int` représentant les quantités de chaque article.
- Demandez à l'utilisateur de saisir le nombre d'articles qu'il souhaite acheter ainsi que leurs indices dans le tableau (index de l'article et la quantité désirée pour cet article).
- Pour chaque article sélectionné, calculez le total en prenant en compte la quantité.
- Si l'utilisateur achète plus de 5 articles du même type, appliquez une remise de 10% sur le prix de l'article.
- Affichez le prix total avant et après remise (si applicable).

**Exemple de sortie attendue** :
```
Prix des articles :
- Laptop: 799.99
- Smartphone: 499.99
- Casque: 79.99
- Tablette: 199.99

Entrez le nombre d'articles que vous souhaitez acheter : 2
Entrez l'indice de l'article (0 - Laptop, 1 - Smartphone, etc.) : 0
Entrez la quantité de Laptop à acheter : 6
Entrez l'indice de l'article (0 - Laptop, 1 - Smartphone, etc.) : 1
Entrez la quantité de Smartphone à acheter : 3

Total avant remise : 4899.93
Remise appliquée sur le Laptop : 10%
Total après remise : 4599.94
```

---

### Exo_61

Niveau : 5 ⭐

**Exercice** :

**Calcul de la médiane et de la moyenne dans une liste de nombres**

- Créez un `ArrayList<Integer>` contenant un grand nombre de nombres aléatoires (par exemple, entre 1 et 100).
- Implémentez une méthode pour calculer la **moyenne** des nombres dans l'ArrayList.
- Implémentez une méthode pour calculer la **médiane** des nombres dans l'ArrayList. (Si le nombre d'éléments est impair, la médiane est le nombre du milieu. Si le nombre est pair, la médiane est la moyenne des deux nombres du milieu).
- Affichez les résultats de la moyenne et de la médiane.
- Ajoutez une fonctionnalité pour trier l'ArrayList avant de calculer la médiane.

**Exemple de sortie attendue** :
```
Liste des nombres : [22, 56, 33, 44, 12, 77, 11, 50]

Moyenne des nombres : 41.14
Médiane des nombres : 39.0
```

---

### Exo_62

Niveau : 4 ⭐

**Exercice** :

**Gestion de température sur plusieurs jours**

- Créez un tableau `double[]` représentant les températures relevées sur 7 jours. Les valeurs des températures peuvent être données sous forme de nombres décimaux (par exemple : `21.5, 19.0, 23.4, 18.7, 25.0, 20.1, 22.8`).
- Demandez à l'utilisateur de saisir une température minimale et maximale.
- Affichez les jours où la température était dans l'intervalle donné (inclusif), c'est-à-dire entre la température minimale et maximale.
- Affichez également la température moyenne pendant ces jours-là.

**Exemple de sortie attendue** :
```
Températures sur 7 jours : [21.5, 19.0, 23.4, 18.7, 25.0, 20.1, 22.8]

Entrez une température minimale : 20.0
Entrez une température maximale : 23.0

Jours où la température est entre 20.0 et 23.0 :
Jour 1 : 21.5
Jour 3 : 23.4
Jour 6 : 20.1

Température moyenne pendant ces jours-là : 21.7
```

---

### Exo_63

Niveau : 4 ⭐

**Exercice** :

**Gestion d'un inventaire de livres avec disponibilité**

- Créez un `ArrayList<String>` représentant les titres des livres en stock dans une bibliothèque.
- Créez un `ArrayList<Boolean>` représentant la disponibilité des livres (true si disponible, false si non disponible).
- Demandez à l'utilisateur de saisir un titre de livre qu'il cherche à emprunter.
- Si le livre est disponible, affichez un message de confirmation et indiquez qu'il a été emprunté (réduisez la disponibilité à `false`).
- Si le livre n'est pas disponible, affichez un message d'erreur.
- Affichez l'état de l'inventaire après la tentative d'emprunt (titres avec disponibilité).

**Exemple de sortie attendue** :
```
Livres disponibles :
- "Le Seigneur des Anneaux" : Disponible
- "Harry Potter" : Non disponible
- "1984" : Disponible

Entrez le titre du livre à emprunter : "Harry Potter"
Le livre "Harry Potter" est actuellement non disponible.

Livres après tentative d'emprunt :
- "Le Seigneur des Anneaux" : Disponible
- "Harry Potter" : Non disponible
- "1984" : Disponible
```

---

### Exo_64

Niveau : 6 ⭐

**Exercice** :

**Calcul de l'écart-type et de la variance d'un tableau de valeurs**

- Créez un tableau `double[]` contenant des valeurs numériques. Par exemple : `[12.5, 15.2, 19.0, 14.3, 10.7]`.
- Implémentez une méthode qui calcule l'**écart-type** et la **variance** des valeurs dans le tableau. 
  - La variance se calcule par la moyenne des carrés des différences entre chaque valeur et la moyenne.
  - L'écart-type est simplement la racine carrée de la variance.
- Affichez la variance et l'écart-type des valeurs du tableau.

**Exemple de sortie attendue** :
```
Valeurs : [12.5, 15.2, 19.0, 14.3, 10.7]

Variance : 6.197999999999999
Écart-type : 2.487
```

---

### Exo_65

Niveau : 4 ⭐

**Exercice** :

**Analyse d'un tableau d'ages et catégorisation par groupes d'âge**

- Créez un tableau `int[]` représentant des âges d'une population. Par exemple : `[12, 45, 32, 19, 58, 60, 28, 16]`.
- Divisez cette population en trois groupes d'âge :
  - Moins de 18 ans (mineurs)
  - Entre 18 et 50 ans (adultes)
  - Plus de 50 ans (seniors)
- Affichez la distribution des âges par groupe.
- Affichez également le nombre d'individus dans chaque groupe.

**Exemple de sortie attendue** :
```
Ages : [12, 45, 32, 19, 58, 60, 28, 16]

Mineurs (moins de 18 ans) :
- 12
- 16

Adultes (18 - 50 ans) :
- 45
- 32
- 19
- 28

Seniors (plus de 50 ans) :
- 58
- 60

Distribution par groupe :
Mineurs : 2
Adultes : 4
Seniors : 2
```

---


### Exo_66

Niveau : 3 ⭐

**Exercice** :

**Filtrer les éléments d'un tableau en fonction d'une condition**

- Créez un tableau `int[]` contenant des nombres aléatoires (par exemple, `[8, 12, 15, 24, 7, 19, 10]`).
- Demandez à l'utilisateur de saisir un nombre, puis filtrez tous les éléments du tableau qui sont supérieurs à ce nombre.
- Affichez les éléments qui satisfont la condition, ainsi que le nombre d'éléments trouvés.

**Exemple de sortie attendue** :
```
Tableau : [8, 12, 15, 24, 7, 19, 10]

Entrez un nombre : 10

Éléments supérieurs à 10 :
- 12
- 15
- 24
- 19
```

---

### Exo_67

Niveau : 6 ⭐

**Exercice** :

**Calcul du produit scalaire de deux tableaux**

- Créez deux tableaux `int[]` de la même taille, contenant des nombres. Par exemple : `[1, 2, 3]` et `[4, 5, 6]`.
- Implémentez une méthode qui calcule le **produit scalaire** des deux tableaux, c'est-à-dire la somme des produits des éléments correspondants.
- Affichez le résultat du produit scalaire.

**Exemple de sortie attendue** :
```
Tableau 1 : [1, 2, 3]
Tableau 2 : [4, 5, 6]

Produit scalaire : 32
```

---

Ces exercices utilisent des concepts avancés de manipulation des tableaux et des ArrayLists, tout en évitant l'utilisation de classes. Ils combinent des algorithmes classiques (comme le tri par insertion et le produit scalaire), des calculs complexes (comme l'écart-type et la variance), et des tâches logiques de filtrage et de comptage.

N'hésitez pas à me demander si vous avez besoin de plus d'exemples ou d'explications sur la mise en œuvre de certains exercices !

### Exo_68

Niveau : 5 ⭐

**Exercice** :

**Décalage de 3 dans l'alphabet avec tableau de caractères**

- Implémentez une méthode qui effectue un décalage de 3 lettres dans l'alphabet pour chaque caractère d'une chaîne donnée, en utilisant un tableau de caractères (`char[]`).
- Si la lettre est un caractère minuscule ou majuscule, elle doit être décalée de 3 lettres vers la droite (par exemple, 'a' devient 'd', 'z' devient 'c').
- Si le caractère n'est pas une lettre (par exemple, un chiffre ou un symbole), il doit rester inchangé.

**Étapes** :
1. Transformez la chaîne de caractères en un tableau de caractères (`char[]`).
2. Pour chaque caractère, appliquez un décalage de 3 positions dans l'alphabet.
3. Recomposez la chaîne à partir du tableau modifié.

**Exemple de sortie attendue** :
```
Entrée : "abc xyz !"
Sortie : "def abc !"
```

**Conseils** :
- Utilisez la fonction `char[]` pour transformer la chaîne de caractères.
- Pour les lettres majuscules, faites attention à ne pas sortir de l'intervalle 'A' à 'Z' et pour les minuscules de 'a' à 'z'.
- Pour les caractères non alphabétiques, ne les modifiez pas.

---

### Exo_69

niveau 5 ⭐

**Exercice** :

Faites l'inverse de la méthode de l'Exo précédent et vérifier que votre système de chiffrement de césar est fonctionnel, soit que 
```
Entrée 1: "abc xyz !"
Sortie 1: "def abc !"

Entrée 2: "def abc !"
Sortie 2: "abc xyz !"

```

# Exo_70

Niveau : 4 ⭐

Convertir tous les caractères d'un tableau en majuscules.

**Exercice** :
- Créez un tableau de caractères avec les valeurs : `['a', 'b', 'c', 'd']`.
- Utilisez une boucle pour convertir chaque caractère en majuscule et afficher le tableau résultant.

**Exemple de sortie attendue** :
```
Tableau après conversion en majuscules : ['A', 'B', 'C', 'D']
```
Voici un exercice de niveau 4 ⭐ avec les options que vous souhaitez pour créer un menu interactif en Java, en utilisant des tableaux pour stocker les items et leurs prix, et permettant à l'utilisateur de gérer un reçu :

---

# Exo_71

Niveau : 4 ⭐

Créer un menu pour gérer un reçu avec des options pour ajouter ou retirer des items.

**Exercice** :
- Créez un tableau de `String` pour les noms des plats : `["Crevette", "Salade", "Frite", "Hamburger", "Gâteau"]`.
- Créez un tableau de `float` pour les prix des plats correspondants : `[8.99, 5.60, 6.40, 10.99, 7.99]`.
- Implémentez un menu interactif avec les options suivantes :
  1. Ajouter un item.
  2. Retirer un item.
  3. Afficher le reçu (afficher les plats ajoutés et le total).
  4. Terminer la transaction (Afficher le reçu, écrire un message d'adieu et arrête le programme).
- À chaque ajout d'item, le prix du plat sera ajouté au total de la facture.
- À chaque retrait d'item, le prix du plat sera soustrait du total de la facture.

**Exemple de sortie attendue** :

```
Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 0.00$

Entrez votre choix : 1
Choisissez un item à ajouter :
1. Crevette           8.99$
2. Salade             5.60$
3. Frite              6.40$
4. Hamburger         10.99$
5. Gâteau             7.99$


Entrez le numéro de l'item : 1
Plat ajouté : Crevette
Total de la facture actuelle : 8.99$

Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 8.99$

Entrez votre choix : 3
Reçu :

Crevette              8.99$
---------------------------
Total                 8.99$


Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 8.99$

Entrez votre choix : 4

Crevette              8.99$
---------------------------
Total                 8.99$

Merci pour votre visite!

```

---


