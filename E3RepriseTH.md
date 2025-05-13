## Partie Théorique (50%)


### Question 1 (7 pts)

<u>Choisissez l'un des noms suivants pour chaque INCONNU:</u>

addLast  addFirst   printForward  getElementFromStart trier   toArray echange


INCONNU_1:_________    INCONNU_2: _________   INCONNU_3: _________   INCONNU_4: _________  

Donnez un nom à l'INCONNU_5, il ne se trouve pas dans la liste : _______
```java
class Node {
    int data;
    Node prev;
    Node next;

    Node(int data) {
        this.data = data;
    }
}
// Classe de la liste doublement chaînée
class DoublyLinkedList {
    private Node head;
    private Node tail;
    private int size = 0;


    public void INCONNU_1(int value) {
        Node newNode = new Node(value);
        if (head == null) {
            head = tail = newNode;
        } else {
            head.prev = newNode;
            newNode.next = head;
            head = newNode;
        }
        size++;
    }
    public Node INCONNU_2(int index){
        Node cur = this.head;
        for(int i = 0 ; i < index ; i++){
            cur = cur.next;
        }
        return cur;
    }
   

    // Obtenir la taille
    public int size() {
        return size;
    }

    public void INCONNU_3(Node n1, Node n2){
        Node current = head;
        System.out.print("Liste → ");
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
        System.out.println();
    }

    public void INCONNU_4(int value) {
        Node newNode = new Node(value);
        if (tail == null) {
            head = tail = newNode;
        } else {
            tail.next = newNode;
            newNode.prev = tail;
            tail = newNode;
        }
        size++;
    }

    public void INCONNU_5(){
        Node cur = head;
        Node min = head;
        Node test;
        while(cur != null){
            
            min = cur;
            test = min.next;
            while(test != null){
                if(test.data < min.data){
                    min = test;
                }
                test = test.next;
            }
            if(min != cur){
                this.echange(min, cur);
            }
            if(min != null){
                cur = min.next;
            }
           
        }
    }

    
}


```

### Question 2 (5 pts)
<u>Quel est <strong>EXACTEMENT<strong> la sortie de ce programme (Il n'y a pas d'erreur) :</u>

```java
public class Exo9 {

    public static void main(String[] args) {
       
        Etudiant etudiant = new Etudiant("Marie", 22, "15 rue de la Paix", "Informatique", "E123");
        Professeur professeur = new Professeur("Mr. Dupont", 45, "12 avenue des Champs", "Mathématiques", 2500.00);
    
        Personne[] personnes = {
            etudiant,
            professeur
        };
        

        personnes[0].seDecrire();
    }
}
abstract class Personne{
    protected String nom;
    protected int age;
    protected String adresse;

    public Personne(String nom, int age, String adresse){
        this.nom = nom;
        this.age = age;
        this.adresse = adresse;
    }

    public void seDecrire(){
        System.out.println("Étudier, c'est la recette du succès.");
    }

    public void sePresenter(){
        System.out.println("Je suis " + this.nom);
    }
}
class Etudiant extends Personne{
    protected String filiere;
    protected String numEtudiant;

    public Etudiant(String nom, int age, String adresse, String filiere, String numEtudiant){
        super(nom, age, adresse);
        this.filiere = filiere;
        this.numEtudiant = numEtudiant;

    }

    public void etudier(){
        System.out.printf("L'étudiant %s étudie %s\n",this.nom, this.filiere);
    }
    @Override
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("Je suis en filière %s\n", this.filiere);
    }
}
class Professeur extends Personne{
    protected String matiere;
    protected double salaire;

    public Professeur(String nom, int age, String adresse, String matiere, double salaire){
        super(nom, age, adresse);
        this.matiere = matiere;
        this.salaire = salaire;
    }
    public void enseigner(){
        System.out.printf("L'enseignant %s enseigne %s\n",this.nom, this.matiere);
    }
    @Override
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("J'enseigne la matière %s", this.matiere;
    }
}
```

Réponse :

________________________________________________________________

________________________________________________________________

________________________________________________________________

________________________________________________________________


### Question 3 (6 pts)

<u>Mets toutes les bonnes réponses parmi ces choix :</u>
```
Classe, Classe abstraite, Interface, aucune de ces réponses, toutes ces réponses 
```

Je ne peux pas être plusieurs "Parent" pour le même enfant : _________

Je peux avoir des attributs et des constructeurs : _________

Je peux être instancié : _________

Je ne peux pas contenir de méthode abstraite : _________

J'utilise le mot-clé "implements" pour être utilisé : _________

Je peux "extends" une autre entité : _________

### Question 4 (12 pts)

<u>Identifie les erreurs dans ce code et explique la solution. Il y a exactement 8 erreurs, mais vous devez en identifier 6 pour avoir 12 pts.</u>


```java
//----Pas d'erreur ici tu ne peux pas le modifier----------------------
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

        System.out.println();

        Collections.sort(liste, (forme1, forme2) -> Double.compare(forme1.getArea(), forme2.getArea()));
        
        afficherAire(liste);
    }
    public static void afficherAire(ArrayList<Forme> liste){
        for( Forme forme : liste){
            System.out.println(forme.getArea());
        }
    }
    //----------------------------------------
}


class Forme { 

    dimensions = new HashMap<>();


    public HashMap<Dimensions, Double> getDimensions() {
        return dimensions;
    }

    public void setDimensions(HashMap<Dimensions, Double> dimensions) {
        this.dimension = dimensions;
    }

    public Forme(HashMap<Dimensions, Double> dimensions) {
        this.setDimensions(dimensions);
    }

    abstract double getArea();
}

class Triangle { 

    @Override
    public double getArea(){
        return (getDimensions().get(Dimensions.BASE) * getDimensions().get(Dimensions.HAUTEUR)) / 2;
    }
}



class Rectangle extends Form{ 
    public Rectangle(HashMap<Dimensions, Double> dimensions){
        super(dimensions);
    }

    @Override
    public double getArea(){
        return getDimensions().get(Dimensions.BASE) * getDimensions().get(Dimensions.HAUTEUR);
    }
}
```

