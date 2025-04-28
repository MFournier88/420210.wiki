# Visibilité_en_java

L'un des avantages des classes est que les classes peuvent protéger leurs variables et méthodes membres contre l'accès par d'autres objets.

Pourquoi est-ce important? Eh bien, considérez ceci. Vous écrivez une classe qui représente une requête sur une base de données contenant toutes sortes d'informations secrètes, par exemple des dossiers d'employés ou des déclarations de revenus pour votre entreprise en démarrage.

Certaines informations et requêtes contenues dans la classe, celles prises en charge par les méthodes et variables accessibles au public dans votre objet de requête, sont acceptables pour la consommation de tout autre objet du système. Les autres requêtes contenues dans la classe sont là simplement pour l'usage personnel de la classe. Ils prennent en charge le fonctionnement de la classe mais ne doivent pas être utilisés par des objets d'un autre type. Vous avez des informations secrètes à protéger. Vous aimeriez pouvoir protéger ces variables et méthodes personnelles au niveau du langage et interdire l'accès aux objets d'un autre type.

En Java, vous pouvez utiliser des spécificateurs d'accès pour protéger à la fois les variables d'une classe et ses méthodes lorsque vous les déclarez. Le langage Java prend en charge quatre niveaux d'accès distincts pour les variables membres et les méthodes : privé, protégé, public et, s'il n'est pas spécifié, package.

Le tableau suivant montre le niveau d'accès autorisé par chaque spécificateur.

|Mot clé| Classe| Classe enfant| Package |Partout|
|--------|-----|--------------|-----------|----|
| private| ✓||||
|protected|✓|✓|✓||
|public| ✓| ✓ |✓| ✓|
|package|✓||✓||

<img src="annexe/rencontre5/1.png">





```java
public class Personne {
    public byte age;
    public float taille;
    public String nomComplet;

    public double banque;

    public Personne(byte age, float taille, String nomComplet, double banque){
        this.age = age;
        this.taille = taille;
        this.nomComplet = nomComplet;
        this.banque = banque;
    }

    public double calculInteret(){
        return 0.02 * banque;
    }
}
```


```java
    public static void main(String[] args) {
        Personne maxime = new Personne((byte)26,1.80F,"Maxime Fournier", 124.00);
        // Maxime dépense 20$ chez mcDo ce mois-ci
        maxime.banque -= 20;
        // Calcul de son intérêt ce mois ci
        System.out.println(maxime.calculInteret());
        // Maxime dépense 400$ pour une switch
        maxime.banque -= 400;
        System.out.println(maxime.calculInteret());


    }
    // Ce programme affiche
    // 2.08
    // -5.92
```


```java
public class Personne {
    private byte age;
    private float taille;
    private String nomComplet;

    private double banque;

    public Personne(byte age, float taille, String nomComplet, double banque){
        this.age = age;
        this.taille = taille;
        this.nomComplet = nomComplet;
        this.banque = banque;
    }

    public double calculInteret(){
        return 0.02 * banque;
    }

    public byte getAge() {
        return age;
    }

    public void setAge(byte age) {
        this.age = age;
    }

    public float getTaille() {
        return taille;
    }

    public void setTaille(float taille) {
        this.taille = taille;
    }

    public String getNomComplet() {
        return nomComplet;
    }

    public void setNomComplet(String nomComplet) {
        this.nomComplet = nomComplet;
    }

    public double getBanque() {
        return banque;
    }

    public void setBanque(double banque) {
        this.banque = banque;
    }



}
```
```java
public void setBanque(double banque) {
    if(banque > 0) {
        this.banque = banque;
    }
    else
        System.out.println("Trop pauvre dsl");
}
```

```java
public static void main(String[] args) {
    Personne maxime = new Personne((byte)26,1.80F,"Maxime Fournier", 124.00);
    // Maxime dépense 20$ chez mcDo ce mois-ci
    maxime.setBanque(maxime.getBanque()-20);

    // Calcul de son intérêt ce mois ci
    System.out.println(maxime.calculInteret());

    // Maxime dépense 400$ pour une switch
    maxime.setBanque(maxime.getBanque()-400);

    System.out.println(maxime.calculInteret());


}
```

<!-- ## Trop long? Un peu de paresse?
Pas d'excuse il existe un racourci clavier sur intelliJ qui faire les getter et les setters pour vous.
```
alt + insert
getter and setter
choisissez toutes les variables que vous voulez ajouter
``` -->




