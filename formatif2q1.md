
## 🧾 Énoncé : Système de gestion des commandes en cuisine

### 🎯 **Objectif**

Vous devez modéliser et implémenter un système de gestion de commandes pour une cuisine professionnelle. Ce système doit permettre de suivre les plats à préparer, les dépendances entre commandes (ex: on ne peut assembler un burger que si le steak est cuit), les priorités, ainsi que les limites de temps pour certains plats sensibles (ex: soupe chaude, frites croustillantes).

--- 

## Représentation graphique

![alt text](image-6.png)

### Utilisation typique

```java
public static void main(String[] args) {
    Cuisine cuisine = new Cuisine();

    cuisine.ajouterCommande("Préparer la salade", "Laver et couper les légumes.", (byte) 3, null);
    cuisine.ajouterCommande("Cuire le steak", "Cuisson du steak à point.", (byte) 4, null);
    cuisine.ajouterCommande("Préparer la sauce", "Mélanger les ingrédients.", (byte) 2, null);
    cuisine.ajouterCommande("Toaster le pain", "Toaster le pain pour le burger.", (byte) 1, null);

    // Commande avec prérequis
    cuisine.ajouterCommande("Assembler le burger", "Assembler tous les éléments.", (byte) 5, 1); // steak requis

    // Commandes avec délai
    cuisine.ajouterCommande("Servir la soupe", "Doit être servie chaude.", (byte) 3, null, LocalDateTime.now().plusSeconds(10));
    cuisine.ajouterCommande("Servir les frites", "Chaudes et croustillantes.", (byte) 2, null, LocalDateTime.now().plusSeconds(5));
    
    // Commande expirée
    cuisine.ajouterCommande("Livrer la commande #123", "Client pressé.", (byte) 1, null, LocalDateTime.now().minusSeconds(5));

    cuisine.mettreAJourEtatPriorite();

    System.out.println(cuisine);


    System.out.println("################################################################");


    cuisine.marquerCommeFait(0);
    cuisine.marquerCommeFait(4);

    System.out.println(cuisine);


    System.out.println("################################################################");

    try {
        Thread.sleep(10000);
        
    } catch (Exception e) {
        // TODO: handle exception
    }
    cuisine.marquerCommeFait(5);
    cuisine.marquerCommeFait(3);
    System.out.println(cuisine);

}
```

Commande:
---

### Attributs:

- **id** : valeur unique permettant d'identifier la commande
- **nom** : nom de la commande
- **description** : description de la commande
- **priorite** : valeur de 1 à 5. 1 est le plus prioritaire et 5 le moins prioritaire.
- **preRequis** : Si une commande doit être effectué avant cette commande, elle est enregistré ici.
- **etat** : Il y a un nombre fixe d'états possibles -> expiré, en cours ou servie

### Méthodes

- **Commande** : Constructeur qui assigne une valeur à tous les attributs
- **mettreAjourEtatPriorite** : Ne fait rien
- **marquerServie** : Vérifie si le prérequis est servie, s'il ne l'est pas, un message d'erreur comme celui dans la sortie attendue, mais avec les bonnes données : "Impossible de servir #4 : dépendance non terminée → Cuire le steak". Si le prérequis est réalisé, modifie l'état à servie.
- **toString** : Se fier à la sortie attendue


CommandeAvecLimite :
---

### Attributs :

- limite : date limite à laquelle la commande doit être servie, sinon elle sera expiré.

### Méthodes :

- **mettreAJourEtatPriorite** : Vérifie si la date limite est passée(LocalDateTime.isAfter). Si elle est dépassée, ajuste l'état en conséquence. Sinon, calcul la différence en minutes entre la limite et la date actuelle(voir Duration.between et la méthode non-static de la classe Duration toMinutes). Si l'entier ajusté vers le haut de cette différence est plus petite que la priorité. Ajuste la priorité à cette valeur.

- **marquerServie** : Si la date limite est dépassée, ajuste l'état à servie et affiche le message approprié comme dans la sortie attendue : "Impossible, car la commande #5 est expirée". Sinon, fait comme une commande normale. 
- **toString** : Se fier à la sortie attendue.

Cuisine : 
---

### Attributs :

