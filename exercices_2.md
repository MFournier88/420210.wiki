### Exo_1

Niveau : Facile

**Exercice** :

**Manipuler un ArrayList d'objets**

- Créez une classe `Personne` avec les attributs `nom` (String) et `âge` (int), ainsi qu'un constructeur pour initialiser ces valeurs.
- Créez un `ArrayList` de type `Personne` et ajoutez plusieurs objets `Personne`.
- Parcourez l'ArrayList et affichez le nom et l'âge de chaque personne.

### Exemple d'utilisation
```java
public static void main(String[] args) {
    // Création d'un ArrayList de Personne
    ArrayList<Personne> personnes = new ArrayList<>();

    // Ajout de plusieurs objets Personne
    personnes.add(new Personne("John", 30));
    personnes.add(new Personne("Sarah", 25));
    personnes.add(new Personne("Marc", 35));

    // Parcours de l'ArrayList et affichage des informations
    for (int i = 0 ; i < personnes.size() ; i++) {
        System.out.println(personnes.get(i));
    }
}
```
**Exemple de sortie attendue** :
```
Nom : John, Âge : 30
Nom : Sarah, Âge : 25
Nom : Marc, Âge : 35
```



---

# Exo_2

Niveau : Facile

## Classe `Examen`
La classe `Examen` doit posséder les éléments suivants :
- Deux attributs :
  - `nomEtudiant` de type `String` qui contient le nom de l'étudiant.
  - `note` de type `byte` qui représente la note de l'étudiant (valeur entre 0 et 100).
  
- Un constructeur public qui prend en paramètres `nomEtudiant` et `note` et initialise les attributs correspondants.

- La méthode `afficheResultat()`, qui affiche le résultat sous la forme suivante :  
  `Nom de l'étudiant : Note en lettre`
  Exemple : `"Jean Dupont : A"`

- La méthode `convertNote()`, qui renvoie la lettre correspondante à la note de l'étudiant selon les règles suivantes :
  - Si la note est supérieure à 90, la lettre doit être 'A'.
  - Si la note est supérieure à 80, la lettre doit être 'B'.
  - Si la note est supérieure à 70, la lettre doit être 'C'.
  - Si la note est supérieure à 60, la lettre doit être 'D'.
  - Sinon, la lettre doit être 'E'.

## Test de la classe
Écrivez un programme dans la méthode `main` qui crée plusieurs instances de la classe `Examen` pour différents étudiants, puis affiche les résultats à l’aide de la méthode `afficheResultat()`.


#### Exemple d'utilisation
```java
public static void main(String[] args) {
    // Création de plusieurs instances de la classe Examen
    Examen etudiant1 = new Examen("Jean Dupont", (byte) 95);
    Examen etudiant2 = new Examen("Marie Curie", (byte) 85);
    Examen etudiant3 = new Examen("Paul Martin", (byte) 72);
    Examen etudiant4 = new Examen("Sophie Lefevre", (byte) 65);
    Examen etudiant5 = new Examen("Lucie Durand", (byte) 55);

    // Affichage des résultats
    etudiant1.afficheResultat();
    etudiant2.afficheResultat();
    etudiant3.afficheResultat();
    etudiant4.afficheResultat();
    etudiant5.afficheResultat();
}
```

**Exemple de sortie attendue** :


```
Marie Curie : B
Paul Martin : C
Jean Dupont : A
Lucie Durand : E
Sophie Lefevre : D
```

---

### Exo_3  

Niveau : Facile 

### Classe **CompteBancaire**
La classe **CompteBancaire** doit posséder les éléments suivants :

#### Attributs :
- **titulaire** : représente le titulaire du compte bancaire.
- **solde**  : représente le solde actuel du compte.
  
#### Constructeur :
- Un constructeur public qui prend en paramètres `titulaire` et `solde`, et initialise les attributs correspondants.

#### Méthodes :
1. **deposer** : Cette méthode ajoute un montant au solde du compte.
2. **retirer** : Cette méthode retire un montant du solde du compte, si le solde est suffisant. Si le solde est insuffisant, affiche un message d'erreur.
3. **afficherSolde()** : Cette méthode affiche le solde actuel du compte.
4. **afficherInfo()** : Cette méthode affiche les informations du titulaire du compte (Nom) ainsi que son solde.

#### Test de la classe :
Écrivez un programme dans la méthode `main` qui crée plusieurs instances de la classe **CompteBancaire**, effectue des dépôts et retraits, puis affiche les résultats à l’aide de la méthode `afficherInfo()`.

---

### Exo_4

Niveau : Facile 

### Classe **Livre**
La classe **Livre** doit posséder les éléments suivants :

#### Attributs :
- **titre** (de type `String`) : représente le titre du livre.
- **auteur** (de type `String`) : représente l'auteur du livre.
- **prix** (de type `double`) : représente le prix du livre.
- **disponible** (de type `boolean`) : indique si le livre est disponible dans la bibliothèque.

#### Constructeur :
- Un constructeur public qui prend en paramètres `titre`, `auteur`, `prix` et `disponible`, et initialise les attributs correspondants.

#### Méthodes :
1. **afficherDetails()** : Cette méthode affiche les détails du livre (titre, auteur, prix, disponibilité).
2. **emprunter()** : Cette méthode modifie l'attribut `disponible` à `false` si le livre est disponible. Sinon, elle affiche un message "Le livre n'est pas disponible."
3. **retourner()** : Cette méthode modifie l'attribut `disponible` à `true`, indiquant que le livre a été retourné.

### Exemple d'utilisation
```java
public static void main(String[] args) {
    Livre livre = new Livre("Eragon","Christopher Paolini", 20.99, true);
    livre.afficherDetails();
    livre.setDisponible(false);
    livre.afficherDetails();
}
```
### Sortie attendue
```
Eragon                                  Christopher Paolini           20.99$            Disponible
Eragon                                  Christopher Paolini           20.99$            Déjà loué
```

---

### Exo_5

Niveau : Facile

### Classe **Etudiant**
La classe **Etudiant** doit posséder les éléments suivants :

#### Attributs :
- **nom** (de type `String`) : représente le nom de l'étudiant.
- **age** (de type `int`) : représente l'âge de l'étudiant.
- **moyenne** (de type `double`) : représente la moyenne des notes de l'étudiant.

#### Constructeur :
- Un constructeur public qui prend en paramètres `nom`, `age`, et `moyenne`, et initialise les attributs correspondants.

#### Méthodes :
1. **estAdmis()** : Cette méthode retourne `true` si la moyenne de l’étudiant est supérieure ou égale à 10, sinon elle retourne `false`.
2. **afficherResultat()** : Cette méthode affiche un message indiquant si l’étudiant est admis ou non. Exemple : "Jean Dupont est admis" ou "Jean Dupont n'est pas admis".

#### Exemple d'utilisation
```java
public static void main(String[] args) {

    Etudiant etudiant1 = new Etudiant("Jean Dupont", 10, 10);
    Etudiant etudiant2 = new Etudiant("Jean Gauthier", 30, 0);

    etudiant1.afficherResultat();
    etudiant2.afficherResultat();
}
```

#### Sortie attendue
```
Jean Dupont est admis
Jean Gauthier n'est pas admis
```
---

### Exo_6  

Niveau : Facile 

### Classe **Cercle**
La classe **Cercle** doit posséder les éléments suivants :

#### Attributs :
- **rayon** (de type `double`) : représente le rayon du cercle.
  
#### Constructeur :
- Un constructeur public qui prend en paramètre `rayon` et initialise l'attribut correspondant.

#### Méthodes :
1. **calculerAire()** : Cette méthode calcule et renvoie l'aire du cercle en utilisant la formule `Aire = π * rayon^2`.
2. **calculerPerimetre()** : Cette méthode calcule et renvoie le périmètre du cercle en utilisant la formule `Périmètre = 2 * π * rayon`.
3. **afficherInfos()** : Cette méthode affiche le rayon, l'aire et le périmètre du cercle.

#### Exemple d'utilisation
```java
public static void main(String[] args) {   
    Cercle cercle = new Cercle(10);
    cercle.afficherInfos();
}
```
#### Sortie attendue
```
Je suis un cercle avec les caractéristiques suivantes :
Rayon     :     10.00
Périmètre :     62.83
Aire      :    314.16
```

---

### Exo_8

Niveau : Facile

### Classe **Evaluation**

La classe **Evaluation** doit posséder les éléments suivants :

#### Attributs :
- **nom** (de type `String`) : représente le nom de l'évaluation.
- **ponderation** (de type `float`) : représente la pondération de l'évaluation.
- **noteSur100** (de type `byte`) : représente la note obtenue sur 100 (initialisée à 0 par défaut).

#### Constructeur :
- Un constructeur public qui prend en paramètres `nom` et `ponderation`, et initialise les attributs correspondants. Le paramètre `noteSur100` doit être laissé à sa valeur par défaut (0).

#### Méthodes :
1. **notePonderee()** : Cette méthode calcule et renvoie la note pondérée de l'évaluation. La note pondérée se calcule en multipliant la **noteSur100** par la **pondération** et en renvoyant le résultat sous forme d'un `byte` (arrondi au besoin).
2. **afficherEvaluation()** : Cette méthode affiche les informations de l'évaluation, c'est-à-dire son nom, sa pondération et la note pondérée (en utilisant la méthode `notePonderee()`).

#### Instructions :
1. Créez une instance de la classe **Evaluation** avec un nom, une pondération et une note sur 100.
2. Utilisez la méthode **afficherEvaluation()** pour afficher les informations.
3. Changez la note sur 100 et recalculer la note pondérée.

#### Exemple d'utilisation :

```java
public class Main {
    public static void main(String[] args) {
        // Créer une évaluation
        Evaluation eval1 = new Evaluation("Mathématiques", 0.4f);
        
        // Définir une note sur 100
        eval1.noteSur100 = 85;
        
        // Afficher les informations de l'évaluation
        eval1.afficherEvaluation();
    }
}
```

### Sortie attendue :
```
Evaluation: Mathématiques
Pondération: 0.4
Note pondérée: 34
``` 

L'exercice consiste à compléter et tester la classe **Evaluation** en suivant les instructions et en utilisant les méthodes proposées.

### Exo_9

Niveau : Facile

### Classe **Etudiant**

La classe **Etudiant** doit posséder les éléments suivants :

#### Attributs :
- **da** (de type `int`) : représente le numéro de dossier de l'étudiant.
- **nomComplet** (de type `String`) : représente le nom complet de l'étudiant.
- **evaluations** (de type `Evaluation[]`) : un tableau d'objets **Evaluation**, contenant trois évaluations (deux examens et un examen final) avec leurs pondérations respectives (Examen 1 : 0.2, Examen 2 : 0.3, Examen Final : 0.5).

