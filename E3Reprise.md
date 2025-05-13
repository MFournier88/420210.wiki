# Examen 3

# Partie pratique (57 pts)

Créez un projet Maven avec 2 packages nommés: question1 et question2.

# Q1 (47 pts)

![alt text](annexe/basic/image.png)

Info : Si vous devez "extends" et "implement" pour la même classe, il faut faire le extends en premier.

1. Commencez par faire les interfaces.
    - showImplementation() : 
        - Dans l'interface Employer : affiche -> Je suis un employé

        - Dans l'interface Etudiant : affiche -> Je suis un etudiant

        - En cas de conflit, affiche -> Je suis un employé et un étudiant.

2. Faites la classe abstraite Personne.
    - le nom n'a pas de valeur par défaut
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.

3. Faites la classe prof.
    
    - La banque est initialisée à 0
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode paie ajoute 2000$ à la banque
    - la méthode afficheInfo() affiche -> "Je suis le professeur " + this.getNom() + " : Banque -> " + this.banque


4. Faites la classe Tuteur.
    
    - La banque est initialisée à 0
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode paie ajoute 200$ à la banque
    - la méthode afficheInfo() affiche -> "Je suis " + this.getNom() + "(Étudiant) : Banque -> " + this.banque
    - La méthode presence retourne vrai 90% du temps

5. Faites la classe EtudiantInformatique.

    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode afficheInfo() -> Je suis " + this.getNom() + "(Étudiant)"
    - La méthode presence retourne vrai 60% du temps

6. Pour 7 points, triez le tableau tous selon l'ordre alphabétique inversé à l'endroit indiqué.   
    - Indice : Vous pouvez utiliser beaucoup de méthodes, mais en classe nous en avons vues 2 qui sont rapides:
        - Utiliser les streams et au lieu de filtrer vous utiliser sorted avec une méthode lambda **() -> ....**
        - Utiliser la librairie Arrays comme dans un exemple dans la section sur le Polymorphisme

## Exemple d'utilisation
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



    //-----trier ici-----
    
    //-------------------


    for(Personne personne : tous){
        personne.afficheInfo();
    }      
}
```
### Sortie attendue
```
Je suis le professeur Maxime : Banque -> 0
Je suis Léa(Étudiant) : Banque -> 0
Je suis Julien(Étudiant) : Banque -> 0
Je suis Sophie(Étudiant) : Banque -> 0
Je suis Lucas(Étudiant)
Je suis Emma(Étudiant)
Je suis Hugo(Étudiant)
Je suis Chloé(Étudiant)
Je suis Nathan(Étudiant)
Je suis Jade(Étudiant)
Je suis Noah(Étudiant)
Je suis Inès(Étudiant)
---------------------------
Je suis un employé
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
---------------------------
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un étudiant
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
---------------------------
---------------------------
Je suis Sophie(Étudiant) : Banque -> 200
Je suis Noah(Étudiant)
Je suis Nathan(Étudiant)
Je suis le professeur Maxime : Banque -> 2000
Je suis Léa(Étudiant) : Banque -> 200
Je suis Julien(Étudiant) : Banque -> 200
Je suis Jade(Étudiant)
Je suis Inès(Étudiant)
Je suis Hugo(Étudiant)
Je suis Emma(Étudiant)
Je suis Chloé(Étudiant)
Je suis Lucas(Étudiant)
```


# Q2 (10 pts)

Faites une méthode pour retirer un noeud passé en paramètre.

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
    public void remove(Node noeud){
        
        
    }
    // Test de la liste
    public static void main(String[] args) {
        DoublyLinkedList list = new DoublyLinkedList();

        list.addLast(10);
        list.addLast(20);
        list.addFirst(5);
        list.addFirst(50);
        list.addFirst(13);
        list.printForward();    // Liste → 13 50 5 10 20
        list.printBackward();   // Liste (revers) ← 20 10 5 50 13


        list.remove(list.getElementFromStart(1));
        list.printForward();    // Liste → 13 5 10 20
        list.printBackward();   // Liste (revers) ← 20 10 5 13


        list.remove(list.getElementFromStart(0));
        list.printForward();    // Liste → 5 10 20
        list.printBackward();    // Liste (revers) ← 20 10 5


        System.out.println("Taille: " + list.size()); // Taille: 3
    }
}

```
