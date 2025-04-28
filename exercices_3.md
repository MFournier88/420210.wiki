# Exo_1

Faites le diagramme de classe de l'exo 4 de la série 2.

```java
class Livre{
    //Attributs
    private String titre;
    private String auteur;
    private double prix;
    private boolean disponible;
    
    
    //Setter & Getter
    public String getTitre() {
        return titre;
    }
    public void setTitre(String titre) {
        this.titre = titre;
    }
    public String getAuteur() {
        return auteur;
    }
    public void setAuteur(String auteur) {
        this.auteur = auteur;
    }
    public double getPrix() {
        return prix;
    }
    public void setPrix(double prix) {
        this.prix = prix;
    }
    public boolean isDisponible() {
        return disponible;
    }
    public void setDisponible(boolean disponible) {
        this.disponible = disponible;
    }


    //Constructeur
    public Livre(String titre, String auteur, double prix, boolean disponible) {
        this.setTitre(titre);
        this.setAuteur(auteur);
        this.setPrix(prix);
        this.setDisponible(disponible);
    }
    
    //Méthodes
    public void afficherDetails(){
        System.out.printf("%-40s%-25s%10.2f$            %s\n",this.titre, this.auteur,this.prix,this.disponible ? "Disponible" : "Déjà loué");
    }

    public void emprunter(){
        if(this.disponible){
            this.disponible = false;
        }
        else{
            System.out.println("Le livre n'est pas disponible");
        }
    }

    public void retourner(){
        this.disponible = true;
    }
   
    
}
```

# Exo_2

Faites le diagramme de classe de l'exo 5 de la série 2.

```java
class Etudiant{
    //Attributs
    private String nom;
    private int age;
    private double moyenne;

    //Setter & Getter
    public String getNom() {
        return nom;
    }
    public void setNom(String nom) {
        this.nom = nom;
    }
    public int getAge() {
        return age;
    }
    public void setAge(int age) {
        this.age = age;
    }
    public double getMoyenne() {
        return moyenne;
    }
    public void setMoyenne(double moyenne) {
        this.moyenne = moyenne;
    }
    
    
    //Constructeur
    public Etudiant(String nom, int age, double moyenne) {
        this.setNom(nom);
        this.setAge(age);
        this.setMoyenne(moyenne);
    }
    
    
    //Méthodes
    public boolean estAdmis(){
        return this.moyenne >= 10 ? true : false;
    }

    public void afficherResultat(){
        
        System.out.println(this.getNom() + (this.estAdmis() ? " est " : " n'est pas ") + "admis");

    }
}
```

# Exo_3

Faites le diagramme de classe des exos 8,9 et 10 de la série 2.

```java
class Groupe{
    private String nomCours;
    private ArrayList<Etudiant> etudiants;

    public Groupe(String nomCours, ArrayList<Etudiant> etudiants ){
        this.nomCours = nomCours;
        this.etudiants = etudiants;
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
        // Collections.sort(this.etudiants, (etudiant1,etudiant2) -> etudiant1.nomComplet.compareTo(etudiant2.nomComplet));

        Collections.sort(this.etudiants, (etudiant1,etudiant2) -> compare(etudiant1, etudiant2));
        // Collections.sort(this.etudiants, (etudiant1,etudiant2) -> -1 * Byte.compare(etudiant1.noteFinale(),etudiant2.noteFinale()));
    }
    public int compare(Etudiant etudiant1, Etudiant etudiant2){
        int result = -1 * Byte.compare(etudiant1.noteFinale(),etudiant2.noteFinale());
        if(result == 0){
            result = etudiant1.getNomComplet().compareTo(etudiant2.getNomComplet());
        }
        return result;
    }
}


class Etudiant{
    private int da;
    private String nomComplet;
    private String courriel;
    private Evaluation[] evaluations = {
        new Evaluation("Examen 1", 0.2f),
        new Evaluation("Examen 2", 0.3f),
        new Evaluation("Examen Final", 0.5f),
    };
    
    public int getDa() {
        return da;
    }
    public void setDa(int da) {
        this.da = da;
    }
    public String getNomComplet() {
        return nomComplet;
    }
    public void setNomComplet(String nomComplet) {
        this.nomComplet = nomComplet;
    }
    public String getCourriel() {
        return courriel;
    }
    public void setCourriel(String courriel) {
        this.courriel = courriel;
    }
    public Evaluation getEvaluation(int index){
        return this.evaluations[index];
    }
    public int getNbEvaluation(){
        return this.evaluations.length;
    }
    public Etudiant(int da, String nomComplet){
        this.da = da;
        this.nomComplet = nomComplet;
    }
    public byte noteFinale(){
        byte note = 0;
        for(int i = 0; i < evaluations.length ; i++){
            note += this.evaluations[i].notePonderee();
        }
        return note;
    }
    public void afficheResultat(){
        String msg = this.da + " " + this.nomComplet + " ".repeat(10 - this.nomComplet.length());
        for(int i = 0 ; i < this.evaluations.length ; i++){
            String note = String.format("%d",this.evaluations[i].notePonderee());
            msg +=  note + (note.length() < 2 ? "  " : " "); 
        }
        msg += "| " + this.noteFinale();
        System.out.println(msg);

    }
}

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

# Exo_4
Faites le diagramme de classe de l'exo 33 de la série 2.


```java

