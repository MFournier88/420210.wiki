
## 🧾 Énoncé : Système de gestion des commandes en cuisine
![img](./image-2.png)
### 🎯 **Objectif**

Vous devez modéliser et implémenter un système de gestion de commandes pour une cuisine professionnelle. Ce système doit permettre de suivre les plats à préparer, les dépendances entre commandes (ex: on ne peut assembler un burger que si le steak est cuit), les priorités, ainsi que les limites de temps pour certains plats sensibles (ex: soupe chaude, frites croustillantes).

---

### 📚 **Contexte**

Chaque commande à la cuisine correspond à une tâche précise, comme "Toaster le pain" ou "Cuire le steak". Certaines commandes peuvent dépendre d’autres (ex: on ne peut pas assembler un burger si le steak n’est pas prêt). D’autres commandes sont sensibles au temps (ex: une soupe doit être servie dans les 10 prochaines secondes).

Commande.priorite : de 1 à 5 où 1 est le plus urgent et 5 le moins urgent. 

Commande.preRequis : Définie, s'il y a lieu, la commande qui précède  obligatoirement celle-ci.

Commande.mettreAJourEtatPriorite : Ne fais rien

Commande.marquerServie : Change l'état de la commande pour servie, mais ne doit pas le faire si le prérequis n'est pas servie. Si la commande ne peut être servie, affiche un message d'erreur(fiez-vous à la sortie attendue).

Commande.toString : fiez-vous à la sortie attendue


CommandeAvecLimite.mettreAJourEtatPriorite : Si la dateLimite est dépassé, modifie l'état pour EXPIREE. Si le temps en minute avant la dateLimite est plus petit que la priorité, modifie la priprité pour être égal au temps avant la dateLmite en minute.


CommandeAvecLimite.toString : fiez-vous à la sortie attendue



## Représentation graphique

![alt text](image.png)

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

}
```

### Sortie attendue

Remarque : Vous n'aurez pas les mêmes heures, car le code utilise l'heure actuelle.

```
-----------------------------  EXPIREE  -----------------------------
#7     Livrer la commande #123                             Priorité: 1
                Client pressé.
                À servir avant: 2025-05-12T20:19:46.183899656
-----------------------------  EN_COURS  -----------------------------
#5     Servir la soupe                                     Priorité: 1
                Doit être servie chaude.
                À servir avant: 2025-05-12T20:20:01.180824761
#6     Servir les frites                                   Priorité: 1
                Chaudes et croustillantes.
                À servir avant: 2025-05-12T20:19:56.183886652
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
                À servir avant: 2025-05-12T20:19:46.183899656
-----------------------------  EN_COURS  -----------------------------
#5     Servir la soupe                                     Priorité: 1
                Doit être servie chaude.
                À servir avant: 2025-05-12T20:20:01.180824761
#6     Servir les frites                                   Priorité: 1
                Chaudes et croustillantes.
                À servir avant: 2025-05-12T20:19:56.183886652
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
```