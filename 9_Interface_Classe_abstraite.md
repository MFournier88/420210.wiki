
## 🧩 **Classe abstraite**
Une **classe abstraite** est une classe qui **ne peut pas être instanciée** (tu ne peux pas créer un objet directement à partir d’elle). Elle peut contenir :
- des **méthodes abstraites** (sans corps, à implémenter dans les sous-classes),
- **et/ou des méthodes concrètes** (avec une implémentation),
- des **attributs**,
- des **constructeurs**.

### ➕ Exemple :
```java
abstract class Animal {
    String nom;

    // Méthode abstraite
    abstract void crier();

    // Méthode concrète
    void dormir() {
        System.out.println("Zzz...");
    }
}

class Chien extends Animal {

    //Je dois redéfinir crier, car elle est abstraite dans le parent
    void crier() {
        System.out.println("Wouf !");
    }

    //Je pourrais redéfinir dormir, mais je ne le fais pas

    /*
     J'implémente une nouvelle méthode.
    Cette méthode n'est pas dans animal, parce qu'elle n'est pas commune aux animaux. Pensez à un serpent...
    */
    void donneLaPatte(){
        System.out.println("Wouf !");
    }

}
```

Tu ne peux pas faire `new Animal()`, mais tu peux faire `new Chien()`.

---

## 🧷 **Interface**
Une **interface** est un **contrat**, tu peux avoir :
- des **méthodes par défaut** (`default`) avec un corps,
- des **méthodes statiques**,
- et même des **méthodes privées**.

> ⚠️ Une interface **ne contient pas d’attributs d’instance** normaux (juste des constantes `public static final` par défaut).

### ➕ Exemple :
```java
interface Criable {
    void crier();
    default void balbla(){
        System.out.println("blabla");
    }
}

class Chat implements Criable {
    public void crier() {
        System.out.println("Miaou !");
    }
    public void ronronner(){
        System.out.println("RrrRRrrrr");
    }
}

class Voiture implements Criable{
    public void crier() {
        System.out.println("Pout Pout");
    }

}

public class test{
    public static void main(String[] args) {
        Criable[] liste = {
            new Chat(),
            new Voiture()
        };

        liste[0].crier();
    }
}
```

---

## 🆚 **Différences principales**

| Caractéristique            | Classe Abstraite         | Interface                         |
|---------------------------|--------------------------|------------------------------------|
| Héritage multiple         | ❌ Une seule classe       | ✅ Plusieurs interfaces            |
| Attributs                 | ✅ Oui                    | ⚠️ Constantes uniquement (`static final`) |
| Constructeurs             | ✅ Oui                    | ❌ Non                             |
| Méthodes concrètes        | ✅ Oui                    | ✅ Depuis Java 8 (`default`)       |
| Méthodes abstraites       | ✅ Oui                    | ✅ oui 
| Utilisation               | Relation d’**héritage**  | Relation d’**implémentation**     |

---

## 🧠 Quand utiliser quoi ?
- 🔧 **Interface** : si tu veux **définir un contrat** que plusieurs classes (souvent sans lien entre elles) doivent respecter.
- 🧱 **Classe abstraite** : si tu veux **partager du code commun** entre plusieurs classes proches (ex : une hiérarchie d’animaux, de véhicules...). Assure-toi de ne pas vouloir instancié la classe abstraite, sinon c'est de l'héritage simple que tu dois faire.

### Problème nécessitant des intefaces:

![alt text](annexe/RG3inteface.png)
```java
public static void main(String[] args) {
    
    Prof maxime = new Prof("Maxime");

    Tuteur tuteur1 = new Tuteur("Léa");
    Tuteur tuteur2 = new Tuteur("Julien");
    Tuteur tuteur3 = new Tuteur("Sophie");
    
    EtudiantInformatique etudiant1 = new EtudiantInformatique("Lucas");
    EtudiantInformatique etudiant2 = new EtudiantInformatique("Emma");
    EtudiantInformatique etudiant3 = new EtudiantInformatique("Hugo");
    EtudiantInformatique etudiant4 = new EtudiantInformatique("Chloé");
    EtudiantInformatique etudiant5 = new EtudiantInformatique("Nathan");
    EtudiantInformatique etudiant6 = new EtudiantInformatique("Jade");
    EtudiantInformatique etudiant7 = new EtudiantInformatique("Noah");
    EtudiantInformatique etudiant8 = new EtudiantInformatique("Inès");
    
    
    Personne[] tous = {
        maxime,
        tuteur1,
        tuteur2,
        tuteur3,
        etudiant1,
        etudiant2,
        etudiant3,
        etudiant4,
        etudiant5,
        etudiant6,
        etudiant7,
        etudiant8,
    };
    Employer[] listeEmployer = {
        maxime,
        tuteur1,
        tuteur2,
        tuteur3
    };
    
    
    Etudiant[] listeEtudiant = {
        etudiant1,
        etudiant2,
        etudiant3,
        etudiant4,
        etudiant5,
        etudiant6,
        etudiant7,
        etudiant8,
        tuteur1,
        tuteur2,
        tuteur3
    };
    for(Personne personne : tous){
        personne.afficheInfo();
    }

    System.out.println("---------------------------");
    for(Employer employe : listeEmployer){
        employe.showImplementation();
    }
    System.out.println("---------------------------");
    for(Etudiant etudiant : listeEtudiant){
        etudiant.showImplementation();
    }
    System.out.println("---------------------------");        
    
    for(Employer employe : listeEmployer){
        employe.paie();
    }
    
    System.out.println("---------------------------");

    for(Personne personne : tous){
        personne.afficheInfo();
    }      
}

```
### Problème nécessitant une classe abstraite

```java
package solution_exo.serie3;

import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;

public class Exo6 {
    public static void main(String[] args) {
        ArrayList<Forme> liste = new ArrayList<>();
        liste.add(new Cercle(new HashMap<Dimensions, Double>() {{ put(Dimensions.RAYON, 4.5);}}));
        liste.add(new Triangle(new HashMap<Dimensions, Double>() {{ put(Dimensions.BASE, 4.0);put(Dimensions.HAUTEUR, 5.0);}}));
        liste.add(new Rectangle(new HashMap<Dimensions, Double>() {{ put(Dimensions.BASE, 4.0);put(Dimensions.HAUTEUR, 5.0);}}));
        liste.add(new Cercle(new HashMap<Dimensions, Double>() {{ put(Dimensions.RAYON, 8.0);}}));

        afficherAire(liste);
        // Je les trie pour le plaisir et en exemple pour les gens qui vont lire mon code
        System.out.println();

        Collections.sort(liste, (forme1, forme2) -> Double.compare(forme1.getArea(), forme2.getArea()));
        
        afficherAire(liste);
    }
    public static void afficherAire(ArrayList<Forme> liste){
        for( Forme forme : liste){
            System.out.println(forme.getArea());
        }
    }
}


enum Dimensions {
    BASE,
    HAUTEUR,
    RAYON
}
class Forme {

    HashMap<Dimensions, Double> dimensions = new HashMap<>();


    public HashMap<Dimensions, Double> getDimensions() {
        return dimensions;
    }

    public void setDimensions(HashMap<Dimensions, Double> dimensions) {
        this.setDimensions(dimensions);
    }

    public Forme(HashMap<Dimensions, Double> dimensions) {
        this.dimensions = dimensions;
    }

    public double getArea(){
        return 0;
    };
}

class Triangle extends Forme{
    public Triangle(HashMap<Dimensions, Double> dimensions){
        super(dimensions);
    }

    @Override
    public double getArea(){
        return (getDimensions().get(Dimensions.BASE) * getDimensions().get(Dimensions.HAUTEUR)) / 2;
    }
}

class Rectangle extends Forme{
    public Rectangle(HashMap<Dimensions, Double> dimensions){
        super(dimensions);
    }

    @Override
    public double getArea(){
        return getDimensions().get(Dimensions.BASE) * getDimensions().get(Dimensions.HAUTEUR);
    }
}

class Cercle extends Forme{
    public Cercle(HashMap<Dimensions, Double> dimensions){
        super(dimensions);
    }

    @Override
    public double getArea(){
        return Math.PI * Math.pow(getDimensions().get(Dimensions.RAYON),2);
    }
}


```
---

# UML
```
On stipule <<abstract>> ou <<interface>> en haut du nom de la classe comme pour les énumérations.
```

Les méthodes abstraites doivent être en italique ou avoir `<abstract>` devant.