public class Main {
    public static void main(String[] args) {
        // Création d'un vendeur en magasin
        Vendeur vendeur = new Vendeur("Jean Dupont", 1500, 0.05, 10000);
    
        System.out.println(vendeur);
    
        // Création d'un vendeur en ligne
        VendeurEnLigne vendeurEnLigne = new VendeurEnLigne("Marie Dubois", 1200, 0.008, 50000, 1500);
    
    
        System.out.println(vendeurEnLigne);
    }
}
class Vendeur{
    protected String nom;
    protected double salaireDeBase;
    protected double tauxCommission;
    protected double montantTotalDesVentes;

    public Vendeur(String nom, double salaireDeBase, double tauxCommission, double montantTotalDesVentes){
        this.nom = nom;
        this.salaireDeBase = salaireDeBase;
        this.tauxCommission = tauxCommission;
        this.montantTotalDesVentes = montantTotalDesVentes;
    }

    @Override
    public String toString(){
        String msg = "Nom : " + this.nom + "\n" + 
                     "Salaire de base : " + String.format("%.2f",this.salaireDeBase) + " €\n" +
                     "Total des commissions: " + String.format("%.2f",(this.montantTotalDesVentes * this.tauxCommission)) + " €\n" +
                     "Salaire total: " + String.format("%.2f",(this.montantTotalDesVentes * this.tauxCommission + this.salaireDeBase)) + " €\n";
        return msg;
    }
}


class VendeurEnLigne extends Vendeur{
    private int nbClics;
    public VendeurEnLigne(String nom, double salaireDeBase, double tauxCommission, double montantTotalDesVentes, int nbClics){
        super(nom, salaireDeBase, tauxCommission, montantTotalDesVentes);
        this.nbClics = nbClics;
    
    }

    @Override
    public String toString(){
        String msg = "Nom : " + this.nom + "\n" + 
                     "Salaire de base : " + String.format("%.2f",this.salaireDeBase) + " €\n" +
                     "Total des commissions: " + String.format("%.2f",(this.montantTotalDesVentes * this.tauxCommission + this.nbClics * 0.5)) + " €\n" +
                     "Salaire total: " + String.format("%.2f",(this.montantTotalDesVentes * this.tauxCommission + this.nbClics * 0.5 + this.salaireDeBase)) + " €\n";
        return msg;
    }
}
```


# Exo 5

Faites 4 méthodes **additionner** qui acceptent respectivement 2 double, 2 int, 1 double et un int (dans les 2 sens) et dans chaque méthode introduisez une erreur différente dans l'addition (Ex: a + b + 5). Ensuite visualisez l'exécution à l'aide de l'outil de déboggage.

# Exo 6
![alt text](annexe/RGForme.png)


# Exo 7
!! ATTENTION !! cet exercice n'est pas optimisé, mais nous verrons sous peu comment le rendre beaucoup plus efficace.

```java
public class Exo7 {
    static final int NUM_FOOD = 100;
    static final int NUM_PLAYER = 4;
    static final int NUM_BOSS = 4;
    static final int OBJECT_WIDTH = 15;
    static final int NB_OBJ_PER_LINE = 10;
    public static void main(String[] args) throws InterruptedException {
        
        Random rand = new Random(213);
        ArrayList<Objet> game = new ArrayList<>(1000);
        for(int i = 0; i < NUM_FOOD; i++){
            game.add(new Food(rand.nextInt(1000) + 1));
        }
        for(int i = NUM_FOOD; i < NUM_FOOD + NUM_PLAYER; i++){
            game.add(new Player(rand.nextInt(10000) + 1001, String.valueOf(i - NUM_FOOD)));
        }
        for(int i = NUM_FOOD + NUM_PLAYER; i < NUM_FOOD + NUM_PLAYER + NUM_BOSS; i++){
            game.add(new Boss(rand.nextInt(10000) + 10001));
        }

        Collections.shuffle(game,rand);

        
        afficheListe(game);

        

        Thread.sleep(1000);

        while(game.size() > 0){
            if(turn(game, rand)){
                break;
            }
           
        }

    }

