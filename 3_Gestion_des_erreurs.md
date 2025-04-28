La gestion des exceptions en Java permet de gérer les erreurs et les situations imprévues qui se produisent pendant l'exécution d'un programme. Les exceptions peuvent être causées par des erreurs de programmation, des conditions inattendues ou des problèmes rencontrés lors de l'exécution du programme. Java fournit un mécanisme robuste pour gérer ces exceptions.

Voici comment fonctionne la gestion des exceptions en Java :



### 1. **Les Exceptions (try-catch-finally)**

L'une des méthodes les plus courantes pour gérer les erreurs en Java est l'utilisation de blocs `try`, `catch` et `finally`.

- **try** : Le bloc dans lequel le code susceptible de générer une exception est écrit.
- **catch** : Le bloc qui permet de capturer l'exception générée et de la gérer.
- **finally** : Un bloc qui sera toujours exécuté, qu'une exception soit levée ou non, généralement pour libérer les ressources.

Exemple :

```java
try {
    int result = 10 / 0;  // Division par zéro qui va lever une exception ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("Erreur: " + e.getMessage());
} finally {
    System.out.println("Bloc finally exécuté.");
}
```




---








### 2. **Les exceptions vérifiées (Checked Exceptions)**

Les exceptions vérifiées sont celles que le compilateur oblige à gérer. Elles doivent soit être capturées avec un `try-catch`, soit être déclarées dans la signature de la méthode à l'aide du mot-clé `throws`.

Exemple avec une exception vérifiée :

```java
public void readFile(String filename) throws IOException {
    FileReader file = new FileReader(filename);  // Peut lancer IOException
}
```

Dans ce cas, l'appelant de la méthode `readFile` doit gérer ou déclarer l'exception `IOException`.

### 3. **Les exceptions non vérifiées (Unchecked Exceptions)**

Les exceptions non vérifiées (ou runtime exceptions) sont celles qui ne sont pas vérifiées par le compilateur. Ce sont des exceptions qui peuvent survenir pendant l'exécution du programme, mais le compilateur ne vous oblige pas à les capturer ou à les déclarer.

Exemple d'une exception non vérifiée :

```java
public void divide(int a, int b) {
    int result = a / b;  // Diviser par zéro lèvera ArithmeticException
}
```

### 4. **Les Exceptions Personnalisées (Custom Exceptions)**

