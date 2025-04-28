# Héritage
En Java, l'héritage est un concept fondamental qui permet aux classes d'hériter des propriétés et des comportements (attributs et méthodes) d'autres classes. Cela facilite la réutilisation du code et permet une organisation hiérarchique des classes, favorisant la modularité et la flexibilité dans la conception logicielle.

Voici comment fonctionne l'héritage en Java :

1. **Superclasse (Classe parent)** : Une superclasse est une classe à partir de laquelle on hérite. Elle est également appelée classe parente ou classe de base. Elle contient des propriétés et des comportements communs qui peuvent être partagés entre plusieurs sous-classes.

2. **Sous-classe (Classe enfant)** : Une sous-classe est une classe qui hérite des propriétés et des comportements d'une superclasse. Elle est également appelée classe dérivée ou classe étendue. Une sous-classe peut ajouter de nouvelles fonctionnalités ou modifier les comportements existants hérités de sa superclasse.

Comme dans la vrai vie, une classe peut être le parent de l'une et l'enfant de l'autre.

En Java, l'héritage est réalisé à l'aide du mot-clé `extends`. Voici un exemple basique  :
 
```java

public class Main {
    public static void main(String[] args) {
        Vehicule vehicule = new Vehicule();
        Voiture voiture = new Voiture();
        
        vehicule.afficherInfo();

        voiture.afficherInfoVoiture();
    }
}
class Vehicule {
    private String marque = "Default";
    private int annee = 0;

    public void setMarque(String marque){
        this.marque = marque;
    }

    public String getMarque(){
        return this.marque;
    }

    public void setAnnee(int annee){
        this.annee = annee;
    }

    public int getAnnee(){
        return this.annee;
    }

    public void afficherInfo() {
        System.out.println("Marque: " + marque + ", Année: " + annee);
    }
}

class Voiture extends Vehicule {
    private int nombreDePortes = 4;

    public void setNombreDePortes(int nombreDePortes){
        this.nombreDePortes = nombreDePortes;
    }

    public int getNombreDePortes(){
        return this.nombreDePortes;
    }


    public void afficherInfoVoiture() {
        afficherInfo(); // Appel de la méthode de la superclasse
        System.out.println("Nombre de portes: " + nombreDePortes);
    }
}
```






Dans cet exemple :
- `Vehicule` est la superclasse avec les propriétés `marque` et `annee`, ainsi qu'une méthode `afficherInfo`.
- `Voiture` est la sous-classe qui étend `Vehicule`. Elle ajoute une nouvelle propriété `nombreDePortes` et une méthode `afficherInfoVoiture`.

Les instances de `Voiture` peuvent accéder à la fois aux propriétés et aux méthodes de `Vehicule` ainsi qu'à leurs propres propriétés et méthodes.

```java
voiture.setAnnee(2022);
voiture.setMarque("Toyota");
voiture.setNombreDePortes(4);
voiture.afficherInfoVoiture();
```

## Super

Dans le contexte de l'héritage en Java, le mot-clé `super` est utilisé pour faire référence aux membres (méthodes, variables) de la classe parente à l'intérieur de la classe enfant. Il est principalement utilisé pour appeler le constructeur de la classe parente, accéder aux variables et méthodes de la classe parente, et appeler des méthodes surchargées de la classe parente.

Voici quelques utilisations courantes de `super` :

1. **Appel du constructeur de la classe parente** :
   Lorsque vous créez un objet de la classe enfant, le constructeur de la classe parente est implicitement appelé. Cependant, si vous souhaitez spécifier explicitement quel constructeur de la classe parente doit être appelé, vous pouvez utiliser `super()` comme première instruction dans le constructeur de la classe enfant. Par exemple :
   ```java
    public class Main {
        public static void main(String[] args) {
            Vehicule vehicule = new Vehicule("Toyota",2022);
            Voiture voiture = new Voiture("Toyota", 2022, 4);
            
            vehicule.afficherInfo();

            voiture.afficherInfoVoiture();
            
        
        }
    }
    class Vehicule {
        private String marque = "Default";
        private int annee = 0;

        public Vehicule(String marque, int annee){
            this.setMarque(marque);
            this.setAnnee(annee);
        }


        public void setMarque(String marque){
            this.marque = marque;
        }

        public String getMarque(){
            return this.marque;
        }

        public void setAnnee(int annee){
            this.annee = annee;
        }

        public int getAnnee(){
            return this.annee;
        }

        public void afficherInfo() {
            System.out.println("Marque: " + marque + ", Année: " + annee);
        }
    }

    class Voiture extends Vehicule {
        private int nombreDePortes = 4;

        public Voiture(String marque, int annee, int nombreDePortes){
            super(marque, annee);
            this.nombreDePortes = nombreDePortes;
        }

        public void setNombreDePortes(int nombreDePortes){
            this.nombreDePortes = nombreDePortes;
        }

        public int getNombreDePortes(){
            return this.nombreDePortes;
        }


        public void afficherInfoVoiture() {
            System.out.println("\n\n######################");
            super.afficherInfo(); // Appel de la méthode de la superclasse
            System.out.println("Nombre de portes: " + nombreDePortes);
            System.out.println("######################\n\n");
        }
    }
   ```

2. **Accès aux variables et méthodes de la classe parente** :
   Vous pouvez utiliser `super` pour accéder aux membres (variables et méthodes) de la classe parente depuis la classe enfant. Par exemple, dans une méthode de la classe enfant, vous pouvez utiliser `super.nomVariable` pour accéder à une variable de la classe parente ou `super.nomMethode()` pour appeler une méthode de la classe parente.


En résumé, `super` est utilisé pour faire référence aux membres de la classe parente et pour appeler des constructeurs ou des méthodes de la classe parente à partir de la classe enfant. Cela permet d'accéder et de manipuler efficacement les fonctionnalités héritées tout en permettant la personnalisation dans les classes enfants.