    static void afficheListe( ArrayList<Objet> game){
        System.out.print("\033[H\033[2J"); 
        int index = 0;

        for(Objet obj : game){
            if(index % NB_OBJ_PER_LINE == 0){
                System.out.println();
            }
            System.out.printf("%-" + OBJECT_WIDTH + "s", obj);
            index++;
        }
        if(game.size() == 1){
            System.out.println();
            return;
        }
        //Moving the cursor back to the beginning of the game
    
        System.out.print("\033[" + (game.size() / NB_OBJ_PER_LINE - (game.size() % NB_OBJ_PER_LINE == 0 ? 1 : 0)) + "A"); // Moves cursor up one line)
        
        System.out.print("\r"); // Place it at the beginning
    }
    static boolean turn(ArrayList<Objet> game, Random rand) throws InterruptedException{
        

        int nbRemoved = 0;

        
        boolean hasActed = false;

        int total = game.size();
        for(int i = 0; i + nbRemoved < total - 1; i++){
            if((i + nbRemoved) % NB_OBJ_PER_LINE == 0 && i != 0 ){
                System.out.print("\033[B\r"); // Moves cursor down one line
            }
            game.get(i).action(game.get(i+1));
            if(game.get(i).getXp() == 0){
                game.remove(i);
                nbRemoved++;
                Thread.sleep(1000);

                System.out.printf("%" + OBJECT_WIDTH + "s", "");
                i--;
                hasActed = true;
                Thread.sleep(1000);
            }
            else if(game.get(i+1).getXp() == 0){
                game.remove(i + 1);
                nbRemoved++;
                Thread.sleep(1000);
                System.out.print(game.get(i));
                if((i + nbRemoved) % NB_OBJ_PER_LINE == 0 && i != 0 ){
                    System.out.print("\033[B\r"); // Moves cursor down one line
                    System.out.printf("%" + OBJECT_WIDTH + "s", "");
                    
                }
                else{
                    
                    System.out.printf("%" + OBJECT_WIDTH + "s", "");

                }
                hasActed = true;
                Thread.sleep(1000);

            }
            else{
                System.out.print("\033[" + OBJECT_WIDTH + "C"); // Moves cursor to the right
            }

        }
        if(total % NB_OBJ_PER_LINE == 0 || (total - 1) % NB_OBJ_PER_LINE == 0 || total < NB_OBJ_PER_LINE){
            System.out.print("\033[B\r");
        }
        if(!hasActed){
            boolean hasPlayer = false;
            for(int i = 0; i < game.size(); i++){
                if(game.get(i) instanceof Player){
                    hasPlayer = true;
                    break;
                }
            }
            if(!hasPlayer || game.size() == 1){
                return true;
            }
            else{
                Collections.shuffle(game,rand);
                
                
            }
        }

        System.out.println("\033[" + OBJECT_WIDTH + "C" + "\n-----------------------------------");
        afficheListe(game);
        
        

        return false;
    }
}
```
![alt text](annexe/RGExo7.png)

power() : si l'objet est HOSTILE, son "power" est 1000 fois plus petit que son xp, sinon il est de 0.

shouldRemove() : retourne vrai si l'xp est égale à 0

toString : revoie :

- Pour la classe : Food  ->   *l'xp*
- Pour la classe : Player -> P(*Le nom*)[*le power*,*l'xp*]
- Pour la classe : Boss ->  B[*le power*,*l'xp*]

takeXp : 

- Pour la classe : Boss -> met l'xp de l'objet en paramètre à 0
- Pour la classe : Player -> vole l'xp de l'objet en paramètre
- Pour la classe : Food -> Ne fais rien

action (Seul la classe Player doit redéfinir action, les autres doivent la laisser vide):
- Pour Player:
    - si l'objet passé en paramètre est hostile:
        - Vérifie qui à le plus de power
        - Celui qui en a le plus prend l'xp de l'autre

    - Si l'objet en paramètre est pacific, prend son xp.

# Exo 8

Vous avez cet array de 30 articles. Vous devez créer la classe Article qui vous permettra de stocker cet array. Vous devez ensuite créer la classe Utils qui servira à produire la sortie attendue. Fiez-vous à la représentation graphique et à la sortie attendue pour résoudre ce problème.


### Données
```java
public static void main(String[] args) {
    // Array to store 30 articles
    Article[] articles = new Article[30];
    
    // Adding 30 different articles with categories, prices, names, and descriptions
    articles[0]  = new Article(Categorie.JEU, 25.99, "Super Mario", "A fun adventure game for all ages");
    articles[1]  = new Article(Categorie.JEU, 59.99, "FIFA 23", "Football simulation game");
    articles[2]  = new Article(Categorie.NOURRITURE, 1.99, "Pomme", "Fresh red apples");
    articles[3]  = new Article(Categorie.NOURRITURE, 2.99, "Pain", "Freshly baked whole grain bread");
    articles[4]  = new Article(Categorie.LINGE, 12.99, "T-shirt", "Cotton t-shirt with a cool print");
    articles[5]  = new Article(Categorie.LINGE, 39.99, "Jeans", "Blue jeans with a slim fit");
    articles[6]  = new Article(Categorie.ELECTROMENAGER, 299.99, "Aspirateur", "Powerful vacuum cleaner");
    articles[7]  = new Article(Categorie.ELECTROMENAGER, 499.99, "Mixeur", "High-performance blender for smoothies");
    articles[8]  = new Article(Categorie.JEU, 19.99, "Zelda", "The Legend of Zelda: Breath of the Wild. Cotton");
    articles[9]  = new Article(Categorie.JEU, 39.99, "Minecraft", "A sandbox video game where players build and explore");
    articles[10] = new Article(Categorie.NOURRITURE, 5.99, "Poulet", "Fresh chicken fillets");
    articles[11] = new Article(Categorie.NOURRITURE, 1.49, "Banane", "Yellow ripe bananas");
    articles[12] = new Article(Categorie.LINGE, 9.99, "Chaussettes", "Comfortable cotton socks");
    articles[13] = new Article(Categorie.LINGE, 45.99, "Veste", "Warm winter jacket");
    articles[14] = new Article(Categorie.ELECTROMENAGER, 99.99, "Cafetière", "Coffee maker with programmable settings");
    articles[15] = new Article(Categorie.ELECTROMENAGER, 59.99, "Grille-pain", "2-slot toaster with adjustable browning");
    articles[16] = new Article(Categorie.JEU, 29.99, "Call of Duty", "First-person shooter game");
    articles[17] = new Article(Categorie.JEU, 9.99, "Among Us", "Online multiplayer social deduction game");
    articles[18] = new Article(Categorie.NOURRITURE, 3.49, "Fromage", "Aged cheddar cheese");
    articles[19] = new Article(Categorie.NOURRITURE, 4.99, "Salade", "Fresh mixed salad");
    articles[20] = new Article(Categorie.LINGE, 22.99, "Pull", "Soft wool sweater");
    articles[21] = new Article(Categorie.LINGE, 18.99, "Shorts", "Cotton shorts for summer");
    articles[22] = new Article(Categorie.ELECTROMENAGER, 129.99, "Lave-linge", "Front-load washing machine");
    articles[23] = new Article(Categorie.ELECTROMENAGER, 199.99, "Réfrigérateur", "Energy-efficient refrigerator with freezer");
    articles[24] = new Article(Categorie.JEU, 14.99, "Street Fighter", "Fighting game with iconic characters");
    articles[25] = new Article(Categorie.JEU, 24.99, "The Witcher 3", "Action role-playing game with an open world");
    articles[26] = new Article(Categorie.NOURRITURE, 2.49, "Yaourt", "Delicious vanilla yogurt");
    articles[27] = new Article(Categorie.NOURRITURE, 3.99, "Pizza", "Frozen margherita pizza");
    articles[28] = new Article(Categorie.LINGE, 32.99, "Chapeau", "Stylish summer hat");
    articles[29] = new Article(Categorie.ELECTROMENAGER, 4990.99, "Mixeur Industriel", "High-performance blender");


    Utils.afficheListeArticle(Utils.find(articles,"Mixeur", false));
}
```
![alt text](annexe/RGArticle.png)

### Exemple d'utilisation de stream (Utile pour filtrer des données)
```java
 public static Article[] find(Article[] biblio, Categorie cat){
    return Arrays.stream(biblio)
        .filter(article -> article.cat == cat) // Filter condition
        .toArray(Article[]::new); // Collect the filtered elements into a new array
        
}
```


### Sortie attendue :
```
Liste sans filtre:

