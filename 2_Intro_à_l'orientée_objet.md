***
* 📚 [Introduction_à_l’environnement_Java](Introduction_à_l’environnement_Java)


*** 

# Programmation orientée objet
La programmation orientée objet (POO) est un paradigme de programmation qui fait le lien avec la manière dont nous concevons le monde.

Le terme « orienté objet » signifie que l'on organise notre code en 1 ou plusieurs objets, qui peuvent communiquer entre eux.

## Les concepts de la programmation orientée objet
- Classes et objets
- Encapsulation
- Héritage
- Polymorphisme
- Abstraction

## Classes_et_objets

### Notion de Classe
Une classe est un ensemble de données et de fonctions regroupées dans une même entité.

Une classe est une description abstraite d'un objet. Les fonctions qui opèrent sur les données sont appelées des méthodes.
Une classe est une sorte de moule qui permet ensuite de créer autant d’instances qu’on veut.

Une classe c'est la description d'un objet. L'on peut voir l'objet comme une variable et la classe comme le type.

### Notion de constructeur
Un constructeur est une méthode qui permet de créer des instances d’une classe.

### Notion d’instance
Une instance est une occurrence d'une classe.

Instancier une classe consiste à créer un **objet** sur son modèle.

### Format d’écriture d’une classe
En général la syntaxe de déclaration d'une classe se divise en 3 parties :

#### 1 - Déclaration de la classe
```java
public class Etudiant{

}
```

#### 2 - Déclaration des attributs(ou propriétés de la classe)

```java
public class Etudiant{
    int numeroAdmission;
    String nomComplet;
    boolean actif;
}
```

#### 3 - Déclaration des constructeurs
Un constructeur est le nom donné à la méthode qui permet de créer une instance de classe (un objet appartenant à cette classe).
La méthode de type constructeur ne retourne rien et doit être publique.

```java
public class Etudiant{
    int numeroAdmission;
    String nomComplet;    // Vous pouvez les laisser vide
    boolean actif = true; // Vous pouvez leur assigner des valeurs par défaut
    
    public Etudiant (int numeroAdmission, String nomComplet, boolean actif) 
    {
        
    }
    public saluerEtudiant(){

    }
```

# this

En Java, this est un mot-clé réservé qui fait référence à l'instance actuelle de la classe dans laquelle il est utilisé.

```java
public class Etudiant{
    int numeroAdmission;
    String nomComplet;
    boolean actif = true;
    
    public Etudiant (int numeroAdmission, String prenom, String nomFamille, boolean actif) 
    {
        this.numeroAdmission = numeroAdmission;
        this.nomComplet = prenom + " " + nomFamille;
        this.actif = actif;
    }
    public saluerEtudiant(){
        System.out.println("Bonjour " + this.nomComplet);
    }
```

Voir ici une mauvaise utilisation
```java
public class Etudiant{
    int numeroAdmission;
    String nomComplet;
    boolean actif = true;
    
    public Etudiant (int numeroAdmission, String prenom, String nomFamille, boolean actif) 
    {
        numeroAdmission = numeroAdmission; // Cette ligne fait strictement rien et this.numeroAdmission reste vide. numeroAdmission disparaît dans le néant dès la fin de la méthode.
        
    }
    public afficheNumeroAdmission(){
        System.out.println(this.numeroAdmission); // Voyez comment je dois mettre le this pour pouvoir accéder à une variable à l'extérieur de la méthode.
    }
```
## new
L’opérateur new permet d’instancier une classe, c’est-à-dire de créer une instance de cette classe.

```java

public class Main{
    
    public static void main (String args[]) 
    {
        Etudiant maxime = new Etudiant(12345, "Maxime", "Fournier", true); //maxime est une instance de la classe Etudiant
        maxime.saluerEtudiant();
    }
}
```
## static

Un élément déclaré static appartient à une classe et non à ses instances. Les objets instanciés à partir d’une classe ne possèdent pas les éléments de cette classe qui ont été déclaré static. Un seul élément existe pour la classe et il est partagé par toutes les instances. Cela ne limite en aucune façon l’accessibilité mais conditionne le résultat obtenu lors des accès. Les primitives, les objets et les méthodes peuvent être déclaré static.
### Exemple
```java
public class Etudiant{
    int numeroAdmission;
    String nomComplet;
    boolean actif;
    
    public Etudiant (int numeroAdmission, String prenom, String nomFamille, boolean actif) 
    {
        this.numeroAdmission = numeroAdmission;
        this.nomComplet = prenom + " " + nom;
        this.actif = actif;
    }
    public void saluerEtudiant(){
        System.out.println("Bonjour " + this.nomComplet);
    }

    public static void saluer(){
        System.out.println("Bonjour");
    }
```
```java
public class Main{
    
    public static void main (String args[]) 
    {
        Etudiant maxime = new Etudiant(12345, "Maxime", "Fournier", true); //maxime est une instance de la classe Etudiant
        maxime.saluerEtudiant();
        maxime.saluer();//cause une erreur car c'est un objet
        Etudiant.saluer();//Fonctionne, car c'est un contexte static
    }
}
```
