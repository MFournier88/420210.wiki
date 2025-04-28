
# Redéfinition

La redéfinition (ou "overriding" en anglais) en programmation orientée objet, notamment en Java, fait référence à la capacité d'une classe enfant (ou sous-classe) de fournir une implémentation spécifique pour une méthode déjà définie dans sa classe parente (ou superclasse). 

En Java, lorsqu'une classe enfant hérite d'une classe parente, elle hérite également de toutes ses méthodes publiques et protégées (et peut accéder aux méthodes package privées via des méthodes publiques ou protégées définies dans la superclasse). Parfois, la classe enfant peut avoir besoin d'une implémentation différente d'une méthode déjà définie dans sa classe parente.

Pour redéfinir une méthode en Java, la classe enfant doit fournir une nouvelle implémentation de la méthode avec la même signature (nom de méthode, liste de paramètres et type de retour) que la méthode dans la classe parente. Cette nouvelle implémentation remplace alors la méthode héritée de la classe parente lorsqu'elle est appelée pour les instances de la classe enfant.

Voici un exemple simple pour illustrer la redéfinition en Java :

```java
// Classe parente
class Animal {
    public void manger(){
        System.out.println("Miam!");
    }
    public void parler() {
        System.out.println("Les animaux ne parlent pas.");
    }
}

// Classe enfant
class Chien extends Animal {
    @Override // Annotation obligatoire dans mon cours
    public void parler() {
        System.out.println("Le chien aboie.");
    }

    public void donnerLaPatte(){
        System.out.println("Gives the paw");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal();
        animal.parler(); // Affiche: Les animaux ne parlent pas.

        Chien chien = new Chien(); 
        chien.parler(); // Affiche: Le chien aboie.
    }
}
```

Dans cet exemple, la méthode parler() est redéfinie dans la classe Chien, ce qui permet à l’objet Chien d'avoir un comportement différent de celui de la classe parente Animal. Lorsque vous appelez `parler()` sur une instance de `Chien`, il exécute la version définie dans la classe `Chien`. C'est ce qu'on appelle une redéfinition.


# Surcharge

La surcharge se produit lorsqu'une classe a plusieurs méthodes portant le même nom mais avec des signatures de paramètres différentes. Lors de l'appel de la méthode, Java sélectionne la méthode appropriée en fonction du nombre et du type de paramètres fournis.

Exemple :
```java
class Calculatrice {
    public int additionner(int a, int b) {
        return a + b;
    }

    public double additionner(double a, double b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculatrice calc = new Calculatrice();
        System.out.println(calc.additionner(5, 3)); // Appelle la méthode additionner(int, int)
        System.out.println(calc.additionner(2.5, 3.7)); // Appelle la méthode additionner(double, double)
    }
}
```


# Polymorphisme
Le polymorphisme en Java fait référence à la capacité d'un objet de prendre différentes formes (ou types) à différents moments de l'exécution. Cela permet à une classe de traiter des objets de ses sous-classes de manière uniforme. Le polymorphisme est souvent associé à l'héritage et à la redéfinition de méthodes.

Le polymorphisme en Java est principalement réalisé à travers deux mécanismes : le polymorphisme par substitution et le polymorphisme par surcharge.

1. **Polymorphisme par substitution (ou redéfinition) :** Comme expliqué dans la réponse précédente, le polymorphisme par substitution permet à une sous-classe de fournir une implémentation spécifique pour une méthode déjà définie dans sa superclasse. Cela signifie que lorsqu'un objet de la sous-classe est référencé par une référence de la superclasse, l'exécution de la méthode se fait selon la définition de la sous-classe.

   Exemple :
```java
// Classe parente
class Animal {
    public void manger(){
        System.out.println("Miam!");
    }
    public void parler() {
        System.out.println("Les animaux ne parlent pas.");
    }
}

// Classe enfant
class Chien extends Animal {
    @Override // Annotation obligatoire dans mon cours
    public void parler() {
        System.out.println("Le chien aboie.");
    }

    public void donnerLaPatte(){
        System.out.println("Gives the paw");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal();
        animal.parler(); // Affiche: Les animaux ne parlent pas.

        Animal chien = new Chien(); 
        chien.parler(); // Affiche: Le chien aboie.
    }
}
```

2. Pour la **surcharge**, dès qu'il y a surcharge, il y a polymorphisme.

Le polymorphisme permet de rendre le code plus flexible, réutilisable et évolutif en favorisant la conception orientée objet. Il favorise également l'encapsulation en permettant de manipuler des objets de manière générale, sans se soucier des détails de leur implémentation spécifique.

```java

package solution_exo.serie3;

import java.util.Arrays;
import java.util.Comparator;

public class Exo0 {
    public static void main(String[] args) {
        Animal[] ferme = { 
                            new Chien("Rex", 3),
                            new Chat("Lily", 5), 
                            new Poule("Bernadette", 1),
                            new Vache("Jacqueline", 10),
                            new Mouton("Sam", 4)
        };

        Arrays.sort(ferme, new Comparator<Animal>() {
            @Override
            public int compare(Animal animal1, Animal animal2) {
                return animal1.getAge() - animal2.getAge(); 
            }
        });

        for( Animal animal : ferme){
            System.out.println(animal.parole());
        }

    }

}
class Animal{
    String nom;
    int age;


    public String getNom() {
        return nom;
    }

    public int getAge() {
        return age;
    }

    public Animal(String nom, int age) {
        this.nom = nom;
        this.age = age;
    }    
    public String parole(){
        return "";
    }
}

class Chien extends Animal{

    public Chien(String nom, int age) {
        super(nom, age);
    }

    public String parole(){
        return "Woof";
    }

}

class Chat extends Animal{

    public Chat(String nom, int age) {
        super(nom, age);
    }

    public String parole(){
        return "Meow!";
    }

}
class Poule extends Animal{

    public Poule(String nom, int age) {
        super(nom, age);
    }

    public String parole(){
        return "Bekayyy";
    }

}

class Vache extends Animal{

    public Vache(String nom, int age) {
        super(nom, age);
    }

    public String parole(){
        return "Meeuuuuuu";
    }

}

class Mouton extends Animal{

    public Mouton(String nom, int age) {
        super(nom, age);
    }

    public String parole(){
        return "Behehehehehe";
    }
}
```