Article [cat=JEU, prix=25.99, nom=Super Mario, description=A fun adventure game for all ages]
Article [cat=JEU, prix=59.99, nom=FIFA 23, description=Football simulation game]
Article [cat=NOURRITURE, prix=1.99, nom=Pomme, description=Fresh red apples]
Article [cat=NOURRITURE, prix=2.99, nom=Pain, description=Freshly baked whole grain bread]
Article [cat=LINGE, prix=12.99, nom=T-shirt, description=Cotton t-shirt with a cool print]
Article [cat=LINGE, prix=39.99, nom=Jeans, description=Blue jeans with a slim fit]
Article [cat=ELECTROMENAGER, prix=299.99, nom=Aspirateur, description=Powerful vacuum cleaner]
Article [cat=ELECTROMENAGER, prix=499.99, nom=Mixeur, description=High-performance blender for smoothies]
Article [cat=JEU, prix=19.99, nom=Zelda, description=The Legend of Zelda: Breath of the Wild. Cotton]
Article [cat=JEU, prix=39.99, nom=Minecraft, description=A sandbox video game where players build and explore]
Article [cat=NOURRITURE, prix=5.99, nom=Poulet, description=Fresh chicken fillets]
Article [cat=NOURRITURE, prix=1.49, nom=Banane, description=Yellow ripe bananas]
Article [cat=LINGE, prix=9.99, nom=Chaussettes, description=Comfortable cotton socks]
Article [cat=LINGE, prix=45.99, nom=Veste, description=Warm winter jacket]
Article [cat=ELECTROMENAGER, prix=99.99, nom=Cafetière, description=Coffee maker with programmable settings]
Article [cat=ELECTROMENAGER, prix=59.99, nom=Grille-pain, description=2-slot toaster with adjustable browning]
Article [cat=JEU, prix=29.99, nom=Call of Duty, description=First-person shooter game]
Article [cat=JEU, prix=9.99, nom=Among Us, description=Online multiplayer social deduction game]
Article [cat=NOURRITURE, prix=3.49, nom=Fromage, description=Aged cheddar cheese]
Article [cat=NOURRITURE, prix=4.99, nom=Salade, description=Fresh mixed salad]
Article [cat=LINGE, prix=22.99, nom=Pull, description=Soft wool sweater]
Article [cat=LINGE, prix=18.99, nom=Shorts, description=Cotton shorts for summer]
Article [cat=ELECTROMENAGER, prix=129.99, nom=Lave-linge, description=Front-load washing machine]
Article [cat=ELECTROMENAGER, prix=199.99, nom=Réfrigérateur, description=Energy-efficient refrigerator with freezer]
Article [cat=JEU, prix=14.99, nom=Street Fighter, description=Fighting game with iconic characters]
Article [cat=JEU, prix=24.99, nom=The Witcher 3, description=Action role-playing game with an open world]
Article [cat=NOURRITURE, prix=2.49, nom=Yaourt, description=Delicious vanilla yogurt]
Article [cat=NOURRITURE, prix=3.99, nom=Pizza, description=Frozen margherita pizza]
Article [cat=LINGE, prix=32.99, nom=Chapeau, description=Stylish summer hat]
Article [cat=ELECTROMENAGER, prix=4990.99, nom=Mixeur Industriel, description=High-performance blender]
--------------------