- commandes : liste des commandes dans la cuisine. La valeur initiale est une liste vide.
- prochainId : Initialisé à 0, cette valeur servira d'id pour les commandes.
- doitTrier : Attribut qui servira à optimiser le triage. Elle servira à savoir quand le trie est nécessaire afin de le faire un minimum de fois. Valeur initiale de false.

### Méthodes :

- **ajouterCommande** : méthode surchargé permettant l'ajout d'une commande à la liste. Lorsqu'une commande est ajouté, doitTrier doit enregistrer que la liste soit trier au moment opportun.

- **mettreAJourEtatPriorite** : pour toutes les commandes, mets à jour l'état.

- **marquerCommeFait** : reçoit l'id de la commande en paramètre. Essaie de mettre l'état de la commande avec cet id comme servie.

- **comparer** : Utilisé pour trier. Doit permettre de trier selon ces critères en ordre du plus important au moins important :
    - État : Expiree < En_cours < Servie
    - priorite
    - Ordre alphabétique

- **toString** : Trie s'il doit trier. Ensuite affiche les commandes selon la sortie attendue.

### Sortie attendue

Remarque : Vous n'aurez pas les mêmes heures, car le code utilise l'heure actuelle.

```
-----------------------------  EXPIREE  -----------------------------
#7     Livrer la commande #123                             Priorité: 1
                Client pressé.
                À servir avant: 2025-05-15T08:37:56.447893409
-----------------------------  EN_COURS  -----------------------------
#5     Servir la soupe                                     Priorité: 0
                Doit être servie chaude.
                À servir avant: 2025-05-15T08:38:11.444876663
#6     Servir les frites                                   Priorité: 0
                Chaudes et croustillantes.
                À servir avant: 2025-05-15T08:38:06.447880473
#3     Toaster le pain                                     Priorité: 1
                Toaster le pain pour le burger.
#2     Préparer la sauce                                   Priorité: 2
                Mélanger les ingrédients.
#0     Préparer la salade                                  Priorité: 3
                Laver et couper les légumes.
#1     Cuire le steak                                      Priorité: 4
                Cuisson du steak à point.
#4     Assembler le burger                                 Priorité: 5
                Assembler tous les éléments.

################################################################
Impossible de servir #4 : dépendance non terminée → Cuire le steak
-----------------------------  EXPIREE  -----------------------------
#7     Livrer la commande #123                             Priorité: 1
                Client pressé.
                À servir avant: 2025-05-15T08:37:56.447893409
-----------------------------  EN_COURS  -----------------------------
#5     Servir la soupe                                     Priorité: 0
                Doit être servie chaude.
                À servir avant: 2025-05-15T08:38:11.444876663
#6     Servir les frites                                   Priorité: 0
                Chaudes et croustillantes.
                À servir avant: 2025-05-15T08:38:06.447880473
#3     Toaster le pain                                     Priorité: 1
                Toaster le pain pour le burger.
#2     Préparer la sauce                                   Priorité: 2
                Mélanger les ingrédients.
#1     Cuire le steak                                      Priorité: 4
                Cuisson du steak à point.
#4     Assembler le burger                                 Priorité: 5
                Assembler tous les éléments.
-----------------------------  SERVIE  -----------------------------
#0     Préparer la salade                                  Priorité: 3
                Laver et couper les légumes.

################################################################
Impossible, car la commande #5 est expirée
-----------------------------  EXPIREE  -----------------------------
#5     Servir la soupe                                     Priorité: 0
                Doit être servie chaude.
                À servir avant: 2025-05-15T08:38:11.444876663
#7     Livrer la commande #123                             Priorité: 1
                Client pressé.
                À servir avant: 2025-05-15T08:37:56.447893409
-----------------------------  EN_COURS  -----------------------------
#6     Servir les frites                                   Priorité: 0
                Chaudes et croustillantes.
                À servir avant: 2025-05-15T08:38:06.447880473
#2     Préparer la sauce                                   Priorité: 2
                Mélanger les ingrédients.
#1     Cuire le steak                                      Priorité: 4
                Cuisson du steak à point.
#4     Assembler le burger                                 Priorité: 5
                Assembler tous les éléments.
-----------------------------  SERVIE  -----------------------------
#3     Toaster le pain                                     Priorité: 1
                Toaster le pain pour le burger.
#0     Préparer la salade                                  Priorité: 3
                Laver et couper les légumes.
```