${\textbf{\textsf{\color{red}Le point 4 reste dans les notes de cours, mais ne sera pas à l'examen}}}$

Il est possible de créer ses propres exceptions en Java. Pour ce faire, il faut étendre la classe `Exception` ou `RuntimeException` en fonction de si vous voulez créer une exception vérifiée ou non vérifiée.

Exemple :

```java
class NegativeValueException extends Exception {
    public NegativeValueException(String message) {
        super(message);
    }
}

public void checkValue(int value) throws NegativeValueException {
    if (value < 0) {
        throw new NegativeValueException("La valeur ne peut pas être négative.");
    }
}
```

### 5. **Le mot-clé `throw`**

Le mot-clé `throw` permet de lancer une exception explicitement dans le code.

Exemple :

```java
public void checkNumber(int number) {
    if (number < 0) {
        throw new IllegalArgumentException("Le nombre ne peut pas être négatif.");
    }
}
```

### 6. **Le mot-clé `throws`**


${\textbf{\textsf{\color{red}Le point 6 reste dans les notes de cours, mais ne sera pas à l'examen}}}$

Le mot-clé `throws` est utilisé pour déclarer qu'une méthode peut lancer certaines exceptions. Cela permet de propager une exception à un niveau supérieur, à condition que l'exception soit vérifiée.

Exemple :

```java
public void readFile() throws IOException {
    FileReader file = new FileReader("nonexistentfile.txt");
}
```


# Liste des exceptions à savoir utiliser (Sera fournie à l'examen)

---

### **1. Exceptions vérifiées (Checked Exceptions)**

- **`IOException`** : Exception liée aux erreurs d'entrée/sortie (lecture/écriture de fichiers, réseau, etc.).
    - Exemple : Erreur de lecture/écriture d'un fichier, réseau, etc.
    - **Utilisation** : Lors de la manipulation de fichiers ou de flux de données.

    ```java
    try {
        BufferedReader reader = new BufferedReader(new FileReader("file.txt"));
    } catch (IOException e) {
        e.printStackTrace();
    }
    ```

- **`FileNotFoundException`** : Exception lorsqu'un fichier spécifié n'est pas trouvé.
    - Exemple : Lorsque vous tentez de lire un fichier qui n'existe pas.
    - **Utilisation** : Lors de la gestion de fichiers.

    ```java
    try {
        FileInputStream file = new FileInputStream("file.txt");
    } catch (FileNotFoundException e) {
        e.printStackTrace();
    }
    ```
---

### **2. Exceptions non vérifiées (Unchecked Exceptions)**

Ces exceptions n'ont pas besoin d'être capturées ou déclarées dans la signature de la méthode. Elles sont souvent utilisées pour des erreurs logiques ou des erreurs inattendues durant l'exécution.

- **`NullPointerException`** : Se produit lorsqu'une référence `null` est utilisée pour appeler une méthode ou accéder à une propriété.
    - Exemple : Appeler une méthode sur un objet qui est `null`.
    - **Utilisation** : Éviter de référencer des objets qui peuvent être `null`.

    ```java
    String str = null;
    int length = str.length();  // Lancerait une NullPointerException
    ```

- **`ArrayIndexOutOfBoundsException`** : Se produit lorsqu'on tente d'accéder à un indice invalide dans un tableau.
    - Exemple : Accéder à un élément en dehors des limites d'un tableau.
    - **Utilisation** : Vérifiez toujours les indices avant d'accéder à un tableau.

    ```java
    int[] arr = new int[5];
    System.out.println(arr[10]);  // Lancerait une ArrayIndexOutOfBoundsException
    ```

- **`ArithmeticException`** : Se produit lors d'une opération arithmétique illégale, comme une division par zéro.
    - Exemple : Diviser par zéro.
    - **Utilisation** : Toujours vérifier les diviseurs avant d'effectuer une division.

    ```java
    int result = 10 / 0;  // Lancerait une ArithmeticException
    ```

- **`IllegalArgumentException`** : Se produit lorsqu'un argument passé à une méthode est illégal ou inapproprié.
    - Exemple : Passer un argument invalide à une méthode.
    - **Utilisation** : Vérifiez toujours les valeurs d'entrée avant de les utiliser dans une méthode.

    ```java
    void setAge(int age) {
        if (age < 0) {
            throw new IllegalArgumentException("Age ne peut pas être négatif");
        }
    }
    ```


- **`IndexOutOfBoundsException`** : Se produit lorsqu'on tente d'accéder à un index en dehors des limites dans une collection (ex. `ArrayList`, `String`, etc.).
    - Exemple : Accéder à un index qui est en dehors des limites d'une liste.
    - **Utilisation** : Toujours vérifier la taille avant d'accéder à un index.

    ```java
    List<String> list = new ArrayList<>();
    list.add("Item");
    System.out.println(list.get(2));  // Lancerait une IndexOutOfBoundsException
    ```

---

# Exceptions

Sinon vous pouvez utiliser **Exceptions**, mais vous perdrez des points, car :

Il est préférable de ne pas utiliser Exception directement, mais plutôt ses sous-classes spécifiques, car cela permet une gestion plus précise des erreurs. En capturant des exceptions spécifiques, tu peux traiter des situations particulières de manière plus appropriée, améliorer la lisibilité du code, et mieux comprendre les erreurs. Utiliser des exceptions générales comme Exception rend le code moins clair et moins robuste, car cela masque la nature des erreurs spécifiques.

Exemple :

```java
Scanner scan = new Scanner(System.in);
try {
    int n = scan.nextInt();
    int result = 10 / n;  // Division par zéro qui va lever une exception ArithmeticException

} catch (Exceptions e) {
    System.out.println("Erreur: " + e);
}finally {
    System.out.println("Bloc finally exécuté.");
}
```

```java
Scanner scan = new Scanner(System.in);
try {
    int n = scan.nextInt();
    int result = 10 / n;  // Division par zéro qui va lever une exception ArithmeticException

} catch (ArithmeticException e) {
    System.out.println("0 n'est pas une entrée valide");
} 
catch(InputMismatchException e){
    System.out.println("Il faut entrer un entier");

}finally {
    System.out.println("Bloc finally exécuté.");
}
```
<!-- 
# Exceptions

La superclasse de toutes les exceptions en Java est **`Throwable`**.


### La hiérarchie des exceptions en Java :

- **`Throwable`** : C'est la classe de base pour toutes les erreurs et exceptions en Java. Elle a deux sous-classes principales :
  - **`Error`** : Représente des erreurs graves qui ne devraient normalement pas être capturées, telles que des erreurs liées à des problèmes matériels ou des erreurs JVM (par exemple, `OutOfMemoryError` ou `StackOverflowError`).
  - **`Exception`** : Représente des situations exceptionnelles qui peuvent être traitées par le programme. C'est la classe de base pour toutes les exceptions que vous pouvez rencontrer lors de l'exécution du programme.

### La hiérarchie complète :
```
Throwable
    ├── Error
    └── Exception
           ├── IOException
           ├── SQLException
           ├── RuntimeException
           ├── NullPointerException
           ├── ArrayIndexOutOfBoundsException
           └── ... (autres sous-classes)
```

### 1. **`Throwable`** :
   - **`Throwable`** est la classe de base de toutes les erreurs et exceptions en Java. Elle définit les méthodes qui sont communes à toutes les erreurs et exceptions, comme `getMessage()`, `getCause()`, `printStackTrace()`, etc.
   - Elle a deux sous-classes :
     - **`Error`** : Celles-ci représentent des erreurs graves qui ne devraient pas être interceptées par le programme (par exemple, des erreurs systèmes graves). Elles sont utilisées par la JVM pour signaler des problèmes internes.
     - **`Exception`** : Celles-ci représentent des situations qui peuvent être traitées ou capturées par le programme.

### 2. **`Error`** :
   - **`Error`** est utilisée pour signaler des erreurs qui ne sont normalement pas récupérables. Ce sont des problèmes système graves, comme une erreur de mémoire ou de pile, que l'on ne peut généralement pas traiter dans le code. Exemples :
     - `OutOfMemoryError`
     - `StackOverflowError`
   
   Ces erreurs signalent des problèmes graves dans l'exécution de la JVM et ne sont pas destinées à être capturées par des blocs `try-catch`.

### 3. **`Exception`** :
   - **`Exception`** est la classe de base pour toutes les exceptions. Elle représente des situations que vous pouvez capturer et traiter dans votre code.
   - Les exceptions sont divisées en deux catégories :
     - **Exceptions vérifiées (`checked exceptions`)** : Ce sont des exceptions que le compilateur vous oblige à gérer (par exemple, `IOException`, `SQLException`, etc.).
     - **Exceptions non vérifiées (`unchecked exceptions`)** : Ce sont des exceptions qui n'ont pas besoin d'être capturées explicitement (par exemple, `NullPointerException`, `ArrayIndexOutOfBoundsException`, etc.). Elles héritent de la classe `RuntimeException`.

### Exemples de sous-classes de `Exception` :

- **`IOException`** : Utilisée pour signaler des erreurs liées aux entrées/sorties (par exemple, lecture/écriture de fichiers).
- **`SQLException`** : Utilisée pour signaler des erreurs liées aux bases de données.
- **`RuntimeException`** : Une sous-classe d'`Exception`, utilisée pour les exceptions non vérifiées. Les exceptions qui en héritent, comme `NullPointerException`, `ArrayIndexOutOfBoundsException`, etc., n'ont pas besoin d'être explicitement gérées.

### Résumé de la hiérarchie :
- **`Throwable`** → Superclasse de toutes les exceptions et erreurs en Java.
  - **`Error`** → Erreurs graves, non destinées à être capturées par le code.
  - **`Exception`** → Exceptions que l'on peut capturer et traiter.
    - **`RuntimeException`** → Exceptions non vérifiées (souvent des erreurs de programmation).
    - **Autres exceptions vérifiées** (`IOException`, `SQLException`, etc.) → Exceptions vérifiées que le compilateur exige de gérer.

### Exemple de code :

```java
try {
    throw new RuntimeException("Erreur d'exécution");
} catch (RuntimeException e) {
    System.out.println("Une RuntimeException a été capturée : " + e.getMessage());
} catch (Exception e) {
    System.out.println("Une Exception générique a été capturée");
}
```

Dans ce code, l'exception `RuntimeException` est une sous-classe de `Exception`, elle hérite de `Throwable` et peut être capturée par un bloc `catch`. Cependant, elle n'est pas une exception vérifiée, ce qui signifie qu'il n'est pas obligatoire de la déclarer ou de la capturer.

### Conclusion :
- **`Throwable`** est la classe de base de toutes les exceptions et erreurs en Java.
- **`Exception`** est une sous-classe de `Throwable` et représente des situations qui peuvent être gérées par le programme.
- **`Error`** représente des problèmes graves dans le système et ne doivent pas être capturées par les blocs `try-catch`. 

En Java, pour récupérer la ligne où l'erreur est apparue dans un bloc `try-catch`, tu peux utiliser la méthode `getStackTrace()` de l'exception. Cela te permettra d'accéder à une pile d'exécution (`StackTraceElement[]`), où chaque élément représente une entrée dans la pile d'appel, incluant la ligne où l'exception a été lancée.

Voici un exemple :

```java
try {
    // Code qui peut provoquer une exception
    int result = 10 / 0;  // Par exemple, une division par zéro
} catch (Exception e) {
    // Récupérer la pile d'exécution
    StackTraceElement[] stackTrace = e.getStackTrace();

    // Afficher le premier élément de la pile (c'est généralement la ligne où l'exception a été lancée)
    StackTraceElement element = stackTrace[0];
    System.out.println("Erreur à la ligne: " + element.getLineNumber());
    System.out.println("Classe: " + element.getClassName());
    System.out.println("Méthode: " + element.getMethodName());
}
```

### Explication :
- `e.getStackTrace()` retourne un tableau d'objets `StackTraceElement`, qui contient des informations sur chaque étape de la pile d'exécution au moment de l'exception.
- `getLineNumber()` te permet de récupérer le numéro de ligne où l'exception a eu lieu.
- `getClassName()` te donne le nom de la classe où l'exception s'est produite.
- `getMethodName()` te donne le nom de la méthode où l'exception a été lancée.

Dans cet exemple, si une exception se produit, tu pourras connaître la classe, la méthode et la ligne exactes où l'erreur est survenue.
-->