Liste filtrée selon que le nom contienne un mot (Ex : Mixeur):

Article [cat=ELECTROMENAGER, prix=499.99, nom=Mixeur, description=High-performance blender for smoothies]
Article [cat=ELECTROMENAGER, prix=4990.99, nom=Mixeur Industriel, description=High-performance blender]
--------------------

Liste filtrée selon un prix maximal (Ex : 50) :

Article [cat=JEU, prix=25.99, nom=Super Mario, description=A fun adventure game for all ages]
Article [cat=NOURRITURE, prix=1.99, nom=Pomme, description=Fresh red apples]
Article [cat=NOURRITURE, prix=2.99, nom=Pain, description=Freshly baked whole grain bread]
Article [cat=LINGE, prix=12.99, nom=T-shirt, description=Cotton t-shirt with a cool print]
Article [cat=LINGE, prix=39.99, nom=Jeans, description=Blue jeans with a slim fit]
Article [cat=JEU, prix=19.99, nom=Zelda, description=The Legend of Zelda: Breath of the Wild. Cotton]
Article [cat=JEU, prix=39.99, nom=Minecraft, description=A sandbox video game where players build and explore]
Article [cat=NOURRITURE, prix=5.99, nom=Poulet, description=Fresh chicken fillets]
Article [cat=NOURRITURE, prix=1.49, nom=Banane, description=Yellow ripe bananas]
Article [cat=LINGE, prix=9.99, nom=Chaussettes, description=Comfortable cotton socks]
Article [cat=LINGE, prix=45.99, nom=Veste, description=Warm winter jacket]
Article [cat=JEU, prix=29.99, nom=Call of Duty, description=First-person shooter game]
Article [cat=JEU, prix=9.99, nom=Among Us, description=Online multiplayer social deduction game]
Article [cat=NOURRITURE, prix=3.49, nom=Fromage, description=Aged cheddar cheese]
Article [cat=NOURRITURE, prix=4.99, nom=Salade, description=Fresh mixed salad]
Article [cat=LINGE, prix=22.99, nom=Pull, description=Soft wool sweater]
Article [cat=LINGE, prix=18.99, nom=Shorts, description=Cotton shorts for summer]
Article [cat=JEU, prix=14.99, nom=Street Fighter, description=Fighting game with iconic characters]
Article [cat=JEU, prix=24.99, nom=The Witcher 3, description=Action role-playing game with an open world]
Article [cat=NOURRITURE, prix=2.49, nom=Yaourt, description=Delicious vanilla yogurt]
Article [cat=NOURRITURE, prix=3.99, nom=Pizza, description=Frozen margherita pizza]
Article [cat=LINGE, prix=32.99, nom=Chapeau, description=Stylish summer hat]
--------------------

Liste filtrée selon que le nom ou la description contienne un mot (Ex : Mixeur):