#### Constructeur :
- Un constructeur public qui prend en paramètres `da` et `nomComplet`, et initialise les attributs correspondants. Le tableau **evaluations** est déjà initialisé avec trois évaluations prédéfinies.

#### Méthodes :
1. **noteFinale()** : Cette méthode calcule la **note finale** de l'étudiant en additionnant les notes pondérées de toutes les évaluations. Elle renvoie la somme totale sous forme de `byte`.
2. **afficheResultat()** : Cette méthode affiche le résultat de l'étudiant, en affichant son numéro de dossier, son nom complet, ainsi que les résultats des évaluations (notes pondérées), suivi de la note finale de l'étudiant.

#### Instructions :
1. Créez une instance de la classe **Etudiant** avec un numéro de dossier et un nom complet.
2. Définissez les notes obtenues sur 100 pour chaque évaluation (par exemple, 80 pour Examen 1, 90 pour Examen 2, et 75 pour Examen Final).
3. Utilisez la méthode **afficheResultat()** pour afficher les informations complètes (note de chaque évaluation et note finale).
4. Vous pouvez également tester la méthode **noteFinale()** séparément pour obtenir uniquement la note finale de l'étudiant.

#### Exemple d'utilisation :

```java
public class Main {
    public static void main(String[] args) {
        // Créer un étudiant
        Etudiant etudiant = new Etudiant(1234567, "Jean Dupont");

        // Définir les notes obtenues pour chaque examen
        etudiant.evaluations[0].noteSur100 = 80;  // Examen 1
        etudiant.evaluations[1].noteSur100 = 90;  // Examen 2
        etudiant.evaluations[2].noteSur100 = 75;  // Examen Final

        // Afficher les résultats
        etudiant.afficheResultat();
    }
}
```

### Sortie attendue :

```
1234567 Jean Dupont  16 27 37 | 80
```

### Explication :
- **`noteFinale()`** additionne les notes pondérées de chaque évaluation, donnant une note finale.
- **`afficheResultat()`** affiche les résultats sous forme lisible, en respectant un format aligné pour les notes de chaque évaluation.

L'exercice consiste à compléter et tester la classe **Etudiant**, en vous assurant que le calcul des notes pondérées et de la note finale fonctionne correctement.


### Exo_10

Niveau : Moyen

### Classe **Groupe**

La classe **Groupe** doit posséder les éléments suivants :

#### Attributs :
- **nomCours** (de type `String`) : représente le nom du cours pour ce groupe.
- **etudiants** (de type `ArrayList<Etudiant>`) : une liste d'étudiants inscrits dans le groupe.

#### Constructeur :
- Un constructeur public qui prend en paramètre une liste d'objets **Etudiant** et initialise l'attribut **etudiants**.

#### Méthodes :
1. **moyenneGenerale()** : Cette méthode calcule la moyenne générale du groupe en additionnant les notes finales de chaque étudiant et en divisant par le nombre d'étudiants. Elle retourne la moyenne sous forme de `byte`.
2. **afficheResultats()** : Cette méthode affiche les résultats de tous les étudiants du groupe en appelant la méthode `afficheResultat()` de chaque objet **Etudiant**.
3. **trierParNote()** : Cette méthode trie les étudiants dans l'ordre décroissant de leur note finale en utilisant **Collections.sort()** avec un `Comparator`.

#### Instructions :
1. Créez une instance de la classe **Groupe** contenant une liste d'étudiants.
2. Attribuez des notes aléatoires (entre 30 et 100) à chaque évaluation des étudiants.
3. Affichez les résultats des étudiants avant et après le tri des étudiants par note finale.
4. La méthode **moyenneGenerale()** calcule la moyenne des notes finales de tous les étudiants du groupe. Vous pouvez tester cette méthode.

#### Exemple d'utilisation :

```java
public class Main {
    public static void main(String[] args) {
        Random random = new Random(1);

        Groupe groupe4 = new Groupe(
            "420-210",
            new ArrayList<>(
                Arrays.asList(
                    new Etudiant(1832491, "Alice"),
                    new Etudiant(2468103, "Bob"),
                    new Etudiant(3726145, "Charlie"),
                    new Etudiant(4859021, "David"),
                    new Etudiant(5983472, "Eve"),
                    new Etudiant(6129048, "Frank"),
                    new Etudiant(7235146, "Grace"),
                    new Etudiant(8376012, "Hannah"),
                    new Etudiant(9453023, "Isaac"),
                    new Etudiant(1023485, "Jack"),
                    new Etudiant(2135749, "Karen"),
                    new Etudiant(3201854, "Louis"),
                    new Etudiant(4337602, "Mona"),
                    new Etudiant(5498321, "Nathan"),
                    new Etudiant(6571984, "Olivia"),
                    new Etudiant(7612493, "Paul"),
                    new Etudiant(8793461, "Quincy"),
                    new Etudiant(9834527, "Rachel"),
                    new Etudiant(1056743, "Sam"),
                    new Etudiant(2187630, "Tina"),
                    new Etudiant(3265984, "Ursula"),
                    new Etudiant(4306715, "Victor"),
                    new Etudiant(5394120, "Wendy"),
                    new Etudiant(6412309, "Xander"),
                    new Etudiant(7523018, "Yara"),
                    new Etudiant(8654092, "Zane"),
                    new Etudiant(9735084, "Amy"),
                    new Etudiant(1087416, "Ben"),
                    new Etudiant(2158367, "Clara"),
                    new Etudiant(3267419, "Daniel")
                )
            )
        );
        for(int i = 0; i < groupe4.etudiants.size() ; i++){
            for(int j = 0 ; j < groupe4.etudiants.get(i).evaluations.length ; j++){
                groupe4.etudiants.get(i).evaluations[j].noteSur100 = (byte) (random.nextInt(71) + 30);
            }
        }
        groupe4.afficheResultats();
        System.out.println();
        groupe4.trierParNote();
        groupe4.afficheResultats();
        
    }   
}
```

### Sortie attendue :

#### Avant le tri :
```
1832491 Alice     16 27 25 | 68
2468103 Bob       13 11 35 | 59
3726145 Charlie   16 10 36 | 62
4859021 David     16 11 43 | 70
5983472 Eve       8  19 25 | 52
6129048 Frank     19 27 39 | 85
7235146 Grace     15 9  31 | 55
8376012 Hannah    10 9  48 | 67
9453023 Isaac     8  10 34 | 52
1023485 Jack      16 20 40 | 76
2135749 Karen     17 20 46 | 83
3201854 Louis     10 11 21 | 42
4337602 Mona      17 18 44 | 79
5498321 Nathan    7  13 41 | 61
6571984 Olivia    11 29 37 | 77
7612493 Paul      7  16 25 | 48
8793461 Quincy    12 18 24 | 54
9834527 Rachel    11 15 49 | 75
1056743 Sam       19 18 40 | 77
2187630 Tina      15 14 41 | 70
3265984 Ursula    18 20 50 | 88
4306715 Victor    9  16 37 | 62
5394120 Wendy     12 16 17 | 45
6412309 Xander    11 28 34 | 73
7523018 Yara      14 25 40 | 79
8654092 Zane      15 16 40 | 71
9735084 Amy       18 12 20 | 50
1087416 Ben       12 28 36 | 76
2158367 Clara     8  13 42 | 63
3267419 Daniel    14 11 42 | 67
```

#### Après le tri par note finale :
```
--- Après tri par note finale ---
3265984 Ursula    18 20 50 | 88
6129048 Frank     19 27 39 | 85
2135749 Karen     17 20 46 | 83
4337602 Mona      17 18 44 | 79
7523018 Yara      14 25 40 | 79
6571984 Olivia    11 29 37 | 77
1056743 Sam       19 18 40 | 77
1023485 Jack      16 20 40 | 76
1087416 Ben       12 28 36 | 76
9834527 Rachel    11 15 49 | 75
6412309 Xander    11 28 34 | 73
8654092 Zane      15 16 40 | 71
4859021 David     16 11 43 | 70
2187630 Tina      15 14 41 | 70
1832491 Alice     16 27 25 | 68
8376012 Hannah    10 9  48 | 67
3267419 Daniel    14 11 42 | 67
2158367 Clara     8  13 42 | 63
3726145 Charlie   16 10 36 | 62
4306715 Victor    9  16 37 | 62
5498321 Nathan    7  13 41 | 61
2468103 Bob       13 11 35 | 59
7235146 Grace     15 9  31 | 55
8793461 Quincy    12 18 24 | 54
5983472 Eve       8  19 25 | 52
9453023 Isaac     8  10 34 | 52
9735084 Amy       18 12 20 | 50
7612493 Paul      7  16 25 | 48
5394120 Wendy     12 16 17 | 45
3201854 Louis     10 11 21 | 42
```

<details>
    <summary>Sudoku</summary>

