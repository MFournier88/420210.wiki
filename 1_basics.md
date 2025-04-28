***
* 📚 [Introduction_à_l’environnement_Java](#Introduction_à_l’environnement_Java)

* 📚 [Github](#Github)

* 📚 [Type primitifs](#Java_et_les_types_primitifs )

* 📚 [Les_énumérations](#Les_énumérations)

* 📚 [Opérateurs](#Opérateurs)

* 📚 [Instructions_de_contrôle](#Instructions_de_contrôle)

* 📚 [Le_type_char](#Le_type_char)

* 📚 [Math.random](#Math.random)

* 📚 [Les_fonctions](#Les_fonctions)

* 📚 [Boxing_et_Unboxing_des_types_primitifs](#Boxing_et_Unboxing_des_types_primitifs)

* 📚 [La_classe_String](#La_classe_String)

* 📚 [Conversion_des_types](#Conversion_des_types)

* 📚 [Scanner](#Scanner)

* 📚 [Listes](#Listes)
    
    
*** 

<!-- Semaine 1-A -->

# Introduction_à_l’environnement_Java

${\textbf{\textsf{\color{red}POUR LINUX}}}$

```sh
wget https://www.oracle.com/java/technologies/downloads/?er=221886
sudo dpkg -i Downloads/jdk-23_linux-x64_bin.deb 
```
OR

sudo apt update
sudo apt install openjdk-11-jdk
---
${\textbf{\textsf{\color{red}POUR WINDOWS}}}$

Aller sur le site officiel de [oracle](https://www.oracle.com/java/technologies/downloads/?er=221886#jdk23-windows)


# Notepad++

Jusqu'à nouvel ordre vous ne pourrez coder exclusivement qu'avec Notepad++ dans mon cours.

Vous pouvez changer les couleurs dans la section suivante :
![config notepad](annexe/basic/configNotepad.png)

Je suggère **DansLeRush-Dark**, mais vous pouvez le personnaliser comme vous voulez. Je me réserve le droit de vous faire changer le thème à chaque question que vous me posez si le thème n'est pas agréable pour le commun des mortels.


## Qu'est-ce que Java ?

**Java** est un langage de programmation **orienté objet** et **indépendant de la plateforme**, ce qui signifie que vous pouvez écrire du code Java sur un système d'exploitation (par exemple Windows) et l'exécuter sur n'importe quel autre système (par exemple Linux, Mac) sans modification. Java suit le principe du **"write once, run anywhere"** .

## Concepts de base de Java

1. **Syntaxe Java** :
   Java a une syntaxe qui ressemble à d'autres langages comme C, C++, et C#. Si vous avez déjà utilisé l'un de ces langages, vous vous retrouverez rapidement avec Java.

   Exemple d'un programme simple en Java :

   ```java
   public class HelloWorld {
       public static void main(String[] args) {
           System.out.println("Hello, world!");
       }
   }
   ```

   **Explication** :
   - **public class HelloWorld** : Déclare une classe publique appelée `HelloWorld`.
   - **public static void main(String[] args)** : C'est le point d'entrée de tout programme Java. La méthode `main` est ce qui est exécuté lorsque vous lancez le programme.
   - **System.out.println("Hello, world!")** : Affiche la chaîne "Hello, world!" dans la console.


## Compilation et Exécution en Java

- **Compilation** : En Java, vous devez d'abord compiler le fichier source `.java` en bytecode `.class` avant de pouvoir l'exécuter.
  Commande de compilation :
  ```bash
  javac HelloWorld.java
  ```

- **Exécution** : Après avoir compilé le fichier `.java`, vous pouvez exécuter le programme en utilisant la commande `java` :
  ```bash
  java HelloWorld
  ```


En Java, vous pouvez passer des arguments à un programme via la ligne de commande en utilisant les **paramètres** de la méthode `main`. La méthode `main` accepte un tableau de chaînes de caractères (`String[] args`) qui contient les arguments passés lors de l'exécution du programme.

### Syntaxe de la méthode `main` :

```java
public static void main(String[] args)
```

- **`String[] args`** : C'est un tableau qui contient les arguments passés au programme. Chaque argument est une chaîne de caractères (`String`).

### Exemple d'utilisation des arguments dans un programme Java

Supposons que nous ayons un programme qui prend deux arguments : un nom et un âge, et affiche un message de bienvenue personnalisé.

### Code Java :

```java
public class ExempleArguments {

    public static void main(String[] args) {
        // Vérification du nombre d'arguments
        if (args.length < 2) {
            System.out.println("Veuillez fournir un nom et un âge.");
            return;
        }

        // Récupération des arguments
        String nom = args[0];  // Le premier argument : le nom
        String age = args[1];   // Le deuxième argument : l'âge

        // Affichage du message
        System.out.println("Bonjour " + nom + " ! Vous avez " + age + " ans.");
    }
}
```

### Explications :

1. **Méthode `main`** : La méthode `main` est le point d'entrée de l'application. Elle prend un tableau `args` en paramètre, qui contient les arguments passés au programme.

2. **Vérification des arguments** : On vérifie si le nombre d'arguments est suffisant (dans cet exemple, on s'attend à 2 arguments : le nom et l'âge). Si les arguments sont insuffisants, le programme affiche un message d'erreur et s'arrête avec `return`.

3. **Récupération des arguments** : Les arguments sont stockés dans le tableau `args`. Le premier argument (index 0) est le nom, et le deuxième (index 1) est l'âge.

4. **Affichage** : Le programme affiche un message de bienvenue en utilisant les valeurs fournies.

### Comment exécuter ce programme avec des arguments ?

1. **Depuis un IDE (comme IntelliJ IDEA, Eclipse)** :
   - Allez dans les configurations d'exécution de votre projet.
   - Ajoutez les arguments dans le champ prévu à cet effet (par exemple, `Nom Age`).

2. **Depuis la ligne de commande (Terminal)** :
   - Compilez d'abord le programme :
     ```bash
     javac ExempleArguments.java
     ```
   - Exécutez le programme en passant des arguments :
     ```bash
     java ExempleArguments Alice 25
     ```

   **Sortie** :
   ```
   Bonjour Alice ! Vous avez 25 ans.
   ```

### Points importants à noter :
- Les arguments passés à `main` sont toujours des chaînes de caractères. Si vous avez besoin d'autres types de données (par exemple, des entiers), vous devrez les convertir à l'aide de méthodes comme `Integer.parseInt()` ou `Double.parseDouble()`.
- Si vous exécutez le programme sans arguments, `args.length` sera égal à 0, ce qui vous permet de gérer l'absence d'arguments de manière sécurisée.

## Exercices

Faites l'exercice [Exo_1](exercices_1#exo_11)


Créez ensuite le dossier Hiver-2025 dans vos documents et le dossier 420-210 dans celui-ci.

Dans 420-210, créez un fichier nommé HelloWorld.java.

```java
   public class HelloWorld {
       public static void main(String[] args) {
           System.out.println("Hello, world!");
       }
   }
```

Pour l'exécuter faite maintenant dans le terminal : 

```bash
java HelloWorld.java
```

Faites l'exercice [Exo_2](exercices_1#exo_12)



## Règles de base en Java
 - Java est sensible à la casse, c’est-à-dire qu’il fait la distinction entre les majuscules et les minuscules. Une variable nommée « nom » est différente d’une variable nommée « Nom ».
 - Les blocs de code en Java sont encadrés par des accolades { }
 - Chaque instruction Java se termine par un point-virgule ;
 - Il est utile pour expliquer ce que fait le code de placer des commentaires, en Java on utilise les caractères « // » et « /*…*/ » pour insérer des commentaires. Un commentaire d’une seule ligne commence par une double barre oblique (« // ») et se termine au retour à la ligne.
 - Un commentaire sur plusieurs lignes est encadré par une barre oblique suivie d’une
étoile (« /* ») et se termine par une étoile et une barre oblique (« */ »).

## Nomenclature
- Une fonction définie dans une classe s'appele une méthode et elle appartient à cette classe.

## Convention de programmation dans le cours
 - Les noms des classes commencent par une majuscule.
 - Si le nom de la classe est composé de plusieurs mots, on utilise une majuscule pour la première lettre de chaque mot, par exemple AnimalCompagnie. Cette technique se nomme
« PascalCase ».
 - Les noms des méthodes débutent par une minuscule. Si le nom de la méthode est composé de plusieurs mots, on utilise la technique du « camelCase ».
 - Les noms des variables débutent par une lettre minuscule. Si le nom de la variable est composé de plusieurs mots, on utilise la technique du « camelCase ».
 - Les variables à une seule lettre sont permises uniquement pour un usage local (dans une boucle for, par exemple) par exemple i ou j
 - Les noms des constantes sont écrits en majuscules et l'on sépare les mots par le trait de soulignement _, par exemple TAUX_DE_TAXE
 - Indentation et lisibilité : Bien indenter le code pour améliorer sa lisibilité. L'indentation permet de mieux comprendre la structure du code, notamment les boucles et les conditions. L'indentation se fait avec des tabulations, et on s'assure d'être cohérent dans son choix.

***

# Github

Voici comment créer un dépôt Git depuis la ligne de commande et le pousser sur GitHub :

Si vous avez déjà un projet Github, passez à l'étape 8

### Étape 1 : Créer un nouveau répertoire pour votre projet 

1. Ouvrez votre terminal. (windows + "Invite de commandes")

### Étape 2 : Initialiser un dépôt Git

1. Initialisez un nouveau dépôt Git dans le répertoire de votre projet :
   ```bash
   git init
   ```

2. Ajoutez vos fichiers dans le dépôt (si vous n'avez pas encore de fichiers, vous pouvez en créer un simple, par exemple `README.md`) :
   ```bash
   echo "# Mon premier dépôt" > README.md
   ```

### Étape 3 : Ajouter des fichiers au dépôt Git

1. Mettez tous les fichiers en attente de commit :
   ```bash
   git add .
   ```

### Étape 4 : Faire un commit

1. Validez (commit) les fichiers ajoutés :
   ```bash
   git commit -m "Mon premier commit"
   ```

### Étape 5 : Créer un nouveau dépôt GitHub

1. Allez sur [GitHub](https://github.com/) et connectez-vous.
2. En haut à droite de la page, cliquez sur l'icône **+** et sélectionnez **New repository** (Nouveau dépôt).
3. Donnez un nom à votre dépôt (par exemple `mon-projet`) et choisissez les autres paramètres (public ou privé, etc.).
4. Cliquez sur **Create repository** (Créer le dépôt).

### Étape 6 : Pousser votre dépôt local sur GitHub

1. Après avoir créé le dépôt sur GitHub, une page s'affiche avec l'URL du dépôt distant, qui ressemble à ceci :
   ```
   https://github.com/<<nom-utilisateur>>/<<mon-projet>>.git
   ```

2. Maintenant, associez votre dépôt Git local au dépôt GitHub distant :
   ```bash
   git remote add origin https://github.com/<<nom-utilisateur>>/<<mon-projet>>.git
   ```

3. Choisissez la branche :
   ```bash
   git branch -M main
   ```

   Envoyer ces changement sur Github.com :
   ```bash
   git push -u origin main
   ```
   Quand on vous demandera votre mot de passe il faudra se créez un token:

   Allez sur [https://github.com/settings/tokens](https://github.com/settings/tokens)

   - Créez un token classic

   - Cochez public_repo 

   - Générez le 

   - Utilisez ce token comme mdp lors de vos push

   

### Étape 7 : Vérifier sur GitHub

1. Allez sur la page de votre dépôt GitHub (par exemple, `https://github.com/<<nom-utilisateur>>/<<mon-projet>>`) et vous devriez voir vos fichiers du projet.

Voilà ! Vous avez créé un dépôt Git, ajouté des fichiers, effectué un commit et poussé le tout sur GitHub depuis la ligne de commande.

### Étape 8 : clonage (Si vous venez de faire les étapes 1-8, sauter celle-ci)

Aller sur votre dépôt Github et trouver le lien : `https://github.com/<<nom-utilisateur>>/<<mon-projet>>.git`. Faites ensuite git clone pour télécharger le code sur votre machine.

```
git clone https://github.com/<<nom-utilisateur>>/<<mon-projet>>.git
```

### Étape 9 : Ajouter un fichier **ouvrirTerminal.bat**
Avant de commencer à travailler sur un dépôt Github, il faut faire 

```
git pull
```

Cela ajoute à votre machine les modifications que vous avez apportées ailleurs.


Créez-vous un fichier nommé **ouvrirTerminal.bat** et sauvegardez ce code à l'intérieur :

```batch
@echo off
set JAVA_TOOL_OPTIONS=
start cmd.exe
```
Ensuite, testez-le, s'il ouvre un terminal dans ce dossier vous avez réussi.

Si ça fonctionne, faites les étapes pour envoyer vos changements sur Github:

```bash
git add .
git commit -m "add ouvrirTerminal"
git push origin main
```

# Fiche de révision : Création et gestion d'un dépôt GitHub

## 1. Créer un dépôt Git depuis la ligne de commande

### Étape 1 : Créer un nouveau répertoire
- Ouvrir le terminal (Windows : `Invite de commandes`).
- Faites la commande qui suit avec votre propre nom de projet (Ex: 420210):
```
mkdir 420210
cd 420210
```

### Étape 2 : Initialiser un dépôt Git
```sh
 git init
```
- Ajouter un fichier README.md :
```sh
echo "# Mon premier dépôt" > README.md
```

### Étape 3 : Ajouter des fichiers au dépôt
```sh
git add .
```

### Étape 4 : Faire un commit
```sh
git commit -m "Mon premier commit"
```

## 2. Créer un dépôt GitHub
- Aller sur [GitHub](https://github.com) et se connecter.
- Cliquer sur `+` > `New repository`.
- Donner le même nom que celui de votre projet au dépôt (ex: `420210`).
- Configurer les options et cliquer sur `Create repository`.

## 3. Lier le dépôt local avec GitHub
- Associer le dépôt local au dépôt distant :
```sh
git remote add origin https://github.com/<nom-utilisateur>/<mon-projet>.git
```
- Définir la branche principale :
```sh
git branch -M main
```
- Pousser les modifications vers GitHub :
```sh
git push -u origin main
```

## 4. Authentification avec un token GitHub (si l'authentification par browser ne fonctionne pas)
- Aller sur [GitHub Tokens](https://github.com/settings/tokens).
- Créer un token classic en cochant `public_repo`.
- Utiliser ce token comme mot de passe lors des `git push`.

## 5. Vérifier sur GitHub
- Aller sur `https://github.com/<nom-utilisateur>/<mon-projet>` pour voir si les fichiers qui sont sur votre machine sont apparus.

## 6. Clonage d'un dépôt existant
- Récupérer le lien du dépôt :
```sh
git clone https://github.com/<nom-utilisateur>/<mon-projet>.git
```

## 7. Synchroniser les modifications
- Avant de commencer à travailler sur un projet :
```sh
git pull
```

## 8. Ajouter un fichier `ouvrirTerminal.bat` (Pas évalué dans le cours, mais pratique!)
Créer un fichier `ouvrirTerminal.bat` avec le contenu suivant :
```bat
@echo off
set JAVA_TOOL_OPTIONS=
start cmd.exe
```
- Tester le fichier : il doit ouvrir un terminal dans le dossier.

## Remarque
- Ne pas ouvrir l'invite de commande `MariaDB` pour éviter des conflits.


# Fonctions commandes Git 

## Créer

- `git init` : Démarre un nouveau projet Git dans ton dossier

## Importer

- `git clone [lien]` : Copie un projet depuis GitHub sur ton ordinateur  

## Sauvegarder ton travail

- `git add .` : ajoute tous les fichiers et répertoires modifiés ou nouveaux dans le répertoire courant (et ses sous-répertoires) à l'index de Git, préparant ainsi ces fichiers pour le prochain commit.
- `git commit -m "message"` : Enregistre tes changements avec une petite note. Après cette commande, ils sont prêts à être envoyés sur Github.
- `git push` : Envoie tes changements sur GitHub  

## Travailler avec les autres

- `git pull` : Récupère les changements  
- `git branch -M main` : Change le nom de ta branche principale  
- `git remote add origin [lien]` : Connecte ton dossier à GitHub  

## En résumé

*Si tu veux mettre ton projet sur GitHub :*

```bash
git init                # Pour commencer
git add .               # Pour ajouter tes fichiers
git commit -m "premier envoi"  # Pour sauvegarder
git remote add origin [lien]  # Pour dire où mettre ton projet
git push                # Pour envoyer le tout sur GitHub

# C'est comme avoir un carton (ton dossier) que tu veux envoyer (push) dans un entrepôt (GitHub), mais d'abord tu dois dire ce que tu mets dans le carton (add) et mettre une étiquette dessus (commit).
```

*Si tu veux récupérer un projet existant sur Github, mais absent de ta machine :*
```bash
git clone [lien]
```

*Si tu veux récupérer les changements effectués ailleurs que sur ta machine qui sont actuellement sur Github :*
```bash
git pull
```

*Si tu veux sauvegarder ton projet déjà bien configuré sur ta machine et sur Github :*
```bash
git add .
git commit -m "message"`
git push
```


# Java_et_les_types_primitifs 

## La liste des types primitifs 

<img src="annexe/rencontre2/1.png">

Les types primitifs de Java se répartissent en quatre grandes catégories selon la nature des
informations qu’ils permettent de représenter :
- nombres entiers,
- nombres flottants,
- caractères,
- booléens.
## Les_types_entiers
Ils servent à représenter des nombres entiers relatifs.

## Cas d’un nombre positif
Voici quelques exemples de codages de nombres positifs. À gauche, le nombre en décimale ; au centre, le codage binaire correspondant ; à droite, le même codage exprimé en hexadécimal :
|  Décimal   |       Binaire            |   héxadécimal|
|------------|--------------------------|-------------|
|     1      |     00000000 00000001    |     0001    |
|     2      |     00000000 00000010    |     0002    |
|     3      |     0000000000000011     |     0003    |
|     16     |     0000000000010000     |     00F0    |
|     127    |     0000000001111111     |     007F    |
|     255    |     0000000011111111     |     00FF    |

##	Les différents types d’entiers
Java dispose de quatre types entiers, correspondant chacun à des emplacements mémoires de taille différente, donc à des limitations différentes.
Le tableau suivant en récapitule leurs caractéristiques. Notez l’existence de constantes
prédéfinies de la forme « Integer.MAX_VALUE » qui fournissent les différentes limites.

|     Type     |     Taille (octets)    |     Valeur minimale                                    |     Valeur maximale                                   |
|--------------|------------------------|--------------------------------------------------------|-------------------------------------------------------|
|     byte     |     1                  |     -128 (Byte.MIN_VALUE)                              |     127 (Byte.MAX_VALUE)                              |
|     short    |     2                  |     -32   768 (Short.MIN_VALUE)                        |     32   767 (Short.MAX_VALUE)                        |
|     int      |     4                  |     -2 147 483   648     (Integer.MIN_VALUE)           |     2 147 483 647     (Integer.MAX_VALUE)             |
|     long     |     8                  |     -9 223 372   036 854 775 808   (Long.MIN_VALUE)    |     9 223 372   036 854 775 807   (Long.MAX_VALUE)    |


##	Les_types_flottants
Java possède deux types de flottant correspondant chacun à des emplacements mémoires de tailles différentes : float et double.
Le tableau suivant en récapitule leurs caractéristiques. Notez l’existence de constantes prédéfinies de la forme « Float.MAX_VALUE » et « Double.MAX_VALUE » qui fournissent les différentes limites

|     Type      |     Taille (octets)    |     Valeur minimale absolue                           |     Valeur maximale absolue                         |
|---------------|------------------------|-------------------------------------------------------|-----------------------------------------------------|
|     float     |     4                  |     -1.40239846E-45 (Float.MIN_VALUE)                 |     3.40282347E38 (Float.MAX_VALUE)                 |
|     double    |     8                  |     4.9406564584124654E-324     (Double.MIN_VALUE)    |     1.797693134862316E308     (Double.MAX_VALUE)    |



##	Les types booléens
Les types de données booléens sont utilisés pour représenter quelque chose qui n'a que deux réponses possibles, par exemple une question Oui/Non.
Booléen est utilisé pour représenter les valeurs vraies et fausses. Ainsi, le type de données booléen n'a que deux littéraux qui sont vrais et faux.

***

# Les_énumérations

Les énumérations, abrégées "enums", sont des structures de données dans de nombreux langages de programmation qui permettent de définir un ensemble fixe de valeurs nommées. Elles sont particulièrement utiles lorsque vous avez un petit nombre de valeurs distinctes qui sont liées d'une manière ou d'une autre.

## Ça sert à quoi?

Les enums servent à : 

- Réduire le nombre d'erreur dans le code
- Faciliter l'écriture du code. 
- Augmenter la lisibilité et la clarté du code

## Exemple

```java
// Définition d'une énumération en Java
public enum JourDeLaSemaine {
    LUNDI,
    MARDI,
    MERCREDI,
    JEUDI,
    VENDREDI,
    SAMEDI,
    DIMANCHE
}

// Utilisation de l'énumération
public class Main {
    public static void imprimerMessage(JourDeLaSemaine jour) {
        switch (jour) {
            case LUNDI:
                System.out.println("C'est Lundi!");
                break;
            case MARDI:
                System.out.println("C'est Mardi!");
                break;
            case MERCREDI:
                System.out.println("C'est Mercredi!");
                break;
            case JEUDI:
                System.out.println("C'est Jeudi!");
                break;
            case VENDREDI:
                System.out.println("C'est Vendredi!");
                break;
            case SAMEDI:
                System.out.println("C'est Samedi!");
                break;
            case DIMANCHE:
                System.out.println("C'est Dimanche!");
                break;
            default:
                System.out.println("Jour non valide!");
        }
    }

    public static void main(String[] args) {
        // Appel de la fonction avec une valeur d'énumération
        imprimerMessage(JourDeLaSemaine.MERCREDI);
    }
}

```

## Exercices

Faites l'exercice [Exo_3](exercices_1#exo_13)

***


# Opérateurs

[Lien vers w3school pour les opérateurs](https://www.w3schools.com/java/java_operators.asp)

## Exercices

Faites les exercices [Exo_4](exercices_1#exo_14), [Exo_5](exercices_1#exo_15), [Exo_6](exercices_1#exo_16)



***


# Tableau

[Lien w3school tableau](https://www.w3schools.com/java/java_arrays.asp)

[Lien description tableau officiel](https://docs.oracle.com/javase/8/docs/api/java/util/Arrays.html)

## Exemple
```java
    String[] listeNom = {"Geatan", "Maurice","Jean", "Bernadette"};

    int[][] chiffre = {{5,3,6},{3,4,2},{8,4,1}};

    System.out.println(listeNom[2]);
    System.out.println(chiffre[1][2]);
    System.out.println(listeNom.length);

    //Jean
    //2
    //4
```


# Instructions_de_contrôle

[if | else if | else](https://www.w3schools.com/java/java_conditions.asp)

[raccourci pour if](https://www.w3schools.com/java/java_conditions_shorthand.asp)

[switch](https://www.w3schools.com/java/java_switch.asp)

# Boucles

[while](https://www.w3schools.com/java/java_while_loop.asp)

[do while](https://www.w3schools.com/java/java_while_loop.asp)

[for](https://www.w3schools.com/java/java_for_loop.asp)

[break et continue](https://www.w3schools.com/java/java_break.asp)

## For_each

[Lien for each](https://www.w3schools.com/java/java_foreach_loop.asp)

## Exemple
Fibonacci  => 1,1,2,3,5,8,13,21....
Afficher les 20 premiers termes de Fibonacci tant que le terme est plus petit que 40

```java
int i = 2;
int mem = 0;
int prec = 1;
int fibo = 1;
System.out.println(1);
while (i < 20) {
    System.out.println(fibo);
    mem = fibo;
    fibo += prec;
    prec = mem;
    i++;
    if (fibo > 40) {
        break;
    }
}

```
## Exercices

[Exo_8](exercices_1#exo_18) -> [Exo_16](exercices_1#exo_116)


***



# Le_type_char
Le type `char` en Java est utilisé pour représenter un **caractère unique**. Voici ses principales caractéristiques :

### 1. **Représentation** :
   - Un `char` représente un **seul caractère Unicode**.
   - Un caractère est un élément d'un texte, comme une lettre, un chiffre ou un symbole.
   
   Exemple :
   ```java
   char lettre = 'A';   // Caractère 'A'
   char chiffre = '1';   // Caractère '1'
   char symbole = '$';   // Caractère '$'
   ```

### 2. **Encodage Unicode** :
   - En Java, les `char` sont représentés sur **16 bits** (2 octets) et sont basés sur le système **Unicode**.
   - Unicode permet de représenter des caractères de pratiquement toutes les écritures utilisées dans le monde entier.
   
   Exemple :
   ```java
   char caractereFr = 'é';    // Caractère 'é' (Unicode)
   char caractereChinois = '字';  // Caractère chinois (Unicode)
   ```

### 3. **Plage de valeurs** :
   - La plage de valeurs du type `char` va de **0** à **65 535** (en termes de valeurs numériques).
   - En termes de caractères Unicode, cela inclut des symboles, des lettres, des chiffres, des signes de ponctuation, et plus encore.

   Exemple :
   ```java
   char cMin = 0;      // Valeur minimale
   char cMax = 65535;   // Valeur maximale
   ```

   **Note** : La plage de valeurs du `char` est basée sur les points de code Unicode.

### 4. **Utilisation de guillemets simples** :
   - Les caractères sont toujours définis entre des **guillemets simples** (`' '`), contrairement aux chaînes de caractères qui utilisent des guillemets doubles (`" "`).

   Exemple :
   ```java
   char lettre = 'B';   // Correct
   String mot = "Bonjour";  // Correct pour une chaîne de caractères
   ```

### 5. **Affichage numérique** :
   - Les valeurs des `char` peuvent aussi être traitées comme des **entiers**. Vous pouvez afficher un caractère sous forme de son **code Unicode** (son code ASCII ou Unicode).

   Exemple :
   ```java
   char lettre = 'A';
   System.out.println((int) lettre); // Affiche 65, qui est le code Unicode de 'A'
   ```

### 6. **Opérations sur les caractères** :
   - Vous pouvez effectuer des opérations arithmétiques sur des caractères (comme additionner ou soustraire des valeurs) puisque le `char` correspond à un nombre entier (son code Unicode).
   
   Exemple :
   ```java
   char a = 'A';
   char b = (char) (a + 1); // 'B' (le code Unicode de 'A' est 65, et on ajoute 1)
   System.out.println(b); // Affiche 'B'
   ```

### 7. **Utilisation dans les tableaux et boucles** :
   - Les `char` peuvent être utilisés dans des tableaux, des boucles, etc. Ils sont souvent utilisés dans des situations où vous devez traiter des caractères individuels d'une chaîne.

   Exemple avec un tableau :
   ```java
   char[] caracteres = {'H', 'e', 'l', 'l', 'o'};
   for (char c : caracteres) {
       System.out.print(c);  // Affiche 'Hello'
   }
   ```

### 8. **Échappement de caractères spéciaux** :
   - Comme pour les chaînes de caractères, certains caractères spéciaux peuvent être échappés dans un `char` en utilisant des séquences d'échappement.

   Exemple :
   ```java
   char retourChariot = '\n';  // Nouvelle ligne
   char tabulation = '\t';     // Tabulation
   char guillemet = '\'';      // Guillemets simples
   ```

### Exemple complet de manipulation d'un `char` :
```java
public class ExempleChar {
    public static void main(String[] args) {
        // Déclaration d'un caractère
        char caractere = 'A';
        
        // Affichage du caractère
        System.out.println("Le caractère est : " + caractere);

        // Affichage de la valeur numérique du caractère (code Unicode)
        System.out.println("La valeur Unicode du caractère est : " + (int) caractere);

        // Manipulation du caractère (incrémentation)
        char prochainCaractere = (char) (caractere + 1);  // 'B'
        System.out.println("Le caractère suivant est : " + prochainCaractere);
    }
}
```

## Exercices

[Exo_17](exercices_1#exo_117) et [Exo_18](exercices_1#exo_118)

***


<!-- Semaine 1-B -->


# Math.random

## `Math.random()` en Java

La méthode `Math.random()` est une méthode statique dans la classe `Math` qui génère un nombre réel (type `double`) aléatoire compris entre `0.0` (inclus) et `1.0` (exclus). Elle ne prend aucun argument et retourne donc une valeur dans cet intervalle.

## Utilisation pour générer des nombres dans un intervalle spécifique

Pour générer un nombre aléatoire dans un intervalle donné, on peut adapter le résultat de `Math.random()` en multipliant et en ajoutant des valeurs.

## Exemple 1 : Générer un nombre aléatoire entre 0 et 100

Pour obtenir un nombre entier entre `0` et `100`, il faut multiplier la valeur générée par `Math.random()` par la taille de l'intervalle (ici 100), puis convertir le résultat en un entier.

### Code :
```java
public class RandomExample {
    public static void main(String[] args) {
        // Générer un nombre aléatoire entre 0 et 100
        int randomNumber = (int) (Math.random() * 101); // 101 pour inclure 100
        System.out.println("Nombre aléatoire entre 0 et 100 : " + randomNumber);
    }
}
```

### Explication :
- `Math.random()` génère une valeur entre 0.0 et 1.0.
- En multipliant cette valeur par 101 (car l'intervalle inclut 100), on obtient une valeur comprise entre 0 (inclus) et 101 (exclus).
- Ensuite, on convertit cette valeur en entier avec `(int)` pour supprimer la partie décimale, obtenant ainsi un nombre entier entre 0 et 100 inclus.

## Exemple 2 : Générer un nombre aléatoire entre 54 et 867

Pour générer un nombre entier dans un autre intervalle, comme entre `54` et `867`, la méthode est similaire, mais il faut ajuster les bornes.

### Code :
```java
public class RandomExample {
    public static void main(String[] args) {
        // Générer un nombre aléatoire entre 54 et 867
        int randomNumber = 54 + (int) (Math.random() * (867 - 54 + 1)); // 867 - 54 + 1 pour inclure 867
        System.out.println("Nombre aléatoire entre 54 et 867 : " + randomNumber);
    }
}
```

### Explication :
- On commence par déterminer la taille de l'intervalle, qui est `867 - 54 + 1 = 814`.
- `Math.random()` génère une valeur entre `0.0` et `1.0`. En multipliant cette valeur par 814, on obtient un nombre entre `0` et `814` (exclus).
- En ajoutant 54 à ce résultat, on déplace l'intervalle de sorte qu'il commence à 54, et le résultat final sera donc un nombre entier entre `54` et `867` inclus.

## Résumé :
- **`Math.random()`** génère un nombre aléatoire entre `0.0` et `1.0`.
- Pour obtenir un nombre aléatoire dans un intervalle, vous pouvez multiplier le résultat de `Math.random()` par la taille de l'intervalle et ajouter la borne inférieure.

Avec ces exemples, vous pouvez facilement générer des nombres aléatoires dans n'importe quel intervalle en ajustant les paramètres.


***


# Les_fonctions et méthodes
Les fonctions, lorsque créées à l'intérieur d'une classe, s'appellent des méthodes. Dans la classe Main une fonction qui affiche le nom du propriétaire du fichier ressemblerait à ceci. 
```java
public class Main{
    
    public static void afficheNomProprietaire(){
        System.out.println("Maxime Fournier");
    }

    public static void main(String[] args) {
        afficheNomProprietaire();
    }
}

```

La fonction main est celle qui sera exécutée de base dans un projet. Ainsi j'appelle afficheNomProprietaire dans la méthode main afin qu'elle soit elle aussi exécutée.

Lorsqu'on donne des arguments aux méthodes, on doit indiquer le type de cet argument. La méthode elle-même doit avoir un type de retour. Si vous ne retourner rien avec cette méthode vous devez mettre void
```java
public class Main{
    
    public static double puissanceEntier(int nombre, int puissance){
        return Math.pow(nombre,puissance);
    }

    public static void main(String[] args) {
        System.out.println(puissanceEntier(5,2));
    }
}
```

## Exercices

[Lien](exercices_1)

***


#	Boxing_et_Unboxing_des_types_primitifs
En Java, chacun des 8 types primitifs possède son objet. Cet objet se nomme « enveloppe »
« Wrapper ».

Le processus d'encapsulation de la valeur primitive dans le type Wrapper est appelé boxing. D'autre part, obtenir une valeur primitive à partir du type Wrapper s'appelle unboxing
Le compilateur Java effectue l'autoboxing et l'autounboxing chaque fois que cela est nécessaire automatiquement. Où l'autoboxing est la conversion du type primitif en type référence (objet de la classe Wrapper correspondante), par exemple : int en Integer. Le déballage automatique est la conversion du type de référence (objet de la classe Wrapper) en primitif, par exemple : conversion de Integer en int.
Les Types Wrappers (types de référence) fournis par java pour les types primitifs correspondants sont :
|type|objet|
|----|-----|
|boolean	|Boolean|
|byte	|Byte|
|character|	Character|
|short|	Short|
|int	|Integer|
|long	|Long|
|float	|Float|
|double	|Double|



# La_classe_String

Le langage Java possède un nombre impressionnant de classes (objets) dans sa librairie que l’on peut utiliser comme on veut.
Le rôle de toutes ces classes est de nous permettre de minimiser le code que l’on doit inventer.

Ces classes sont regroupées en « Package ».

Voici des liens vers quelques classes de l’API 19 Java.

🍥 [Lien vers la classe String de l'API Java](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/lang/String.html)

🍥 [Lien vers la classe System de l'API Java](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/lang/System.html)


🍥 [Lien vers la classe Math de l'API Java](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/lang/Math.html)

🍥 [Lien vers la classe Scanner de l'API Java](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/util/Scanner.html)

# Exemple d'utilisation

### 1. **Méthodes Statistiques de la classe `String`**

Les méthodes **statiques** de la classe `String` ne nécessitent pas de créer une instance de `String` pour les utiliser. Vous les appelez directement sur la classe elle-même. Voici quelques exemples de méthodes statiques courantes :

#### Exemple 1 : `String.valueOf()`
Cette méthode statique est utilisée pour convertir des types primitifs en chaînes de caractères.

```java
public class ExempleStringStatic {
    public static void main(String[] args) {
        int number = 123;
        String str = String.valueOf(number);  // Convertit un int en String
        System.out.println("La chaîne de caractères est : " + str);
    }
}
```

**Sortie attendue** :
```
La chaîne de caractères est : 123
```

#### Exemple 2 : `String.format()`
Cette méthode statique permet de formater une chaîne de caractères en utilisant des espaces réservés (placeholders).

```java
public class ExempleStringStatic {
    public static void main(String[] args) {
        String name = "Alice";
        int age = 30;
        String formattedString = String.format("Nom : %s, Âge : %d", name, age);
        System.out.println(formattedString);
    }
}
```

**Sortie attendue** :
```
Nom : Alice, Âge : 30
```

#### Exemple 3 : `String.join()`
Cette méthode statique est utilisée pour joindre plusieurs éléments de type `String` avec un délimiteur.

```java
public class ExempleStringStatic {
    public static void main(String[] args) {
        String[] words = {"Java", "est", "génial"};
        String sentence = String.join(" ", words);  // Joindre avec un espace
        System.out.println(sentence);
    }
}
```

**Sortie attendue** :
```
Java est génial
```

#### Exemple 4 : `String.copyValueOf()`
Cette méthode statique permet de créer une nouvelle chaîne à partir d'un tableau de caractères (`char[]`).

```java
public class ExempleStringStatic {
    public static void main(String[] args) {
        char[] chars = {'H', 'e', 'l', 'l', 'o'};
        String str = String.copyValueOf(chars);
        System.out.println(str);
    }
}
```

**Sortie attendue** :
```
Hello
```

---

### 2. **Méthodes Non Statiques de la classe `String`**

Les méthodes **non-statiques** nécessitent une instance de la classe `String` pour être utilisées. Vous devez créer un objet `String` pour appeler ces méthodes. Voici quelques exemples :

#### Exemple 1 : `length()`
Cette méthode retourne la longueur (nombre de caractères) de la chaîne de caractères.

```java
public class ExempleStringNonStatic {
    public static void main(String[] args) {
        String message = "Bonjour";
        int length = message.length();  // Appel de la méthode non statique
        System.out.println("La longueur de la chaîne est : " + length);
    }
}
```

**Sortie attendue** :
```
La longueur de la chaîne est : 7
```

#### Exemple 2 : `charAt()`
Cette méthode retourne le caractère situé à une position spécifiée dans la chaîne.

```java
public class ExempleStringNonStatic {
    public static void main(String[] args) {
        String message = "Java";
        char character = message.charAt(2);  // Récupère le caractère à l'indice 2
        System.out.println("Le caractère à l'indice 2 est : " + character);
    }
}
```

**Sortie attendue** :
```
Le caractère à l'indice 2 est : v
```

#### Exemple 3 : `substring()`
Cette méthode retourne une sous-chaîne de la chaîne principale en fonction des indices donnés.

```java
public class ExempleStringNonStatic {
    public static void main(String[] args) {
        String message = "Bienvenue";
        String substring = message.substring(3, 7);  // Extrait de l'indice 3 à 6
        System.out.println("Sous-chaîne : " + substring);
    }
}
```

**Sortie attendue** :
```
Sous-chaîne : vens
```

#### Exemple 4 : `toLowerCase()` et `toUpperCase()`
Ces méthodes convertissent tous les caractères de la chaîne en minuscules ou en majuscules.

```java
public class ExempleStringNonStatic {
    public static void main(String[] args) {
        String message = "Java Programming";
        String lower = message.toLowerCase();  // Convertir en minuscules
        String upper = message.toUpperCase();  // Convertir en majuscules
        System.out.println("En minuscules : " + lower);
        System.out.println("En majuscules : " + upper);
    }
}
```

**Sortie attendue** :
```
En minuscules : java programming
En majuscules : JAVA PROGRAMMING
```

#### Exemple 5 : `contains()`
Cette méthode permet de vérifier si une chaîne contient une sous-chaîne spécifiée.

```java
public class ExempleStringNonStatic {
    public static void main(String[] args) {
        String message = "Java est génial!";
        boolean contains = message.contains("génial");  // Vérifie si "génial" est dans la chaîne
        System.out.println("La chaîne contient 'génial' ? " + contains);
    }
}
```

**Sortie attendue** :
```
La chaîne contient 'génial' ? true
```

---

### Résumé des différences entre les méthodes statiques et non-statiques :

- **Méthodes statiques** : 
  - Appelées sur la classe elle-même, **pas besoin d'instance**.
  - Exemples : `String.valueOf()`, `String.format()`, `String.join()`.
  
- **Méthodes non-statiques** : 
  - Appelées sur une instance de la classe `String`.
  - Exemples : `length()`, `charAt()`, `substring()`, `toLowerCase()`.


# Exercices

Todo

<!-- Semaine 2 -->


# Conversion_des_types

Le terme le plus utilisé pour la technique de conversion est « Casting ».


#### Cas 1

##### Conversion 1 : String vers les numériques
<img src="annexe/rencontre4/1.png">

##### Conversion 2 : Les numériques vers une String en utilisant la méthode valueOf()
<img src="annexe/rencontre4/2.png">

##### Conversion 3 : Les numériques vers une String en utilisant la méthode toString()
<img src="annexe/rencontre4/3.png">

##### Conversion 4 : String vers les primitifs
<img src="annexe/rencontre4/4.png">

##### Conversion 5 : Primitifs vers String
<img src="annexe/rencontre4/5.png">

##### Conversion 6 : Les primitifs vers une String en utilisant la méthode valueOf()
<img src="annexe/rencontre4/6.png">





### Automatique vs manuelle

Conversion automatique : il s’agit d’une conversion d'un type plus petit en un type plus grand

byte -> short -> char -> int -> long -> float -> double

<img src="annexe/rencontre4/7.png">

#### Cas 2

Conversion manuelle : 

il s’agit de la conversion d'un type plus grand en un type de taille plus petite. Il suffit de rajouter le casting du type voulu à droite.

double -> float -> long -> int -> char -> short -> byte
double d = 2000.23;
float f = (float)d;
long l = (long) f;

Quand on diminue la taille il y a parfois une perte d'information comme si l'on passe de float à int:
```java
    float a = 4.53F;
    System.out.println((int) a);
        
    //4
```
### Pour résumer : 

- Dans le cas d’une conversion de petit vers grand ➔ on ne fait rien.
- Dans le cas d’une conversion d’un grand vers un petit ➔ il faut « Caster » la partie droite en type du petit.



## Exercices

TODO


# Scanner

Attention, les réels (flottants) s'écrivent avec une virgule dans le terminal parce que nous avons la configuration canadienne....

```java 

Scanner scanner = new Scanner(System.in);

System.out.println("Veuillez entrer votre nom: ");
String nom = scanner.nextLine();

System.out.println("Veuillez entrer votre prénom: ");
String prenom = scanner.nextLine();

System.out.println("Veuillez entrer votre solde bancaire: ");
double solde = scanner.nextDouble();

System.out.println("Veuillez entrer votre age: ");
int age = scanner.nextInt();

System.out.println("Veuillez entrer si vous avez foid ou non: ");
boolean froid = scanner.nextBoolean();

System.out.println(nom + prenom + solde + age + froid);
		
```

		

# Exercices

TODO


# Listes

Une liste est une structure de données. Elle permet d'enregistrer des données dans un tableau. Elle est accompagnées de méthodes permettant de manipuler ce tableau plus facilement.

Une liste est une structure de données, donc c'est une manière d'enregistrer des données. Il n'existe donc pas seulement une seule classe qui est une liste. Nous utiliseront dans le cadre du cours la classe ArrayList

```java
import java.util.ArrayList; // Nous devons l'importer pour pouvoir l'utiliser
```

Elle s'utilise comme suit:

```java 
ArrayList<String> animaux = new ArrayList<String>(); 
```

\<String\> : indique le type de données qui sera contenu dans cette liste. Ce peut être n'importe quel type ou classe.

animaux : Le nom de la liste créé dans cet exemple.

### Exemple 1

Créez une liste vide de String nommée animal.

## Ajouter des éléments

Pour ajouter un éléments à la fin de la liste il faut simplement faire 
```java
animaux.add("lion");

//On peut le faire plusieurs fois 

animaux.add("tigre");
animaux.add("mouton");
```

## Accéder à un élément

Pour accéder à un élément il suffi de savoir son index et d'utiliser la méthode get(index).

```java
animaux.get(1);
//tigre
```

## Modifier un élément
La méthode set(index, valeur) nous permet de modifier l'élément qui se trouve à index par une valeur

```java
animaux.set(1,"tigresse");
//["lion","tigresse","mouton"]
```

## Supprimer un élément

La méthode remove(index) permet de retirer l'élément à l'index.

```
animaux.remove(1);
//["lion","mouton"]
```

## Retirer tous les éléments

```java 
animaux.clear()
```

## size()
Permet de savoir la longuer actuel de la liste

```java
animaux.size();
```

## Trier

 Collections.sort(liste);

 Ceci modifie la liste et ne renvoi rien donc pour l'utiliser on fait ainsi

 ```java
 for (String val : animaux) {
    System.out.print(val + " ");
}
// lion tigre mouton
Collections.sort(animaux);
for (String i : animaux) {
    System.out.println(i);
}
// lion mouton tigre

 ```

## Pourquoi l'ArrayList

- **Dynamique** : Une ArrayList peut automatiquement ajuster sa taille lorsqu'un élément est ajouté ou supprimé, contrairement à un tableau qui a une taille fixe définie à sa création.
- **Type générique** : Elle peut contenir des éléments de n'importe quel type d'objet, et le type des éléments peut être défini lors de la déclaration de l'ArrayList (par exemple, `ArrayList<String>` pour une liste de chaînes de caractères).
- **Indexation** : Comme un tableau, une ArrayList permet un accès direct aux éléments via un index, ce qui signifie que l'accès à un élément se fait en temps constant (O(1)).

### Avantages de l'ArrayList par rapport aux tableaux

1. **Taille dynamique** :
   - Les tableaux ont une taille fixe qui doit être spécifiée à leur création. Une fois définie, la taille du tableau ne peut pas être modifiée sans recréer un nouveau tableau.
   - En revanche, l'ArrayList peut ajuster sa taille automatiquement au fur et à mesure que des éléments sont ajoutés ou supprimés, ce qui simplifie la gestion de collections dont la taille peut changer pendant l'exécution du programme.

2. **Ajout et suppression d'éléments** :
   - Dans un tableau, l'ajout ou la suppression d'un élément peut nécessiter la création d'un nouveau tableau et la copie des éléments existants, ce qui peut être coûteux en termes de performance.
   - Dans une ArrayList, ajouter un élément est généralement très simple, avec des méthodes comme `add()` qui permettent d'ajouter facilement un élément à la fin. La suppression d'un élément se fait aussi facilement avec la méthode `remove()`, et la liste se réorganise automatiquement pour combler le vide.

3. **Facilité d'utilisation** :
   - Les ArrayLists offrent un certain nombre de méthodes pratiques comme `add()`, `remove()`, `get()`, `set()`, etc., ce qui simplifie considérablement les opérations courantes sur les collections.
   - Les tableaux, quant à eux, n'ont pas ces méthodes intégrées et nécessitent souvent des manipulations manuelles pour effectuer des opérations comme l'ajout ou la suppression.

4. **Pas de gestion manuelle de la taille** :
   - Avec les tableaux, il faut constamment être conscient de la taille et des limites du tableau, ce qui peut entraîner des erreurs si la taille est mal gérée.
   - L'ArrayList se charge automatiquement de la gestion de la taille, ce qui permet aux développeurs de se concentrer sur la logique métier sans se soucier de la taille sous-jacente.

5. **Performance et réallocation automatique** :
   - Bien que les ArrayLists aient des coûts de réallocation de mémoire lorsque la taille dépasse la capacité actuelle, ces réallocations sont généralement optimisées (en doublant la capacité du tableau interne).
   - Un tableau, en revanche, peut nécessiter une gestion manuelle complexe pour effectuer une réallocation de mémoire si la taille initiale est insuffisante.

### Inconvénients de l'ArrayList par rapport aux tableaux

1. **Moins performant pour les accès aléatoires dans certains cas** :
   - Si la taille de l'ArrayList reste relativement petite ou ne change pas fréquemment, l'utilisation d'un tableau peut être plus efficace, car les tableaux sont des structures de données plus simples.
   
2. **Utilisation de plus de mémoire** :
   - Une ArrayList utilise un tableau interne pour stocker les éléments. Ce tableau est redimensionné de manière exponentielle à mesure que de nouveaux éléments sont ajoutés, ce qui peut entraîner une utilisation supplémentaire de mémoire par rapport à un tableau fixe de taille bien définie.

### Exemple de code avec ArrayList :

```java
import java.util.ArrayList;

public class ExempleArrayList {
    public static void main(String[] args) {
        // Création d'une ArrayList
        ArrayList<String> liste = new ArrayList<>();
        
        // Ajout d'éléments
        liste.add("Java");
        liste.add("Python");
        liste.add("C++");
        
        // Accès aux éléments
        System.out.println(liste.get(0));  // Affiche "Java"
        
        // Modification d'un élément
        liste.set(1, "JavaScript");
        
        // Suppression d'un élément
        liste.remove(2);
        
        // Affichage de la liste
        System.out.println(liste);
    }
}
```