Article [cat=LINGE, prix=12.99, nom=T-shirt, description=Cotton t-shirt with a cool print]
Article [cat=JEU, prix=19.99, nom=Zelda, description=The Legend of Zelda: Breath of the Wild. Cotton]
Article [cat=LINGE, prix=18.99, nom=Shorts, description=Cotton shorts for summer]
--------------------

Liste filtrée selon que la catégorie (Ex : LINGE):

Article [cat=LINGE, prix=12.99, nom=T-shirt, description=Cotton t-shirt with a cool print]
Article [cat=LINGE, prix=39.99, nom=Jeans, description=Blue jeans with a slim fit]
Article [cat=LINGE, prix=9.99, nom=Chaussettes, description=Comfortable cotton socks]
Article [cat=LINGE, prix=45.99, nom=Veste, description=Warm winter jacket]
Article [cat=LINGE, prix=22.99, nom=Pull, description=Soft wool sweater]
Article [cat=LINGE, prix=18.99, nom=Shorts, description=Cotton shorts for summer]
Article [cat=LINGE, prix=32.99, nom=Chapeau, description=Stylish summer hat]
```

# Exo 9
Faites de Personne une classe abstraite et créez la méthode abstraite nécessaire dans ce problème.

```java


public class Exo9 {
    public static void main(String[] args) {
        Etudiant etudiant = new Etudiant("Marie", 22, "15 rue de la Paix", "Informatique", "E123");
        Professeur professeur = new Professeur("Mr. Dupont", 45, "12 avenue des Champs", "Mathématiques", 2500.00);
    

        Personne[] personnes = {
            etudiant,
            professeur
        }

        for(Personne personne : personnes){
            personne.seDecrire();
        }
    }
}
class Personne{
    protected String nom;
    protected int age;
    protected String adresse;

    public void setNom(String nom){
        this.nom = nom;
    }
    public String getNom(){
        return this.nom;
    }
    public void setAge(int age){
        this.age = age;
    }
    public int getAge(){
        return this.age;
    }
    public void setAdresse(String adresse){
        this.adresse = adresse;
    }
    public String getAdresse(){
        return this.adresse;
    }
    public Personne(String nom, int age, String adresse){
        this.setNom(nom);
        this.setAge(age);
        this.setAdresse(adresse);
    }

    public void sePresenter(){
        System.out.println("Je suis " + this.nom + ", j'ai " + this.age + " ans et mon adresse est " + this.adresse);
    }
}
class Etudiant extends Personne{
    protected String filiere;
    protected String numEtudiant;

    public void setFiliere(String filiere){
        this.filiere = filiere;
    }
    public String getFiliere(){
        return this.filiere;
    }

    public void setNumEtudiant(String numEtudiant){
        this.numEtudiant = numEtudiant;
    }
    public String getNumEtudiant(){
        return this.numEtudiant;
    }
    public Etudiant(String nom, int age, String adresse, String filiere, String numEtudiant){
        super(nom, age, adresse);
        this.setFiliere(filiere);
        this.setNumEtudiant(numEtudiant);

    }

    public void etudier(){
        System.out.printf("L'étudiant %s étudie %s\n",this.nom, this.filiere);
    }
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("Je suis en filière %s, Numéro étudiant: %s\n", this.filiere, this.numEtudiant);
    }
}
class Professeur extends Personne{
    protected String matiere;
    protected double salaire;