### 1. **Qu'est-ce qu'un HashMap ?**
   - **HashMap** stocke des données sous forme de paires clé-valeur et permet une récupération efficace des valeurs à partir de la clé.

### 2. **Caractéristiques principales**
   - **Structure basée sur le hachage** : Utilise une table de hachage pour stocker les données.
   - **Complexité temporelle** : 
     - **Moyenne** : O(1) pour les opérations **get()**, **put()** et **remove()**.
     - **Pire cas** : O(n) lorsque de nombreuses clés ont le même hachage (en raison des collisions de hachage).
   - **Ordre** : Il ne garantit aucun ordre spécifique des clés ou des valeurs. Pour maintenir l'ordre, vous pouvez utiliser **LinkedHashMap**.

```java
import java.util.HashMap;

public class ExempleHashMap {
    public static void main(String[] args) {
        // Création d'une HashMap pour stocker le nom (clé) et l'âge (valeur)
        HashMap<String, Integer> personnes = new HashMap<>();

        // Ajout de paires clé-valeur dans la HashMap
        personnes.put("Alice", 30);
        personnes.put("Bob", 25);
        personnes.put("Charlie", 35);

        // Récupération d'une valeur en utilisant la clé
        int ageAlice = personnes.get("Alice");
        System.out.println("L'âge d'Alice est : " + ageAlice);

        // Vérifier si une clé existe dans la HashMap
        if (personnes.containsKey("Bob")) {
            System.out.println("Bob est présent dans la HashMap.");
        }

        // Supprimer une entrée de la HashMap
        personnes.remove("Charlie");

        // Afficher la HashMap complète
        System.out.println("Personnes dans la HashMap : " + personnes);

        // Parcourir la HashMap avec une boucle for-each
        for (String nom : personnes.keySet()) {
            System.out.println(nom + " : " + personnes.get(nom) + " ans");
        }
    }
}
```

### 3. **Opérations de base**

   - **put(K clé, V valeur)** : Ajoute une paire clé-valeur dans la carte.
     ```java
     map.put("clé1", "valeur1");
     ```
   - **get(Object clé)** : Récupère la valeur associée à la clé donnée.
     ```java
     String valeur = map.get("clé1");
     ```
   - **remove(Object clé)** : Supprime la paire clé-valeur associée à la clé donnée.
     ```java
     map.remove("clé1");
     ```
   - **containsKey(Object clé)** : Vérifie si une clé est présente dans la carte.
     ```java
     boolean contient = map.containsKey("clé1");
     ```
   - **containsValue(Object valeur)** : Vérifie si une valeur est présente dans la carte.
     ```java
     boolean contient = map.containsValue("valeur1");
     ```
   - **size()** : Retourne le nombre de paires clé-valeur.
     ```java
     int taille = map.size();
     ```
   - **isEmpty()** : Vérifie si la carte est vide.
     ```java
     boolean estVide = map.isEmpty();
     ```

### 4. **Opérations avancées**

   - **keySet()** : Retourne un ensemble des clés.
     ```java
     Set<K> clés = map.keySet();
     ```
   - **values()** : Retourne une collection des valeurs.
     ```java
     Collection<V> valeurs = map.values();
     ```
   - **entrySet()** : Retourne un ensemble des paires clé-valeur (entrées).
     ```java
     Set<Map.Entry<K, V>> entrées = map.entrySet();
     ```
   - **forEach()** : Itère sur chaque entrée avec une expression lambda.
     ```java
     map.forEach((clé, valeur) -> System.out.println(clé + ": " + valeur));
     ```
   - **putIfAbsent(K clé, V valeur)** : Ajoute une paire clé-valeur seulement si la clé n'est pas déjà présente.
     ```java
     map.putIfAbsent("clé2", "valeur2");
     ```
   - **replace(K clé, V ancienneValeur, V nouvelleValeur)** : Remplace la valeur seulement si l'ancienne valeur correspond à la valeur actuelle.
     ```java
     map.replace("clé1", "ancienneValeur", "nouvelleValeur");
     ```

### 5. **Itération**
   Vous pouvez itérer sur les clés, les valeurs ou les entrées dans un HashMap.

   - **Utiliser une boucle for-each pour keySet** :
     ```java
     for (String clé : map.keySet()) {
         System.out.println(clé);
     }
     ```
   - **Utiliser une boucle for-each pour values** :
     ```java
     for (String valeur : map.values()) {
         System.out.println(valeur);
     }
     ```
   - **Utiliser une boucle for-each pour entrySet** :
     ```java
     for (Map.Entry<String, String> entrée : map.entrySet()) {
         System.out.println(entrée.getKey() + ": " + entrée.getValue());
     }
     ```



### 7. **Méthodes importantes**
   - **clear()** : Supprime toutes les paires clé-valeur.
     ```java
     map.clear();
     ```
   - **clone()** : Crée une copie superficielle de la carte.
     ```java
     HashMap<String, String> mapClone = (HashMap<String, String>) map.clone();
   