${\textbf{\textsf{\color{red}PAS À L'EXAMEN}}}$

### Exo_11

Niveau : Facile

### Classe **Coordonne**

La classe **Coordonne** doit posséder les éléments suivants :

#### Attributs :
- **x** (de type `int`) : représente la position sur l'axe horizontal.
- **y** (de type `int`) : représente la position sur l'axe vertical. 
#### Constructeur :
- Un constructeur public qui prend en paramètres `x` et `y`, et initialise les attributs correspondants. 


#### Exemple d'utilisation :

```java
public class Main {
    public static void main(String[] args) {
        // Créer une évaluation
        Coordonne test = new Coordonne(3,7);
        
        if(test.y == 7 && test.x == 3){
            System.out.println("Réussi passe à l'exo suivant");
        }
        else{
            System.out.println("Meilleure chance la prochaine fois");
        }
    }
}
```


---

### Exo_12

**Niveau : Moyen**

### Classe **Case**

La classe **Case** représente une case d'un sudoku, avec des informations sur sa position, sa valeur et les valeurs possibles qui peuvent y être attribuées. Elle possède les éléments suivants :

#### Attributs :
- **coord** (de type `Coordonne`) : représente les coordonnées de la case dans le sudoku. Ces coordonnées sont sous la forme (x, y), où (0,0) est le coin supérieur gauche et (8,8) est le coin inférieur droit.
- **value** (de type `int`) : représente la valeur actuelle de la case. Elle sera 0 si la case n'a pas encore de valeur assignée, et un nombre entre 1 et 9 si la case est remplie.
- **valeurPossibles** (tableau de type `Boolean[]`) : un tableau de 9 éléments représentant les valeurs possibles pour cette case. Si, par exemple, la valeur 5 ne peut pas être assignée à la case, `valeurPossibles[4]` sera `false`. Lorsqu'une valeur est assignée à la case, toutes les valeurs possibles deviennent `false`.

La valeur de la case est initialisée à 0, et toutes les valeurs possibles sont initialisées à `true`.

#### Constructeur :
- Le constructeur prend en paramètres un objet **Coordonne**. 

#### Méthodes :
1. **setValue(int val)** : Cette méthode permet d'assigner une valeur à la case. Si la valeur est différente de 0, toutes les valeurs possibles sont mises à `false`, et la méthode retourne `true`. Si la valeur est égale à 0, elle retourne `false`.
2. **isLastPossible(int val)** : Cette méthode vérifie si la valeur donnée est la dernière possibilité restante pour la case. Si c'est le cas, elle retourne `true`, sinon elle retourne `false`. Elle analyse les éléments du tableau **valeurPossibles** pour déterminer si une seule valeur est encore possible.
3. **toString()** : Cette méthode retourne une représentation sous forme de chaîne de caractères de la case, incluant ses coordonnées `(x, y)`, sa valeur et l'état de chaque valeur possible.


#### Exemple d'utilisation :

```java
public static void main(String[] args) {
    // Créer une case à la position (2,3)
    Case case1 = new Case(new Coordonne(2, 3));
    
    // Afficher les informations de la case
    System.out.println(case1);

    // Retirer une valeur possible
    case1.valeurPossibles[3] = false;

    // Afficher les informations de la case
    System.out.println(case1);

    // Affecter une valeur à la case
    case1.setValue(5);

    // Afficher les informations de la case
    System.out.println(case1);

    // Vérifier si une valeur est la dernière possibilité
    if(case1.isLastPossible(7)){
        System.out.println("Erreur isLastPossible-1");
    }
    case1.valeurPossibles = new Boolean[]{false,false,true,false,false,false,false,false,false};
    if(!case1.isLastPossible(3) || case1.isLastPossible(1)){
        System.out.println("Erreur isLastPossible-2");

    }
}
```

### Sortie attendue :

```
(2,3) : 0 1:true 2:true 3:true 4:true 5:true 6:true 7:true 8:true 9:true
(2,3) : 0 1:true 2:true 3:true 4:false 5:true 6:true 7:true 8:true 9:true
(2,3) : 5 1:false 2:false 3:false 4:false 5:false 6:false 7:false 8:false 9:false
```


---

### Exo_13

**Niveau : Difficile**

### Classe **Groupes**

La classe **Groupes** représente un groupe de cases dans un sudoku. Un groupe peut être une ligne, une colonne, ou une sous-grille 3x3. Cette classe est responsable de gérer les valeurs possibles dans ce groupe et d'aider à la résolution du sudoku en éliminant les possibilités pour les cases et en affectant les valeurs correctes aux cases lorsque nécessaire.

#### Attributs :
- **cases** (tableau de type `Case[]`) : Un tableau qui contient 9 objets **Case**, représentant les cases du groupe (par exemple, une ligne, une colonne, ou une sous-grille 3x3).
- **nbLeft** (de type `int`) : Un entier qui indique le nombre de cases non assignées dans ce groupe. Il commence à 9 et diminue à chaque fois qu'une valeur est affectée à une case.
- **valeurPossibles** (tableau de type `Boolean[]`) : Un tableau de 9 éléments représentant les valeurs possibles (1 à 9) pour ce groupe. Si une valeur ne peut pas être présente dans ce groupe, l'élément correspondant dans ce tableau sera mis à `false`.

#### Constructeur :
- Le constructeur prend en paramètres un tableau de **Case[][]** représentant le sudoku complet, et un tableau **Coordonne[]** représentant les coordonnées des cases du groupe. Le constructeur initialise le tableau **cases** en récupérant les cases à partir du sudoku et en utilisant les coordonnées fournies.

#### Méthodes :
1. **retirerValeurPossible(int val)** : Cette méthode permet de retirer une valeur possible pour le groupe. Lorsqu'une valeur est retirée, elle est marquée comme non possible pour toutes les cases du groupe et pour le groupe lui-même (en modifiant **valeurPossibles**). De plus, le nombre de cases non assignées (**nbLeft**) est décrémenté.

2. **findAndSetPlaceableCase()** : Cette méthode tente de trouver une case dans le groupe qui peut être remplie avec une valeur. Elle parcourt toutes les valeurs possibles (1 à 9). 

Cas 1 : Pour chaque valeur, elle cherche la case pour qui cette valeur est la seule encore possible pour cette case. Si une telle case est trouvée, la méthode affecte cette valeur à la case et retourne l'index de la case. 

Cas 2 : Si cette valeur est possible pour 1 seule case, affecte cette valeur à cette case et retourne l'index de la case.

Cas 3 : Si cette valeur est possible pour aucune case affiche une erreur et arrête le code.

Finalement si aucun des 3 cas n'est rencontré, retourne -1.



#### Exemple d'utilisation :

```java

public static void main(String[] args) {
        // Création d'un sudoku (exemple simplifié, avec quelques cases déjà remplies)
        Case[][] sudoku = new Case[9][9];
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                sudoku[i][j] = new Case(i, j);  // Crée un sudoku avec des cases vides
            }
        }
    
        // Définir des coordonnées pour un groupe (par exemple, une ligne, une colonne ou une sous-grille)
        Coordonne[] coords = new Coordonne[9];

        // Remplir coords avec les coordonnées des cases dans le groupe (par exemple, une ligne)
        for(int j = 0 ; j < 9 ; j++){
            coords[j] = new Coordonne(0, j);
        }
        // Créer un groupe
        Groupes groupe = new Groupes(sudoku, coords);
    
        //Afficher les valeurs possibles
        groupe.afficheValeurPossible();

        // Retirer une valeur possible (par exemple, la valeur 5) du groupe
        groupe.retirerValeurPossible(5);

        //5 devrait être retiré
        groupe.afficheValeurPossible();
    
        testFindPlaceable(groupe, "Ne devrait pas placer : ");


        groupe.retirerValeurPossible(1);
        groupe.retirerValeurPossible(2);
        groupe.retirerValeurPossible(3);
        groupe.retirerValeurPossible(4);
        groupe.retirerValeurPossible(6);
        groupe.retirerValeurPossible(8);


        testFindPlaceable(groupe, "Ne devrait pas placer : ");

    
        groupe.retirerValeurPossible(9);
        testFindPlaceable(groupe, "Devrait placer à l'index 0 : ");
        groupe.afficheValeurPossible();

    
        groupe.retirerValeurPossible(7);
        groupe.afficheValeurPossible();
        testFindPlaceable(groupe, "Ne devrait pas placer : ");


        //Cas 2
        groupe = new Groupes(sudoku, coords);


        testFindPlaceable(groupe, "Ne devrait pas placer : ");



        //Mettre une case mûre
        groupe.cases[3].valeurPossibles = new Boolean[]{false,true,false,false,false,false,false,false,false};
        
        //Should place at index 3
        testFindPlaceable(groupe,"Devrait placer à l'index 3 : ");
        
    }
    public static void testFindPlaceable(Groupes groupe, String should){
        int index = groupe.findAndSetPlaceableCase();
        System.out.print(should);
        if(index == -1){
            System.out.println("Aucune case à remplir");
        }
        else{
            System.out.println("Case remplie à l'index : " + index);
        }
    }
    

```

### Sortie attendue :

```
1:true 2:true 3:true 4:true 5:true 6:true 7:true 8:true 9:true 
1:true 2:true 3:true 4:true 5:false 6:true 7:true 8:true 9:true 
Ne devrait pas placer : Aucune case à remplir
Ne devrait pas placer : Aucune case à remplir
Devrait placer à l'index 0 : Case remplie à l'index : 0
1:false 2:false 3:false 4:false 5:false 6:false 7:true 8:false 9:false 
1:false 2:false 3:false 4:false 5:false 6:false 7:false 8:false 9:false 
Ne devrait pas placer : Aucune case à remplir
Sudoku impossible ou erreur dans le code : findAndPlaceValues
```

### Exo_14

**Niveau : Difficile**

### Classe **Main**


#### Exemple d'utilisation :

```java
import java.util.Arrays;
public class Main {
    public static void main(String[] args) {
        /* 
        * 
        *                       ÉTAPE 1 : DÉCLARATION DES VARIABLES
        * 
        */
        //1.1 J'importe le Sudoku à résoudre sous forme de tableau 2 dimensions d'entiers nommé problème
        //CodeHere

        //1.2 J'instancie un tableau de Case 9x9 qui va traduire mon probleme en un objet plus utile nommé sudoku
        //CodeHere

        //1.3 J'instancie un tableau de 27 groupes, il me servira à différencier les 27 groupes avec
        //   des règles dans un Sudoku : 9 lignes, 9 colonnes, 9 boites (3 x 3)
        //CodeHere

        //1.4 J'instancie un tableau de 9 Coordonne, il me servira pour mettre les coordonnées respectives de chaque groupe, je le nomme coords
        //CodeHere


        // test1(probleme, sudoku, groupes, coords);
    
    
    
        

        /*
        * 
        *                        ÉTAPE 2 : ASSIGNATION DES VARIABLES
        * 
        */
        //2.1 J'assigne à toutes les Cases de sudoku l'objet Case avec les bons paramètres initials
        //CodeHere        
        



        /*                      Coordonnées
        * (0,0) (0,1) (0,2)  (0,3) (0,4) (0,5)  (0,6) (0,7) (0,8)
        * (1,0) (1,1) (1,2)  (1,3) (1,4) (1,5)  (1,6) (1,7) (1,8)
        * (2,0) (2,1) (2,2)  (2,3) (2,4) (2,5)  (2,6) (2,7) (2,8)
        *
        * (3,0) (3,1) (3,2)  (3,3) (3,4) (3,5)  (3,6) (3,7) (3,8)
        * (4,0) (4,1) (4,2)  (4,3) (4,4) (4,5)  (4,6) (4,7) (4,8)
        * (5,0) (5,1) (5,2)  (5,3) (5,4) (5,5)  (5,6) (5,7) (5,8)
        *
        * (6,0) (6,1) (6,2)  (6,3) (6,4) (6,5)  (6,6) (6,7) (6,8)
        * (7,0) (7,1) (7,2)  (7,3) (7,4) (7,5)  (7,6) (7,7) (7,8)
        * (8,0) (8,1) (8,2)  (8,3) (8,4) (8,5)  (8,6) (8,7) (8,8)
        *
        * 
        * 
        */
        // 2.2 Les indices [0,8] correspondent aux lignes du sudoku. Pour chaque ligne, je crée d'abord un tableau de 9 objets Coordonne,
        // puis je les initialises avec les coordonnées correspondantes à chaque colonne de la ligne. Ensuite, je crée un objet Groupes
        // en utilisant le tableau de Coordonne, et je l'assigne à la ligne correspondante du tableau 'groupes'.
        // Ce processus est répété pour chaque ligne.
        //CodeHere       


        // Les indices [9, 17] correspondent aux colonnes du sudoku. Pour chaque colonne, je crée d'abord un tableau de 9 objets Coordonne,
        // puis je les initialises avec les coordonnées correspondantes à chaque ligne de la colonne. Ensuite, je crée un objet Groupes
        // en utilisant ce tableau de Coordonne et je l'assigne à la position correspondante du tableau 'groupes' (indices [9, 17]).
        // Ce processus est répété pour chaque colonne.
        //CodeHere        

            
        // Les indices [18, 26] correspondent aux boites du sudoku. Pour chaque boite, je crée d'abord un tableau de 9 objets Coordonne,
        // puis je les initialises avec les coordonnées correspondantes à chaqu'une des neuf cases correspondante. Ensuite, je crée un objet Groupes
        // en utilisant ce tableau de Coordonne et je l'assigne à la position correspondante du tableau 'groupes' (indices [18, 26]).
        // Ce processus est répété pour chaque boite.
        /*
        * 0 0 0  1 1 1  2 2 2
        * 0 0 0  1 1 1  2 2 2
        * 0 0 0  1 1 1  2 2 2
        * 
        * 3 3 3  4 4 4  5 5 5
        * 3 3 3  4 4 4  5 5 5
        * 3 3 3  4 4 4  5 5 5
        * 
        * 6 6 6  7 7 7  8 8 8
        * 6 6 6  7 7 7  8 8 8
        * 6 6 6  7 7 7  8 8 8
        */
        //CodeHere

    //J'assigne à toutes les cases du Sudoku leur valeur provenant du problème, puis si cette valeur est > 0, je retire cette valeur des valeurPossibles de la ligne, colonne et boite correspondantes.
        //CodeHere



        // test2_1(sudoku);
        // test2_2(groupes);
        // test2_3(groupes);
        // test2_4(groupes);
        // test2_5(groupes);


        
        /*
        * 
        *                        ÉTAPE 3 : Afficher le sudoku
        * 
        */
        // afficheSudoku(sudoku);

        //Le test ici est visuel XD


        /*
        * 
        *                        ÉTAPE 4 : Résoudre le sudoku
        * 
        * 
        */
        /*
        * Cette boucle est infinie et s'arrête lorsque tous les groupes sont complétés.
        * À chaque itération, elle affiche "Loop #", suivi du numéro de la boucle.
        * Ensuite, elle parcourt chaque groupe pour vérifier s'il est terminé.
        * Si un groupe n'est pas terminé, la méthode `findAndSetPlaceableCase()` tente de lui assigner une valeur.
        * Si une valeur est assignée, les lignes, colonnes et boîtes correspondantes sont mises à jour.
        * Après chaque itération, le code vérifie de nouveau si le groupe est terminé.
        * 
        * À chaque itération de la boucle, l'état actuel du Sudoku est affiché.
        */

        //CodeHere Bonne chance ;)


        /*
            8     |   1   |      
            4     | 7   2 | 9    
            9 2 | 3     |      
            ---------------------
                |   4   | 8    
            4 1 | 8     | 7 9  
                8 |       |   6 3
            ---------------------
            2 3   |   7   |      
                |       |   7 5
                | 1 9   |   4  

            Loop #0


            8   3 |   1   |   2  
            4     | 7   2 | 9 3  
            9 2 | 3     |      
            ---------------------
            3     |   4   | 8   1
            4 1 | 8 3   | 7 9 2
                8 |       | 4 6 3
            ---------------------
            2 3   |   7   |     9
                |       |   7 5
                | 1 9 3 | 2 4  

            Loop #1


            8   3 |   1 9 |   2  
            4 1   | 7   2 | 9 3  
            9 2 | 3     |      
            ---------------------
            3 2 6 |   4 7 | 8 5 1
            5 4 1 | 8 3   | 7 9 2
            9 7 8 |     1 | 4 6 3
            ---------------------
            2 3 4 |   7   |     9
            1   9 |       | 3 7 5
                | 1 9 3 | 2 4  

            Loop #2


            8 6 3 |   1 9 | 5 2 7
            4 1 5 | 7   2 | 9 3 6
            7 9 2 | 3     |   8 4
            ---------------------
            3 2 6 | 9 4 7 | 8 5 1
            5 4 1 | 8 3 6 | 7 9 2
            9 7 8 |     1 | 4 6 3
            ---------------------
            2 3 4 |   7   |   1 9
            1 8 9 |     4 | 3 7 5
            6 5 7 | 1 9 3 | 2 4 8

            Loop #3


            8 6 3 | 4 1 9 | 5 2 7
            4 1 5 | 7 8 2 | 9 3 6
            7 9 2 | 3 6 5 | 1 8 4
            ---------------------
            3 2 6 | 9 4 7 | 8 5 1
            5 4 1 | 8 3 6 | 7 9 2
            9 7 8 | 2 5 1 | 4 6 3
            ---------------------
            2 3 4 | 5 7 8 | 6 1 9
            1 8 9 | 6 2 4 | 3 7 5
            6 5 7 | 1 9 3 | 2 4 8

            Loop #4


            8 6 3 | 4 1 9 | 5 2 7
            4 1 5 | 7 8 2 | 9 3 6
            7 9 2 | 3 6 5 | 1 8 4
            ---------------------
            3 2 6 | 9 4 7 | 8 5 1
            5 4 1 | 8 3 6 | 7 9 2
            9 7 8 | 2 5 1 | 4 6 3
            ---------------------
            2 3 4 | 5 7 8 | 6 1 9
            1 8 9 | 6 2 4 | 3 7 5
            6 5 7 | 1 9 3 | 2 4 8
        */
    
    }
    
    public static void afficheSudoku(Case[][] sudoku){
        /* Résultat attendu :
            8     |   1   |      
            4     | 7   2 | 9    
            9 2 | 3     |      
            ---------------------
                |   4   | 8    
            4 1 | 8     | 7 9  
                8 |       |   6 3
            ---------------------
            2 3   |   7   |      
                |       |   7 5
                | 1 9   |   4  
        */
        

    }
    public static char cvrtChiffre(int x){
        //Si x est 0, alors renvoie un espace, sinon renvoie le charactère correspondant.

    }

    /*
    *              TESTS
    */
    public static void test1(int[][] probleme, Case[][] sudoku, Groupes[] groupes, Coordonne[] coords){
        
        String msg = "La suite de test 1 est réussie";
        String mem = msg;
        try {
            if(!Arrays.deepEquals(probleme, Problemes.probleme1())){
                msg = "Test 1.1 : Échoué";
            }
            else if(!(sudoku[8][8] == null) || sudoku[0].length != 9){
                msg = "Test 1.2 : Échoué";
            }
            else if(!(groupes[6] == null) || groupes.length != 27){
                msg = "Test 1.3 : Échoué";
            }
            else if(!(coords[5] == null) || coords.length != 9){
                msg = "Test 1.3 : Échoué";
            }
        
        } catch (Exception e) {
            
            msg = "Test 1 : Échec";
        }
        
        System.out.println(msg);
        if(!msg.equals(mem)){
            System.exit(0);
        }
    }
    public static void test2_1(Case[][] sudoku){
        if(sudoku[4][6].value == 7 && sudoku[4][6].coord.x == 4 && sudoku[4][6].coord.y == 6){
            System.out.println("Le test 2.1 est réussi");
            return;
        }
        System.out.println("Test 2.1 : Échec");

    }
    public static void test2_2(Groupes[] groupes){
        if(groupes[2].cases[2].value != 2){
            System.out.println("Test 2.2 Failed");
            System.exit(0);
        }
        System.out.println("Le test 2.2 est réussi");

    }
    public static void test2_3(Groupes[] groupes){
        if(groupes[12].cases[1].value != 7){
            System.out.println("Test 2.3 Failed");
            System.exit(0);
        }
        System.out.println("Le test 2.3 est réussi");

    }
    public static void test2_4(Groupes[] groupes){
        if(groupes[21].cases[4].value != 4){
            System.out.println("Test 2.4 Failed");
            System.exit(0);
        }
        System.out.println("Le test 2.4 est réussi");

    }
    public static void test2_5(Groupes[] groupes){
        if(!Arrays.deepEquals(groupes[8].cases[6].valeurPossibles,new Boolean[]{false,true,true,false,false,true,false,false,false})){
            System.out.println("Test 2.5 Failed");
            System.exit(0);
        }
        System.out.println("Le test 2.5 est réussi");

    }

}
class Problemes {
    public static int[][] probleme1(){
        int[][] sudoku = {
            {8,0,0, 0,1,0, 0,0,0},
            {4,0,0, 7,0,2, 9,0,0},
            {0,9,2, 3,0,0, 0,0,0},

            {0,0,0, 0,4,0, 8,0,0},
            {0,4,1, 8,0,0, 7,9,0},
            {0,0,8, 0,0,0, 0,6,3},

            {2,3,0, 0,7,0, 0,0,0},
            {0,0,0, 0,0,0, 0,7,5},
            {0,0,0, 1,9,0, 0,4,0},
        };
        return sudoku;
    }
    public static int[][] probleme2(){
        int[][] sudoku = {
            {0,6,0, 7,0,0, 0,0,0},
            {0,0,0, 4,9,0, 0,0,0},
            {9,0,3, 0,1,0, 0,0,6},

            {0,0,8, 0,5,7, 4,0,1},
            {3,0,0, 8,0,1, 7,6,0},
            {0,0,0, 0,3,0, 0,0,0},

            {0,0,0, 0,0,0, 0,4,0},
            {0,0,0, 0,0,0, 5,0,0},
            {0,0,0, 0,7,2, 1,8,0},
        };
        return sudoku;
    }
    
}


```

### Sortie attendue :

```
La suite de test 1 est réussie
Le test 2.1 est réussi
Le test 2.2 est réussi
Le test 2.3 est réussi
Le test 2.4 est réussi
Le test 2.5 est réussi

8     |   1   |      
4     | 7   2 | 9    
9 2 | 3     |      
---------------------
    |   4   | 8    
4 1 | 8     | 7 9  
    8 |       |   6 3
---------------------
2 3   |   7   |      
    |       |   7 5
    | 1 9   |   4  

Loop #1


8     |   1 9 |   2  
4     | 7   2 | 9 3  
9 2 | 3     |      
---------------------
    |   4 7 | 8   1
4 1 | 8 3   | 7 9 2
    8 |     1 | 4 6 3
---------------------
2 3   |   7   |     9
    |       |   7 5
    | 1 9 3 | 2 4  

Loop #2


8   3 |   1 9 |   2  
4 1 5 | 7   2 | 9 3  
9 2 | 3     |      
---------------------
3   6 | 9 4 7 | 8 5 1
4 1 | 8 3   | 7 9 2
9   8 |     1 | 4 6 3
---------------------
2 3 4 |   7   |     9
1   9 |       | 3 7 5
    7 | 1 9 3 | 2 4  

Loop #3


8 6 3 |   1 9 | 5 2 7
4 1 5 | 7   2 | 9 3 6
7 9 2 | 3     |   8 4
---------------------
3 2 6 | 9 4 7 | 8 5 1
5 4 1 | 8 3 6 | 7 9 2
9 7 8 |     1 | 4 6 3
---------------------
2 3 4 |   7   |   1 9
1 8 9 |     4 | 3 7 5
6 5 7 | 1 9 3 | 2 4 8

Loop #4


8 6 3 | 4 1 9 | 5 2 7
4 1 5 | 7 8 2 | 9 3 6
7 9 2 | 3 6 5 | 1 8 4
---------------------
3 2 6 | 9 4 7 | 8 5 1
5 4 1 | 8 3 6 | 7 9 2
9 7 8 | 2 5 1 | 4 6 3
---------------------
2 3 4 | 5 7 8 | 6 1 9
1 8 9 | 6 2 4 | 3 7 5
6 5 7 | 1 9 3 | 2 4 8

Loop #5


8 6 3 | 4 1 9 | 5 2 7
4 1 5 | 7 8 2 | 9 3 6
7 9 2 | 3 6 5 | 1 8 4
---------------------
3 2 6 | 9 4 7 | 8 5 1
5 4 1 | 8 3 6 | 7 9 2
9 7 8 | 2 5 1 | 4 6 3
---------------------
2 3 4 | 5 7 8 | 6 1 9
1 8 9 | 6 2 4 | 3 7 5
6 5 7 | 1 9 3 | 2 4 8
```
</details>

### Exo_15

Niveau : Facile

**Exercice** :

- **Sans if**, faites en sorte que ce code ne lance pas d'erreur si la personne met un mauvais argument ou pas d'argument.

- Si la personne ne met pas d'argument ou 1 seul argument, affiche : "Vous deviez mettre votre prénom et nom en argument, mais vous pouvez encore le faire ici : ". Ensuite, lit ces valeurs et les affiche normalement.

- Ensuite utiliser 2 scanner.next() pour obliger l'utilisateur à entrer 2 valeurs.

```java
public class Exo015 {
    public static void main(String[] args){

        System.out.println("Prénom :" + args[0] + " Nom :" + args[1]);
    }
}
```

**Exemple de sortie attendue** :
```
java Exo015.java
Vous deviez mettre votre prénom et nom en argument, mais vous pouvez encore le faire ici : Maxime Fournier
Prénom :Maxime Nom :Fournier
```
### Exo_16

Niveau : Moyen

Reprenez l'exercice 71, mais le menu doit être fluide peu importe l'entrée de l'utilisateur.

- Si l'utilisateur entre un choix invalide, lui indique d'entrer un choix valide avec ses options et réessaye de lire une valeur de l'utilisateur.


```java
import java.util.Scanner;
import java.util.ArrayList;
public class Exo016{
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<String> facture = new ArrayList<>();


        String[] plats = {"Crevette", "Salade", "Frite", "Hamburger", "Gâteau"};
        float[] prix = {8.99f, 5.60f, 6.40f, 10.99f, 7.99f};
        while(true){
            System.out.println("");

            System.out.println("1. Ajouter un item");
            System.out.println("2. Retirer un item");
            System.out.println("3. Afficher le reçu");
            System.out.println("4. Terminer la transaction");
            String choix = scanner.nextLine();
            System.out.println("Vous avez choisi : " + choix);
            System.out.println("Appuyer sur enter pour continuer");
            System.out.println("");
            if(choix.equals("1")){
                for(int i = 0 ; i < plats.length ; i++){
                    System.out.printf("%d. %-14s%10.02f$\n",(i+1) , plats[i], prix[i]);
                }

                System.out.print("Entrez le numéro de l'item : ");
                choix = scanner.nextLine();
                facture.add(plats[Integer.parseInt(choix) - 1]);
            }
            else if(choix.equals("2")){
                
                afficherReçu(facture, prix);

                System.out.print("Quel item voulez-vous retirer : ");
                choix = scanner.nextLine();
                facture.remove(Integer.parseInt(choix));
            }
            else if(choix.equals("3")){
                afficherReçu(facture, prix);
            }
            else if(choix.equals("4")){
                afficherReçu(facture, prix);
                System.out.println();
                System.out.println("Merci pour votre visite!");
                break;
            }
            scanner.nextLine();
      

        }
    }
    public static void afficherReçu(ArrayList<String> facture, float[] prix){
        double total = 0;
        for(int i = 0 ; i <  facture.size() ; i++){
            total += prix[i];
            String prixFormatter = String.format("%.02f$", prix[i]);
            System.out.printf("%d. %-13s%10.02f$\n",(i+1) , facture.get(i), prix[i]);


        }
        System.out.println("-".repeat(27));
        System.out.printf("%-16s%10.2f$\n","Total", total);
        
    }
}
```

### Exo_17

Niveau : Difficile

${\textbf{\textsf{\color{purple}Avec Notepad++}}}$

Corriger les 14 erreurs
```java
import java.io.*;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Random;
import java.util.List;
import java.util.Collections;

public class Exo017 {
    public static void main(String[] args) {
        Random random = new Random(1);

        
        Groupe groupe4 = new Groupe(
            
            new ArrayList<>(
                Arrays.asList(
                    new Etudiant(1832491, "Alice"),
                    new Etudiant(2468103, "Bob"),
                    new Etudiant(3726145, "Charlie"),
                    new Etudiant(4859021, "David"),
                    new Etudiant(5983472, "Eve"),
                    new Etudiant(6129048, "Frank"),
                    new Etudiant(7235146, "Grace")
                    new Etudiant(8376012, "Hannah"),
                    new Etudiant(9453023, "Isaac"),
                    new Etudiant(1023485, "Jack"),
                    new Etudiant(2135749, "Karen"),
                    new Etudiant(3201854, "Louis"),
                    new Etudiant(4337602, "Mona"),
                    new Etudiant(5498321, "Nathan"),
                    new Etudiant(6571984, "Olivia"),
                    new Etudiant(7612493, "Paul"),
                    new Etudiant(8793461, "Quincy"),
                    new Etudiant(9834527, "Rachel"),
                    new Etudiant(1056743, "Sam"),
                    new Etudiant(2187630, "Tina"),
                    new Etudiant(3265984, "Ursula"),
                    new Etudiant(4306715, "Victor"),
                    new Etudiant(5394120, "Wendy"),
                    new Etudiant(6412309, "Xander"),
                    new Etudiant(7523018, "Yara"),
                    new Etudiant(8654092, "Zane"),
                    new Etudiant(9735084, "Amy"),
                    new Etudiant(1087416, "Ben"),
                    new Etudiant(2158367, "Clara"),
                    new Etudiant(3267419, "Daniel")
                )
            )
        );
        for(int i = 0; i < groupe4.etudiants.size ; i++){
            for(int j = 0 ; j < groupe4.etudiants.get(i).evaluations.length ; j++){
                groupe4.etudiants.get(i).evaluations[j].noteSur100 =  (random.nextInt(71) + 30);
            }
        }
        groupe4.afficheResultats();
        System.out.println();
        groupe4.trierParNote();
        groupe4.afficheResultats();
        
    }   
}
class Groupe{
    String nomCours;
    ArrayList<Etudiant> etudiants;

    public Groupe(nomCours, etudiants ){
        this.nomCours = nomCours;
        this.etudiants = etudiants;
    }

    public void afficheResultats(){
        for(int i = 0 ; i < this.etudiants.size() ; i++){
            this.etudiants.get(i).afficheResultat();
        }
    }
    public void trierParNote(){
        Collections.sort(this.etudiants, (etudiant1,etudiant2) -> -1 * compare(etudiant1.noteFinale(),etudiant2.noteFinale()));
    }

}


class Etudiant{
    int da;
    String nomComplet;
    String courriel;
    Evaluation[] evaluations = {
        new Evaluation("Examen 1", 0.2f),
        new Evaluation("Examen 2", 0.3f),
        new Evaluation("Examen Final", 0.5f),
    };
    
    public Etudiant(int da, String nomComplet){
        this.da = da;
        this.nomComplet = nomComplet;
    }
    public noteFinale(){
        byte note = 0;
        for(int i = 0; i < evaluations.length ; i++){
            note += this.evaluations[i].notePonderee();
        }
        return (byte)(note + 10);
    }
    public void afficheResultat(){
        String msg = this.da + " " + this.nomComplet + " ".repeat(10 - this.nomComplet.length());
        for(int i = 0 ; i < this.evaluations.length ; i++){
            String note = String.format("%d",this.evaluations[i].notePonderee());
            msg +=  note; 
        }
        msg += "| " + this.noteFinale()
        System.out.println(msg);

    }
}

class evaluation{
    String nom;
    float ponderation
    byte noteSur100 = 0;

    public Evaluation(String nom,float ponderation){
        this.nom = nom;
        this.ponderation = ponderation;
    }
    public byte notePonderee(){
        return (byte) (this.ponderation * noteSur100);
    }

    
}



```


### Exo_18

- Installer l'extention **Debugger for java**.
- Corriger cette version du code de l'Exo_11 de la série 1 où j'ai introduit une ou des erreurs.
    - Commencez par identifier l'erreur
    - Essayer de voir dans quel coin du code l'erreur se trouve
    - Mettez des breakpoints à cet endroit
    - Debugger!

```java
// - Créez un tableau d'entiers de taille 5. Remplissez le de 5 nombres aléatoires entre 0 et 100. 
// - Affichez le
// - Inverser l'ordre des éléments du tableau.
// - Affichez le

// **Exemple de sortie attendue** :
// ```
// [45,30,56,77,34]
// [34,77,56,30,45]
// ```
public class Exo018 {
    public static void main(String[] args) {
        int[] tableau = new int[5];

        for(int i = 0; i < tableau.length; i++){
            tableau[i] = (int)(Math.random() * 101);
        }

        afficherTableau(tableau);
        
        int mem;
        for(int i = 1; i < tableau.length; i++){
            mem = tableau[i];
            tableau[i] = tableau[tableau.length - i];
            tableau[tableau.length - i] = mem;
        }

        afficherTableau(tableau);
    
    }
    public static void afficherTableau(int[] tableau){
        System.out.print("[");
        for(int i = 0; i < tableau.length-1; i++){
            System.out.print(tableau[i] + ",");
        }
        System.out.print(tableau[tableau.length-1]);

        System.out.println("]");
    }
}

```

### Exo_19
Niveau moyen 

Corrige les 8 erreurs dans le code ci-dessous sans utiliser d'IDE

```java
class CompteBancaire {
    String titulaire;  
    double solde      

    // Constructeur pour initialiser le titulaire et le solde
    public CompteBancaire(Byte titulaire, double solde) { 
        this.titulaire = titulaire;
        this.solde; 
    }

    // Méthode pour déposer un montant sur le compte
    public void deposer(double montant) {
        if (montant > 0) {
            solde = montant; 
            System.out.println("Montant déposé : " + montant + "€");
        } else {
            System.println("Le montant à déposer doit être positif."); 
        }
    }

    // Méthode pour retirer un montant du compte
    public static void retirer(double montant) {
        if (montant > 0 && montant <= solde) {
            solde -= montant;
            System.out.println("Montant retiré : " + montant + "€");
        } else if (montant < solde) { 
            System.out.println("Solde insuffisant. Retrait impossible.");
        } else {
            System.out.println("Le montant à retirer doit être positif.");
        }
    }

    // Méthode pour afficher le solde du compte
    public void afficherSolde() {
        System.out.println("Solde actuel : "  solde  "€");
    }

    // Méthode pour afficher les informations du titulaire et son solde
    public void afficherInfo() {
        System.out.println("Titulaire : " + titulaire + ", Solde : " + solde + "€");
    }
}


/*
 * Il n'y a pas d'erreur dans la partie ci-dessous
 * 
 */
public class Exo019 {
    public static void main(String[] args) {
        // Création de plusieurs instances de la classe CompteBancaire
        CompteBancaire compte1 = new CompteBancaire("Alice", 1000);
        CompteBancaire compte2 = new CompteBancaire("Bob", 500);

        // Effectuer des dépôts
        compte1.deposer(200);  // Déposer 200€ sur le compte d'Alice
        compte2.deposer(50);   // Déposer 50€ sur le compte de Bob

        // Effectuer des retraits
        compte1.retirer(300);  // Retirer 300€ du compte d'Alice
        compte2.retirer(600);  // Essayer de retirer 600€, mais solde insuffisant

        // Afficher les résultats
        compte1.afficherInfo();  // Afficher les informations du compte d'Alice
        compte2.afficherInfo();  // Afficher les informations du compte de Bob
    }
}

```

### Exo_20
Niveau Facile

Créez une classe Personne avec les propriétés privées suivantes :

- nom (chaîne de caractères) | Valeur par défaut : Chaine vide.

- age (entier) | Valeur par défaut : -1.

- ville (chaîne de caractères) | Valeur par défaut : Chaine vide.

Ajoutez des méthodes publiques pour accéder et modifier ces propriétés de manière sécurisée.

Lors de la modification de l'âge. L'âge doit être compris entre 0 et 125 ans. Si une tentative de modification en dehors de cette plage est détectée, la modification ne doit pas être effectuée.

### Exo_21 
Niveau Difficile

Cette question comportera 2 classes:

Créez une classe **Depense** qui possède les attributs privés suivants:

- **nom** (String) | Valeur par défaut : ""
- **cout** (flottant) | Valeur par défaut : Non déclaré
- **categorie** (enum) | Valeur par défaut : diver // l'énum contient voyage, santé, habitation, nourriture, éducation,  loisir, diver.


Ajouter la méthode toString qui permet d'afficher le nom et le coût dans une chaine de caractère de taille 50 avec le nom aligné à gauche et le coût aligné à droite. Le coût ne sera pas plus de 10 caractères.




Créez une classe **Budget** qui possède les attributs privés suivants:

- **montantTotal** (flottant) | Valeur par défaut : 0.0
- **montantUtilise** (flottant) | Valeur par défaut : 0.0
- **depenses** (liste de Depenses) | Valeur par défaut : liste vide


Ajoutez des méthodes publiques permettant :

1. **Accéder et modifier** les propriétés de manière sécurisée.
    - On doit pouvoir ajouter, modifier et retirer une dépense (Donc 3 méthodes)
2. Lors de la modification du **montantTotal**, vous devez vérifier que cette valeur soit strictement positive. Si une tentative de modification est effectuée avec une valeur négative ou nulle, la modification ne doit pas être réalisée.
3. Lors de la modification du **montantUtilise**, vérifiez que ce montant ne dépasse jamais le **montantTotal**. Si le montant utilisé est supérieur au montant total, la modification ne doit pas être effectuée.
4. Créez une méthode qui calcule et retourne le **montant restant** dans le budget en soustrayant le **montantUtilise** du **montantTotal**.
5. Créez une méthode qui retourne un **détails du budget** sous forme de chaîne de caractères, indiquant le **montantTotal**, le **montantUtilise**, le **montant restant** et la **catégorie**, par exemple : *"Budget total de 1000.0, utilisé 400.0, restant 600.0."*
6. Ajoutez une méthode static qui permet de **comparer deux budgets**. Cette méthode retournera **True** si les deux budgets ont la même **catégorie** et le même **montantTotal**, **False** sinon.
7. Enfin, créez une méthode qui vérifie si le **budget est équilibré** (c'est-à-dire si le **montantUtilise** est égal au **montantTotal**), et retourne un message indiquant si le budget est "équilibré", "en excédent" ou "en déficit".

Assurez-vous de bien gérer les erreurs en cas de tentatives de modification incorrectes, et de fournir un retour clair lorsqu'une modification échoue.


### Exo_25

Niveau Difficile

Créez une classe **Personne** qui possède les propriétés privées suivantes :

- **nom** (chaîne de caractères) | Valeur par défaut : "Inconnu"
- **age** (entier) | Valeur par défaut : -1
- **ville** (chaîne de caractères) | Valeur par défaut : "Non renseignée"
- **dateNaissance** (chaîne de caractères au format "YYYY-MM-DD") | Valeur par défaut : "0000-00-00"

<!-- Ajouter le constructeur -->
Ajoutez un constructeur qui prend en paramètre le nom, la ville et la date de naissance sous le format YYYY-MM-JJ. Assigne la valeur à tous les attribut(Regarder le setDateNaissance)

Ajoutez des méthodes publiques suivante:
1. setter & getter pour nom, sans contrainte

2. setter pour age: vérifie que l'âge est entre 0 et 125, sinon ne cahnge pas l'âge et affiche un message d'erreur.

3. getter pour age.

4. setter/getter pour ville

5. (DIFFICILE) La méthode de modification de **date_naissance** doit valider que la date soit bien dans le passé et soit au format "YYYY-MM-DD". Si une tentative de modification est effectuée avec une date incorrecte ou future, la modification ne doit pas être réalisée.

6. Créez une méthode qui retourne l'âge actuel de la personne calculé à partir de sa **date_naissance**, en prenant en compte la date actuelle. Si la date de naissance est invalide, retournez une valeur indiquant une erreur ("Date de naissance invalide").

7. Implémentez une méthode nommée *getPresentation* permettant de récupérer le nom et l'âge dans une seule phrase de type : *"Je m'appelle [nom] et j'ai [âge] ans."*
8. Ajoutez une méthode statique qui compare deux objets **Personne** et retourne **True** si elles ont le même nom et la même ville, **False** sinon.

Voici quelques exercices sur l'héritage en Java pour aider à mieux comprendre ce concept :

---

### Exo_26

**Niveau : Facile**

### Classe **Animal**, **Chien** et **Chat**

1. Créez une classe **Animal** avec les attributs suivants :
   - **nom** (de type `String`) : représente le nom de l'animal.
   - **age** (de type `int`) : représente l'âge de l'animal.
   - **race** (de type `String`) : représente la race de l'animal.

    Cette classe attribue des valeurs à tous ses attributs avec des paramètres donnés au constructeur.

    N'oubliez pas l'encapsulation.

    
2. Créez une classe **Chien** qui hérite de la classe **Animal** 

3. La classe **Chien** doit avoir une méthode **parler()** qui renvoi "Woof!" .

4. La classe **Chat** doit avoir une méthode **parler()** qui renvoi "Meow!" .

5. Les classe **Chien** et **Chat** doivent avoir une méthode **sePresenter()** qui affiche "Je suis un [nom de la race], mon nom est [nom], j'ai [âge] ans ([Le son de l'animal -> Woof! si c'est un chien])."
#### Exemple d'utilisation :

```java
public static void main(String[] args) {
    Chien chien = new Chien("Rex", 3, "Berger Allemand");
    Chat chat = new Chat("Matou", 12, "Sphinx");
    

    chien.sePresenter();
    chien.parler();

    chat.sePresenter();
    chat.parler();
}
```

### Sortie attendue :

```
Je suis un Berger Allemand, mon nom est Rex, j'ai 3 ans (Woof!).
Je suis un Sphinx, mon nom est Matou, j'ai 12 ans (Meow!).
```

---



### Exo_28

**Niveau : Moyen**

### Classe **Personne**, **Etudiant** et **Professeur**

1. Créez une classe **Personne** avec les attributs suivants :
   - **nom** (de type `String`) : représente le nom de la personne.
   - **age** (de type `int`) : représente l'âge de la personne.
   - **adresse** (de type `String`) : représente l'adresse de la personne.

2. Créez une classe **Etudiant** qui hérite de la classe **Personne** et ajoute un attribut :
   - **filiere** (de type `String`) : représente la filière d'études de l'étudiant.
   - **numEtudiant** (de type `String`) : représente le numéro d'étudiant.

3. Créez une classe **Professeur** qui hérite de la classe **Personne** et ajoute un attribut :
   - **matiere** (de type `String`) : représente la matière enseignée par le professeur.
   - **salaire** (de type `double`) : représente le salaire du professeur.

4. Faites la méthode sePresenter dans Personne qui affiche  "Je suis [nom], j'ai [age] ans et mon adresse est [adresse]"

5. Chaque classe enfant doit avoir une méthode **seDecrire()** pour afficher les informations de la personne.

6. La classe **Etudiant** doit avoir une méthode **etudier()** qui affiche "L'étudiant [nom] étudie [filiere]".

7. La classe **Professeur** doit avoir une méthode **enseigner()** qui affiche "Le professeur [nom] enseigne [matiere]".

8. Vous devez faire les setter/getter pour tous les attributs et les constructeur doivent prendre en paramètre une valeur pour chaque attribut.
 
#### Exemple d'utilisation :

```java
public static void main(String[] args) {
    Personne personne = new Personne("Jean", 40, "10 rue des Lilas");
    Etudiant etudiant = new Etudiant("Marie", 22, "15 rue de la Paix", "Informatique", "E123");
    Professeur professeur = new Professeur("Mr. Dupont", 45, "12 avenue des Champs", "Mathématiques", 2500.00);

    personne.sePresenter();
    etudiant.seDecrire();
    etudiant.etudier();
    professeur.seDecrire();
    professeur.enseigner();
}
```

### Sortie attendue :

```
Je suis Jean, j'ai 40 ans et mon adresse est 10 rue des Lilas
Je suis Marie, j'ai 22 ans et mon adresse est 15 rue de la Paix
Je suis en filière Informatique, Numéro étudiant: E123
L'étudiant Marie étudie Informatique
Je suis Mr. Dupont, j'ai 45 ans et mon adresse est 12 avenue des Champs
J'enseigne la matière Mathématiques, salaire: 2500.00€
L'enseignant Mr. Dupont enseigne Mathématiques
```

---

# Exo 29

Regarder bien tous les fichiers du projet **420210/cours/src/main/java/solution_exo/serie2/exo029/src/main/java/cours**

Ils contiennent tous des erreurs de visibilitées. Vérifier que vous comprenez bien **public,protected et private**.



# Exo 30

INDENTATION!

Corrige l'indentation dans ce code:

```java
package solution_exo.serie2;


import java.util.Scanner;
import java.util.ArrayList;
public class Exo071{
public static void main(String[] args) {
Scanner scanner = new Scanner(System.in);
ArrayList<String> facture = new ArrayList<>();


String[] plats = {"Crevette", "Salade", "Frite", "Hamburger", "Gâteau"};
float[] prix = {8.99f, 5.60f, 6.40f, 10.99f, 7.99f};
while(true){
System.out.println("");

System.out.println("1. Ajouter un item");
System.out.println("2. Retirer un item");
System.out.println("3. Afficher le reçu");
System.out.println("4. Terminer la transaction");
String choix = scanner.nextLine();
System.out.println("Vous avez choisi : " + choix);
System.out.println("Appuyer sur enter pour continuer");
System.out.println("");
if(choix.equals("1")){
for(int i = 0 ; i < plats.length ; i++){
System.out.printf("%d. %-14s%10.02f$\n",(i+1) , plats[i], prix[i]);
}

System.out.print("Entrez le numéro de l'item : ");
choix = scanner.nextLine();
facture.add(plats[Integer.parseInt(choix) - 1]);
}
else if(choix.equals("2")){

afficherReçu(facture, prix);

System.out.print("Quel item voulez-vous retirer : ");
choix = scanner.nextLine();
facture.remove(Integer.parseInt(choix));
}
else if(choix.equals("3")){
afficherReçu(facture, prix);
}
else if(choix.equals("4")){
afficherReçu(facture, prix);
System.out.println();
System.out.println("Merci pour votre visite!");
break;
}
scanner.nextLine();


}
}
public static void afficherReçu(ArrayList<String> facture, float[] prix){
double total = 0;
for(int i = 0 ; i <  facture.size() ; i++){
total += prix[i];
String prixFormatter = String.format("%.02f$", prix[i]);
System.out.printf("%d. %-13s%10.02f$\n",(i+1) , facture.get(i), prix[i]);


}
System.out.println("-".repeat(27));
System.out.printf("%-16s%10.2f$\n","Total", total);

}
}
```

# Exo 31

Créez un projet avec la structure de Maven et qui possède les 2 fichiers suivants:

```java
package exo0;
import utils.math.Pythagore;
public class Main {

    //Calculer l'hypothénuse d'un triangle carré avec les cathètes 3 & 4
     
    public static void main(String[] args) {
        System.out.println("l'hypothénuse d'un triangle carré avec les cathètes 3 & 4 : " + Pythagore.calculTHMPythagore(3, 4));
    }
}

```

```java
package utils.math;

public class Pythagore {
    public static double calculTHMPythagore(double a, double b){
        return Math.abs(Math.sqrt(Math.pow(a,2) + Math.pow(b,2)));
    }
}
```


# Exo 32 A
Associe les définitions avec les exceptions : 

---
A : Se produit lorsqu'une référence null est utilisée pour appeler une méthode ou accéder à une propriété.

B : Se produit lorsqu'on tente d'accéder à un indice invalide dans un tableau.

C : Se produit lors d'une opération arithmétique illégale, comme une division par zéro.

D : Se produit lorsqu'un argument passé à une méthode est illégal ou inapproprié.

E : Se produit lorsqu'on tente d'accéder à un index en dehors des limites dans une collection (ex. ArrayList, String, etc.).

---

1 : IllegalArgumentException

2 : IndexOutOfBoundsException

3 : NullPointerException

4 : ArrayIndexOutOfBoundsException

5 : ArithmeticException

---

# Exo 32 B
Associe les codes avec les exceptions : 

---
A : 
```java
String str = null;
int length = str.length();
```

B :
```java
int[] arr = new int[5];
System.out.println(arr[10]);
```

C : 
```java
int result = 10 / 0; 
```

D : 
```java
void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age ne peut pas être négatif");
    }
}
```

E : 
```java
List<String> list = new ArrayList<>();
list.add("Item");
System.out.println(list.get(2)); 
```
---

1 : IllegalArgumentException

2 : IndexOutOfBoundsException

3 : NullPointerException

4 : ArrayIndexOutOfBoundsException

5 : ArithmeticException

---

# Exo 33
Moyen
### Gestion des vendeurs dans une entreprise

#### Contexte :

Dans une entreprise, il existe deux types de vendeurs : **les vendeurs en magasin** et **les vendeurs en ligne**. Chaque vendeur reçoit un salaire de base, et en plus, il touche une commission en fonction de ses ventes. Les vendeurs en magasin bénéficient d'une commission calculée en fonction du montant des ventes qu'ils réalisent, tandis que les vendeurs en ligne bénéficient également d'une commission, mais avec une récompense supplémentaire basée sur le nombre de clics générés par leurs liens d'affiliation.

### Objectifs :

1. **Créer une classe `Vendeur`** qui contiendra les informations communes à tous les vendeurs :
   - `nom` : le nom du vendeur.
   - `salaireDeBase` : le salaire de base du vendeur.
   - `tauxCommission` : le taux de commission que le vendeur touche sur les ventes réalisées.
   - `ventes` : le montant total des ventes réalisées par le vendeur.

   Cette classe doit également inclure une méthode `toString` qui retourne le détail des informations du vendeur, y compris le calcul des commissions et du salaire total.

2. **Créer une sous-classe `VendeurMagasin`** qui hérite de la classe `Vendeur` et représente les vendeurs en magasin. Cette classe n'a pas d'attributs supplémentaires, mais elle doit redéfinir la méthode `toString` pour afficher le salaire total du vendeur en magasin, calculé sur la base des ventes et des commissions.

3. **Créer une sous-classe `VendeurEnLigne`** qui hérite également de la classe `Vendeur` et représente les vendeurs en ligne. Cette classe dispose d'un attribut supplémentaire :
   - `nombreClics` : le nombre de clics générés par les liens d'affiliation du vendeur en ligne.

   La méthode `toString` doit être redéfinie pour afficher les détails du vendeur en ligne, en prenant en compte à la fois la commission sur les ventes et une commission supplémentaire basée sur le nombre de clics. La commission sur les clics est fixée à 0,5 € par clic.


### Exigences supplémentaires :

- Utilisez la méthode `toString` pour afficher de manière lisible et formatée les informations de chaque vendeur, y compris :
  - Le nom.
  - Le salaire de base.
  - Le total des commissions.
  - Le salaire total (salaire de base + commissions).
  
- Implémentez des tests pour vérifier que les calculs de salaire et de commissions sont corrects pour les deux types de vendeurs.


## Exemple d'utilisation : 
```java
public static void main(String[] args) {
    // Création d'un vendeur en magasin
    VendeurMagasin vendeurMagasin = new VendeurMagasin("Jean Dupont", 1500, 0.05, 10000 ,200);

    System.out.println(vendeurMagasin);

    // Création d'un vendeur en ligne
    VendeurEnLigne vendeurEnLigne = new VendeurEnLigne("Marie Dubois", 1200, 0.008, 50000, 1500);


    System.out.println(vendeurEnLigne);
}

```
### Exemple de sortie attendue :

```
Nom : Jean Dupont
Salaire de base : 1500.00 €
Total des commissions : 500.00
Salaire total : 2000.00

Nom : Marie Dubois
Salaire de base : 1200.00 €
Total des commissions : 900.00
Salaire total : 2100.00
```


# Exo 34

## 34.1
Quel est le mot manquant dans ce code :

```java
try {
    int result = 10 / 0;  // Division par zéro qui va lever une exception ArithmeticException
} (ArithmeticException e) {
    System.out.println("Erreur: " + e.getMessage());
} finally {
    System.out.println("Bloc finally exécuté.");
}
```
## 34.2

Placez en ordre du moins visible au plus visible les 3 mots-clés qui indique la visibilité d'un attribut.

## 34.3

Si mon projet Maven s'appelle robot et que le seul fichier java qui s'y trouve est dans le package extermination.humain et se nomme Main.java :


Quelle est le chemin relatif à la racine du projet?



## 34.4
Si la classe X est le parent de la classe Y, comment écrirais-tu ces classes.


## 34.5

Quel mot clef me permet d'accéder au constructeur de la classe parent à partir de la classe enfant?

## 34.6

Écris-moi la signature de la méthode toString

## 34.7

Quel est le type le plus optimisé pour enregistrer des valeurs entières strictement entre -10 et 20000?

## 34.8

Vrai ou faux, depuis la classe enfant j'ai accès aux attributs privés de la classe parent.

## 34.9

Vrai ou faux, depuis la classe enfant j'ai accès aux attributs protégé(protected) de la classe parent.



## 34.10

Vrai ou faux, depuis une 2e classe qui n'est pas du même package que la première, je peux accéder aux attributs si je les importes.


<!-- # Exo 35
Niveau : Difficile

MergeSort -->

# Formatif

Vous devez remettre les 2 questions dans un package nommé question1 et question2 respectivement. Utilisez Maven.

![alt text](annexe/pres.png)
Pour toutes les questions, vous devez respecter les principes de l’encasulation et faire le plus de getter&setter possible(Pour tous les attributs qui ne sont pas des Arrays ou des Collections). 
## Question 1 (50pts)

### Classe Evaluation (5pts)
Faites l'indentation de la classe Evaluation.
```java
class Evaluation{
private String nom;
private float ponderation;
private byte noteSur100 = 0;

public Evaluation(String nom,float ponderation){
this.nom = nom;
this.ponderation = ponderation;
}
public byte notePonderee(){
return (byte) (this.ponderation * this.noteSur100);
}
public String getNom() {
return nom;
}
public void setNom(String nom) {
this.nom = nom;
}
public float getPonderation() {
return ponderation;
}
public void setPonderation(float ponderation) {
this.ponderation = ponderation;
}
public byte getNoteSur100() {
return noteSur100;
}
public void setNoteSur100(byte noteSur100) {
this.noteSur100 = noteSur100;
}   
}
```
### Classe Etudiant

La classe **Etudiant** doit posséder les éléments suivants :

#### Attributs :
- **da** (de type `int`) : représente le numéro de dossier de l'étudiant.
- **nomComplet** (de type `String`) : représente le nom complet de l'étudiant.
- **evaluations** (de type `Evaluation[]`) : un tableau d'objets **Evaluation**, contenant trois évaluations (deux examens et un examen final) avec leurs pondérations respectives (Examen 1 : 0.2, Examen 2 : 0.3, Examen Final : 0.5).

#### Constructeur :
- Un constructeur public qui prend en paramètres `da` et `nomComplet`, et initialise les attributs correspondants. Le tableau **evaluations** est déjà initialisé avec trois évaluations prédéfinies.

#### Méthodes :

0. Les getter&setter pour **da** et **nomComplet** 
1. **getEvaluation** : prend en paramètre un index et retourne l'évaluation à cet index.
2. **getNbEvaluations** : retourne le nombre d'évaluations.
3. **noteFinale()** : Cette méthode calcule la **note finale** de l'étudiant en additionnant les notes pondérées de toutes les évaluations. Elle renvoie la somme totale sous forme de `byte`.
4. **afficheResultat()** : Cette méthode affiche le résultat de l'étudiant, en affichant son numéro de dossier, son nom complet, ainsi que les résultats des évaluations (notes pondérées), suivi de la note finale de l'étudiant.

#### Exemple d'utilisation :

```java
public class Main { 
    public static void main(String[] args) { 
        // Créer un étudiant 
        Etudiant etudiant = new Etudiant(1234567, "Jean Dupont"); 
 
        // Définir les notes obtenues pour chaque examen 
        etudiant.getEvaluation(0).setNoteSur100((byte)80);  // Examen 1 

        etudiant.getEvaluation(1).setNoteSur100((byte)90);  // Examen 2 

        etudiant.getEvaluation(2).setNoteSur100((byte)75);  // Examen Final 
         
 
        // Afficher les résultats 
        etudiant.afficheResultat(); 
    } 
} 
```

### Sortie attendue :

```
1234567 Jean Dupont  16 27 37 | 80
```

### Classe **Groupe**(15pts)


#### Méthodes :

1. **trierParNote()** : Cette méthode trie les étudiants dans l'ordre décroissant de leur note finale en utilisant **Collections.sort()** avec un `Comparator`. (10pts)

Si 2 étudiants ont la même note, ils doivent être trié par nom complet également de a à z(en ordre alphabétique).(5pts)

#### Exemple d'utilisation :

```java
package solution_exo.serie2;
import java.io.*;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Random;
import java.util.List;
import java.util.Collections;

public class Exo010 {
    public static void main(String[] args) {
        Random random = new Random(1);

        
        Groupe groupe4 = new Groupe(
            "420-210",
            new ArrayList<>(
                Arrays.asList(
                    new Etudiant(1832491, "Alice"),
                    new Etudiant(2468103, "Bob"),
                    new Etudiant(3726145, "Charlie"),
                    new Etudiant(4859021, "David"),
                    new Etudiant(5983472, "Eve"),
                    new Etudiant(6129048, "Frank"),
                    new Etudiant(7235146, "Grace"),
                    new Etudiant(8376012, "Hannah"),
                    new Etudiant(9453023, "Isaac"),
                    new Etudiant(1023485, "Jack"),
                    new Etudiant(2135749, "Karen"),
                    new Etudiant(3201854, "Louis"),
                    new Etudiant(4337602, "Mona"),
                    new Etudiant(5498321, "Nathan"),
                    new Etudiant(6571984, "Olivia"),
                    new Etudiant(7612493, "Paul"),
                    new Etudiant(8793461, "Quincy"),
                    new Etudiant(9834527, "Rachel"),
                    new Etudiant(1056743, "Sam"),
                    new Etudiant(2187630, "Tina"),
                    new Etudiant(3265984, "Ursula"),
                    new Etudiant(4306715, "Victor"),
                    new Etudiant(5394120, "Wendy"),
                    new Etudiant(6412309, "Xander"),
                    new Etudiant(7523018, "Yara"),
                    new Etudiant(8654092, "Zane"),
                    new Etudiant(9735084, "Amy"),
                    new Etudiant(1087416, "Ben"),
                    new Etudiant(2158367, "Clara"),
                    new Etudiant(3267419, "Daniel")
                )
            )
        );
        for(int i = 0; i < groupe4.nbEtudiants() ; i++){
            for(int j = 0 ; j < groupe4.getEtudiant(i).getNbEvaluation() ; j++){
                groupe4.getEtudiant(i).getEvaluation(j).setNoteSur100((byte) (random.nextInt(71) + 30));
            }
        }
        groupe4.afficheResultats();
        System.out.println();
        groupe4.trierParNote();
        groupe4.afficheResultats();
        
    }   
}
class Groupe{
    private String nomCours;
    private ArrayList<Etudiant> etudiants;

    public Groupe(String nomCours, ArrayList<Etudiant> etudiants ){
        this.setNomCours(nomCours);
        this.etudiants = etudiants;
    }

    public void setNomCours(String nomCours){
        return this.nomCours = nomCours;
    }

    public Etudiant getEtudiant(int index){
        return etudiants.get(index);
    }

    public int nbEtudiants(){
        return etudiants.size();
    }

    public void afficheResultats(){
        for(int i = 0 ; i < this.etudiants.size() ; i++){
            this.etudiants.get(i).afficheResultat();
        }
    }

    public void trierParNote(){
       
    }
    
}


```

### Sortie attendue :

#### Avant le tri :
```
1832491 Alice     16 27 25 | 68
2468103 Bob       13 11 35 | 59
3726145 Charlie   16 10 36 | 62
4859021 David     16 11 43 | 70
5983472 Eve        8 19 25 | 52
6129048 Frank     19 27 39 | 85
7235146 Grace     15  9 31 | 55
8376012 Hannah    10  9 48 | 67
9453023 Isaac      8 10 34 | 52
1023485 Jack      16 20 40 | 76
2135749 Karen     17 20 46 | 83
3201854 Louis     10 11 21 | 42
4337602 Mona      17 18 44 | 79
5498321 Nathan     7 13 41 | 61
6571984 Olivia    11 29 37 | 77
7612493 Paul       7 16 25 | 48
8793461 Quincy    12 18 24 | 54
9834527 Rachel    11 15 49 | 75
1056743 Sam       19 18 40 | 77
2187630 Tina      15 14 41 | 70
3265984 Ursula    18 20 50 | 88
4306715 Victor     9 16 37 | 62
5394120 Wendy     12 16 17 | 45
6412309 Xander    11 28 34 | 73
7523018 Yara      14 25 40 | 79
8654092 Zane      15 16 40 | 71
9735084 Amy       18 12 20 | 50
1087416 Ben       12 28 36 | 76
2158367 Clara      8 13 42 | 63
3267419 Daniel    14 11 42 | 67
```

#### Après le tri par note finale :
```
--- Après tri par note finale ---
3265984 Ursula    18 20 50 | 88
6129048 Frank     19 27 39 | 85
2135749 Karen     17 20 46 | 83
4337602 Mona      17 18 44 | 79
7523018 Yara      14 25 40 | 79
6571984 Olivia    11 29 37 | 77
1056743 Sam       19 18 40 | 77
1023485 Jack      16 20 40 | 76
1087416 Ben       12 28 36 | 76
9834527 Rachel    11 15 49 | 75
6412309 Xander    11 28 34 | 73
8654092 Zane      15 16 40 | 71
4859021 David     16 11 43 | 70
2187630 Tina      15 14 41 | 70
1832491 Alice     16 27 25 | 68
8376012 Hannah    10  9 48 | 67
3267419 Daniel    14 11 42 | 67
2158367 Clara      8 13 42 | 63
3726145 Charlie   16 10 36 | 62
4306715 Victor     9 16 37 | 62
5498321 Nathan     7 13 41 | 61
2468103 Bob       13 11 35 | 59
7235146 Grace     15 9  31 | 55
8793461 Quincy    12 18 24 | 54
5983472 Eve        8 19 25 | 52
9453023 Isaac      8 10 34 | 52
9735084 Amy       18 12 20 | 50
7612493 Paul       7 16 25 | 48
5394120 Wendy     12 16 17 | 45
3201854 Louis     10 11 21 | 42
```

## Question 2 (20pts)

### Classe **Animal**, **Chien** et **Chat**

0. Les getter&setter pour tous les attributs. 
1. Créez une classe **Animal** avec les attributs suivants :
   - **nom** (de type `String`) : représente le nom de l'animal.
   - **age** (de type `int`) : représente l'âge de l'animal.
   - **race** (de type `String`) : représente la race de l'animal.

    Cette classe attribue des valeurs à tous ses attributs avec des paramètres donnés au constructeur.

    N'oubliez pas l'encapsulation.

    
2. Créez une classe **Chien** qui hérite de la classe **Animal** 

3. La classe **Chien** doit avoir une méthode **parler()** qui renvoi "Woof!" .

4. La classe **Chat** doit avoir une méthode **parler()** qui renvoi "Meow!" .

5. Les classe **Chien** et **Chat** doivent avoir une méthode **sePresenter()** qui affiche "Je suis un [nom de la race], mon nom est [nom], j'ai [âge] ans ([Le son de l'animal -> Woof! si c'est un chien])."

#### Exemple d'utilisation :

```java
public static void main(String[] args) {
    Chien chien = new Chien("Rex", 3, "Berger Allemand");
    Chat chat = new Chat("Matou", 12, "Sphinx");
    

    chien.sePresenter();
    chien.parler();

    chat.sePresenter();
    chat.parler();
}
```

### Sortie attendue :

```
Je suis un Berger Allemand, mon nom est Rex, j'ai 3 ans (Woof!).
Je suis un Sphinx, mon nom est Matou, j'ai 12 ans (Meow!).
```

---