    public void setMatiere(String matiere){
        this.matiere = matiere;
    }
    public String getMatiere(){
        return this.matiere;
    }
    public void setSalaire(double salaire){
        this.salaire = salaire;
    }
    public double getSalaire(){
        return this.salaire;
    }
    public Professeur(String nom, int age, String adresse, String matiere, double salaire){
        super(nom, age, adresse);
        this.setMatiere(matiere);
        this.setSalaire(salaire);
    }
    public void enseigner(){
        System.out.printf("L'enseignant %s enseigne %s\n",this.nom, this.matiere);
    }
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("J'enseigne la matière %s, salaire: %.02f€\n", this.matiere, this.salaire);
    }
}
```
# Exo 10
![alt text](annexe/RG3inteface.png)

1. Commencez par faire les interfaces. Comme vous le remarquerai, une interface peut hériter d'une autre interface. 
    - showImplementation() : 
        - Dans l'interface Employer : affiche -> Je suis un employé

        - Dans l'interface Etudiant : affiche -> Je suis un etudiant

        - En cas de conflit, affiche -> Je suis un employé et un étudiant.

2. Faites la classe prof.
    - le nom n'a pas de valeur par défaut
    - La banque est initialisé à 0
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode paie ajoute 2000$ à la banque
    - la méthode afficheInfo() affiche -> "Je suis le professeur " + this.nom + " : Banque -> " + this.banque


3. Faites la classe Tuteur.
    - le nom n'a pas de valeur par défaut
    - La banque est initialisé à 0
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode paie ajoute 200$ à la banque
    - la méthode afficheInfo() affiche -> "Je suis l'étudiant " + this.nom + " : Banque -> " + this.banque
    - La méthode presence retourne vrai 90% du temps

4. Faites la classe EtudiantInformatique.
    - le nom n'a pas de valeur par défaut
    - Le constructeur prend le nom en paramètre et l'assigne à l'attribut.
    - la méthode afficheInfo() -> Je suis l'étudiant " + this.nom 
    - La méthode presence retourne vrai 60% du temps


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

    for(Personne personne : tous){
        personne.afficheInfo();
    }      
}
```
### Sortie attendue
```
Je suis le professeur Maxime : Banque -> 0
Je suis l'étudiant Léa : Banque -> 0
Je suis l'étudiant Julien : Banque -> 0
Je suis l'étudiant Sophie : Banque -> 0
Je suis l'étudiant Lucas
Je suis l'étudiant Emma
Je suis l'étudiant Hugo
Je suis l'étudiant Chloé
Je suis l'étudiant Nathan
Je suis l'étudiant Jade
Je suis l'étudiant Noah
Je suis l'étudiant Inès
---------------------------
Je suis un employé
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
---------------------------
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un etudiant
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
Je suis un employé et un étudiant.
---------------------------
---------------------------
Je suis le professeur Maxime : Banque -> 2000
Je suis l'étudiant Léa : Banque -> 200
Je suis l'étudiant Julien : Banque -> 200
Je suis l'étudiant Sophie : Banque -> 200
Je suis l'étudiant Lucas
Je suis l'étudiant Emma
Je suis l'étudiant Hugo
Je suis l'étudiant Chloé
Je suis l'étudiant Nathan
Je suis l'étudiant Jade
Je suis l'étudiant Noah
Je suis l'étudiant Inès
```

# Exo 12 - 16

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

    // Test de la liste
    public static void main(String[] args) {
        DoublyLinkedList list = new DoublyLinkedList();

        list.addLast(10);
        list.addLast(20);
        list.addFirst(5);
        list.printForward();    // Liste → 5 10 20
        list.printBackward();   // Liste (revers) ← 20 10 5


        System.out.println("Taille: " + list.size()); // Taille: 2
    }
}