________________________________________________________________

________________________________________________________________

________________________________________________________________

________________________________________________________________


## Fait la représentation graphique de ce code (15 pts)

```java
abstract class Article{
    String nom;
    float prix;
    boolean enStock;
    public Article(String nom, float prix, boolean enStock){
        this.nom = nom;
        this.prix = prix;
        this.enStock = enStock;
    }

    abstract void imprimerEtiquette();

    public void imprimerEtiquette(float rabais){

    }

    public float calculPrixEnGroupe(int nb){
        return prix * nb;
    }
    public float calculPrixEnGroupe(int nb, float rabaisDeGroupe){
        return prix * nb * (1- rabaisDeGroupe);
    }
}

class Jeu extends Article{
    public Jeu(String nom, float prix, boolean enStock){
        super(nom, prix, enStock);
    }
    public void imprimerEtiquette() {
        System.out.println("Jeu: " + nom + ", Prix: " + prix + "€" + (enStock ? " (En stock)" : " (Rupture)"));
    }

    public void imprimerEtiquette(float rabais) {
        float prixAvecRabais = prix * (1 - rabais);
        System.out.println("Jeu: " + nom + ", Prix après rabais: " + prixAvecRabais + "€" + (enStock ? " (En stock)" : " (Rupture)"));
    }


    public float calculGroupe(int nb, float rabaisDeGroupe, float rabaisPromotionnel){
        return prix * nb * (1 - rabaisDeGroupe) * (1 - rabaisPromotionnel);
    }
}
```


## Indique ici quelles méthodes sont des surcharges et quelles méthodes sont des redéfinitions.

 J'ai retiré les annotations! Indiquez le nom de la classe devant la méthode.


Indice :  Il y a trop de lignes

---

| Méthode dans `Jeu`                                                                 | Méthode dans `Article`                                               | Redéfinition (Override) | Surcharge (Overload) |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------|------------------------|
| &nbsp;                                               |                          |                  |                |
| &nbsp;                                        |        |               |          |
| &nbsp;   | |           |             |
| &nbsp;   | |           |             |
| &nbsp;   | |           |             |
| &nbsp;   | |           |             |



# Partie pratique

# Q1 (40 pts)

Faites l'exo 7

ATTENTION : Je vais ajouter des petites surprises à l'examen pour que ce ne soit pas du copier-collé. Lisez bien les questions!

# Q2 (10 pts)

Ajouter une méthode pour ajouter un noeud après un autre noeud passée en paramètre.

```java
class Node {
    int data;
    Node prev;
    Node next;

    Node(int data) {
        this.data = data;
    }
}
// Classe de la liste doublement chaînée
public class DoublyLinkedList {
    private Node head;
    private Node tail;
    private int size = 0;

    // Ajouter à la fin
    public void addLast(int value) {
        Node newNode = new Node(value);
        if (tail == null) {
            head = tail = newNode;
        } else {
            tail.next = newNode;
            newNode.prev = tail;
            tail = newNode;
        }
        size++;
    }

    // Ajouter au début
    public void addFirst(int value) {
        Node newNode = new Node(value);
        if (head == null) {
            head = tail = newNode;
        } else {
            head.prev = newNode;
            newNode.next = head;
            head = newNode;
        }
        size++;
    }

   

    // Affichage de la liste (vers l'avant)
    public void printForward() {
        Node current = head;
        System.out.print("Liste → ");
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
        System.out.println();
    }

    // Affichage de la liste (vers l'arrière)
    public void printBackward() {
        Node current = tail;
        System.out.print("Liste (revers) ← ");
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.prev;
        }
        System.out.println();
    }

    // Obtenir la taille
    public int size() {
        return size;
    }

    public Node getElementFromStart(int index){
        if(index < 0 || index > this.size){
            System.out.println("Erreur");
            return null;
        }
        Node cur = this.head;
        for(int i = 0 ; i < index ; i++){
            cur = cur.next;
        }
        return cur;
    }



    //Remplisser cette méthode
    public void addAfter(Node nouveau, Node vieux){
       
    }
    // Test de la liste
    public static void main(String[] args) {
        DoublyLinkedList list = new DoublyLinkedList();

        list.addLast(10);
        list.addLast(20);
        list.addFirst(5);
        list.printForward();    // Liste → 5 10 20
        list.printBackward();   // Liste (revers) ← 20 10 5


        list.addAfter(new Node(88),list.getElementFromStart(1));
        list.printForward();    // Liste → 5 10 88 20
        list.printBackward();   // Liste (revers) ← 20 88 10 5


        list.addAfter(new Node(8),list.getElementFromStart(3));
        list.printForward();    // Liste → 5 10 88 20 8
        list.printBackward();    // Liste (revers) ← 8 20 88 10 5


        System.out.println("Taille: " + list.size()); // Taille: 5
    }
}

```