```
## Exo 12

Ajoutez la méthode -> Noeud getElementFromStart(int index)

- Elle retourne l'élément à la position index en partant de la tête.

## Exo 13

Ajoutez la méthode -> void remove(Node noeud)

- Elle retire ce node de la liste

## Exo 14

Ajoutez la méthode -> void echange(Node n1, Node n2)
- Elle échange la position deux noeuds

## Exo 15

Ajoutez la méthode -> void trier()
- Elle .... trie!

## Exo 16

Ajoutez la méthode -> toArray()

- Elle transforme cette liste en un array.


# Examen Formatif

## Partie Théorique (50%)


### Question 1 (7 pts)

<u>Choisissez l'un des noms suivants pour chaque INCONNU:</u>

addLast  addFirst    printForward    printBackward    getElementFromStart    remove    echange    trier   toArray


INCONNU_1:_________    INCONNU_2: _________   INCONNU_3: _________   INCONNU_4: _________    INCONNU_5:  _________   INCONNU_6: _________     INCONNU_7: _________ 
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
   


    public void INCONNU_3() {
        Node current = head;
        System.out.print("Liste → ");
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
        System.out.println();
    }

    // Obtenir la taille
    public int size() {
        return size;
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
    public void INCONNU_6(Node n1, Node n2){

        if(n1 == this.head){
            this.head = n2;
        }
        else if(n2 == this.head){
            this.head = n1;
        }

        if(n1 == this.tail){
            this.tail = n2;
        }
        else if(n2 == this.tail){
            this.tail = n1;
        }
        if(n1.next == n2){
            n1.next = n2.next;
            n2.next = n1;
            n2.prev = n1.prev;
            n1.prev = n2;
        }
        else if(n2.next == n1){
            n2.next = n1.next;
            n1.next = n2;
            n1.prev = n2.prev;
            n2.prev = n1;
        }
        else{
            
            Node tmpPrev = n1.prev;
            Node tmpNext = n1.next;
            
            n1.prev = n2.prev;
            n1.next = n2.next;
            
            n2.prev = tmpPrev;
            n2.next = tmpNext;
            
            
        }
        if(n1.prev != null){
            n1.prev.next = n1;
        }
        if(n1.next != null){
            n1.next.prev = n1;
        }
        
        if(n2.prev != null){
            n2.prev.next = n2;
        }
        if(n2.next != null){
            n2.next.prev = n2;
        }
    }
    public int[] INCONNU_7(){
        int[] arr = new int[this.size];
        Node cur = this.head;
        
        for(int i = 0; i < arr.length; i++){
            arr[i] = cur.data;
            cur = cur.next;
        }
        return arr;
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
        

        personnes[1].seDecrire();
    }
}
abstract class Personne{
    protected String nom;
    protected int age;
    protected String adresse;

    public void setNom(String nom){
        this.nom = nom;
    }
    public String getNom(){
        return this.nom;
    }
    public void setAge(int age){
        this.age = age;
    }
    public int getAge(){
        return this.age;
    }
    public void setAdresse(String adresse){
        this.adresse = adresse;
    }
    public String getAdresse(){
        return this.adresse;
    }
    public Personne(String nom, int age, String adresse){
        this.setNom(nom);
        this.setAge(age);
        this.setAdresse(adresse);
    }


    public void seDecrire(){
        System.out.println("Étudier c'est la recette du succès.");
    }

    public void sePresenter(){
        System.out.println("Je suis " + this.nom + ", j'ai " + this.age + " ans et mon adresse est " + this.adresse);
    }
}
class Etudiant extends Personne{
    protected String filiere;
    protected String numEtudiant;

    public void setFiliere(String filiere){
        this.filiere = filiere;
    }
    public String getFiliere(){
        return this.filiere;
    }

    public void setNumEtudiant(String numEtudiant){
        this.numEtudiant = numEtudiant;
    }
    public String getNumEtudiant(){
        return this.numEtudiant;
    }
    public Etudiant(String nom, int age, String adresse, String filiere, String numEtudiant){
        super(nom, age, adresse);
        this.setFiliere(filiere);
        this.setNumEtudiant(numEtudiant);

    }

    public void etudier(){
        System.out.printf("L'étudiant %s étudie %s\n",this.nom, this.filiere);
    }
    @Override
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("Je suis en filière %s, Numéro étudiant: %s\n", this.filiere, this.numEtudiant);
    }
}
class Professeur extends Personne{
    protected String matiere;
    protected double salaire;

    public void setMatiere(String matiere){
        this.matiere = matiere;
    }
    public String getMatiere(){
        return this.matiere;
    }
    public void setSalaire(double salaire){
        this.salaire = salaire;
    }
    public double getSalaire(){
        return this.salaire;
    }
    public Professeur(String nom, int age, String adresse, String matiere, double salaire){
        super(nom, age, adresse);
        this.setMatiere(matiere);
        this.setSalaire(salaire);
    }
    public void enseigner(){
        System.out.printf("L'enseignant %s enseigne %s\n",this.nom, this.matiere);
    }
    @Override
    public void seDecrire(){
        super.sePresenter();
        System.out.printf("J'enseigne la matière %s, salaire: %.02f€\n", this.matiere, this.salaire);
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

Je ne peux pas contenir de méthode abstraite : _________

Je ne peux pas "extends" une autre entité : _________

Je peux être plusieurs "Parent" pour le même enfant : _________

Je ne peux pas être instancié : _________

J'utilise le mot-clé "implements" pour être utilisé : _________

Je peux avoir des attributs et des constructeurs : _________

### Question 4 (12 pts)

<u>Identifie les erreurs dans ce code et explique la solution. Il y a exactement 7 erreurs, mais vous devez en identifier 6 pour avoir 12 pts.</u>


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


interface Dimensions { 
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
        this.setDimensions(dimensions);
    }

    abstract double getArea();
}

class Triangle { 
    public Triangle(HashMap<Dimensions, Double> dimensions){
        super(dimensions);
    }

    @Override
    public double getArea(){
        return (getDimensions().get(Dimensions.BASE) * getDimensions().get(Dimensions.HAUTEUR)) / 2;
    }
}



class Cercle implements Forme{ 
    public Cercle(HashMap<Dimensions, Double> dimensions){

    }

    @Override
    public double getArea(){
        return Math.PI * Math.pow(getDimensions().get(Dimensions.RAYON),2);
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

    abstract void imprimerEtiquette(float rabais);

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


    public float calculPrixEnGroupe(int nb, float rabaisDeGroupe, float rabaisPromotionnel){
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
Faites l'exo 10
ou
Faites l'exo 7

ATTENTION : Je vais ajouter des petites surprises à l'examen pour que ce ne soit pas du copier-collé. Lisez bien les questions!

# Q2 (10 pts)

Ajouter une méthode pour ajouter un noeud à l'index passée en paramètre.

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

    //Remplisser cette méthode
    public void addAtIndex(Node noeud, int index){
       
    }


    // Test de la liste
    public static void main(String[] args) {
        DoublyLinkedList list = new DoublyLinkedList();

        list.addLast(10);
        list.addLast(20);
        list.addFirst(5);
        list.printForward();    // Liste → 5 10 20
        list.printBackward();   // Liste (revers) ← 20 10 5

        list.addAtIndex(new Node(88),1);
        list.addAtIndex(new Node(8),0);
        list.printForward();    // Liste → 8 5 88 10 20
        list.printBackward();    // Liste (revers) ← 20 10 88 5 8

        System.out.println("Taille: " + list.size()); // Taille: 5
    }
}

```
