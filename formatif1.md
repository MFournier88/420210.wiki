## Q1 50%

![alt text](annexe/formatifIMG2V1.png)
Fiez-vous à la représentation graphique, au psvm et à la sortie attendue pour résoudre ce problème.

### Indication supplémentaire:

Compte.deposer :

- N'ajoute le montant que s'il est positif, sinon affiche "Montant invalide".

- ajoute le montant à l'encaisse

- augmente le compteur de transaction

- Enregistre la transaction

- Si le compteur de transaction est supérieur à la limite, facture la transaction du montant prévu dans le compte. Cette facturation est simplement une nouvelle transaction.

Compte.retirer :

- Ne retire le montant que s'il reste assez d'argent en encaisse, sinon affiche "Fonds insuffisants".

- retire le montant à l'encaisse

- augmente le compteur de transaction

- Enregistre la transaction

- Si le compteur de transaction est supérieur à la limite, facture la transaction du montant prévu dans le compte. Cette facturation est simplement une nouvelle transaction.



CompteEpargne.terminerAnnee : calcul l'intérêt accumuler dans toute l'annee et effectue un dépot à la fin de l'année

CompteEpargne.calculInteretTransaction : 

Je pourrais vous demander qqch de similaire à l'examen, mais pour ajd je vous la donne.
```java
public float calculInteretTransaction(Transaction transaction){
    LocalDateTime finAnnee = LocalDateTime.of(LocalDate.of(transaction.getDateTransaction().getYear(),12,31),LocalTime.of(23, 59));
    int nbJour = finAnnee.getDayOfYear() - transaction.getDateTransaction().getDayOfYear();

    int nbJourTotal = finAnnee.getDayOfYear();

    return (float) (transaction.getMontant() * this.tauxInteret * nbJour / nbJourTotal);
}
```



```java
public static void main(String[] args) {
    // -------- Compte ÉPARGNE --------
    System.out.println("=== TEST COMPTE ÉPARGNE ===");
    CompteEpargne compteEpargne = new CompteEpargne("CE001", 0.03f);

    compteEpargne.deposer(1000, LocalDateTime.of(2025, 1, 15, 10, 0));  // 1
    compteEpargne.deposer(500, LocalDateTime.of(2025, 2, 10, 9, 0));    // 2
    compteEpargne.deposer(300, LocalDateTime.of(2025, 3, 5, 16, 30));   // 3 + frais
    compteEpargne.retirer(200, LocalDateTime.of(2025, 4, 1, 11, 0));    // 4 + frais
    compteEpargne.retirer(100, LocalDateTime.of(2025, 5, 20, 15, 0));   // 5 + frais
    compteEpargne.retirer(50, LocalDateTime.of(2025, 6, 15, 17, 45));   // 6 + frais
    compteEpargne.retirer(5000, LocalDateTime.of(2025, 7, 1, 12, 0));   // Échec attendu
    compteEpargne.deposer(5000, LocalDateTime.of(2025, 12, 1, 10, 0));    // 7 + frais

    System.out.println("\n--- Historique Compte Épargne ---");
    compteEpargne.afficheHistoriqueDesTransactions();

    System.out.println("\n--- Fin d'année - Compte Épargne ---");
    compteEpargne.terminerAnnee();

    System.out.printf("\nSolde final Compte Épargne : %.2f$\n", compteEpargne.getEncaisse());

    // -------- Compte NORMAL --------
    System.out.println("\n=== TEST COMPTE NORMAL ===");
    Compte compteNormal = new Compte("CN001");

    compteNormal.deposer(800, LocalDateTime.of(2025, 1, 5, 9, 0));      // 1
    compteNormal.deposer(400, LocalDateTime.of(2025, 1, 20, 11, 0));    // 2
    compteNormal.retirer(100, LocalDateTime.of(2025, 2, 15, 14, 0));    // 3
    compteNormal.retirer(200, LocalDateTime.of(2025, 3, 10, 16, 30));   // 4
    compteNormal.retirer(150, LocalDateTime.of(2025, 4, 25, 10, 0));    // 5
    compteNormal.retirer(100, LocalDateTime.of(2025, 6, 1, 13, 0));     // 6 + frais
    compteNormal.deposer(5000, LocalDateTime.of(2025, 12, 10, 10, 0));    // 7 + frais

    System.out.println("\n--- Historique Compte Normal ---");
    compteNormal.afficheHistoriqueDesTransactions();

    System.out.println("\n--- Fin d'année - Compte Normal ---");
    compteNormal.terminerAnnee();  // Pas d’intérêts

    System.out.printf("\nSolde final Compte Normal : %.2f$\n", compteNormal.getEncaisse());
}
```

### Sortie attendue

```
=== TEST COMPTE ÉPARGNE ===
Fonds insuffisants !

--- Historique Compte Épargne ---
2025-01-15T10:00 -       Dépot     1000.00$ -> Solde :    1000.00$
2025-02-10T09:00 -       Dépot      500.00$ -> Solde :    1500.00$
2025-03-05T16:30 -       Dépot      300.00$ -> Solde :    1800.00$
2025-03-05T16:30 -     Retrait       -5.00$ -> Solde :    1795.00$
2025-04-01T11:00 -     Retrait     -200.00$ -> Solde :    1595.00$
2025-04-01T11:00 -     Retrait       -5.00$ -> Solde :    1590.00$
2025-05-20T15:00 -     Retrait     -100.00$ -> Solde :    1490.00$
2025-05-20T15:00 -     Retrait       -5.00$ -> Solde :    1485.00$
2025-06-15T17:45 -     Retrait      -50.00$ -> Solde :    1435.00$
2025-06-15T17:45 -     Retrait       -5.00$ -> Solde :    1430.00$
2025-12-01T10:00 -       Dépot     5000.00$ -> Solde :    6430.00$
2025-12-01T10:00 -     Retrait       -5.00$ -> Solde :    6425.00$

--- Fin d'année - Compte Épargne ---
Intérêts de 54.24$ ajoutés.

Solde final Compte Épargne : 6474.24$

=== TEST COMPTE NORMAL ===

--- Historique Compte Normal ---
2025-01-05T09:00 -       Dépot      800.00$ -> Solde :     800.00$
2025-01-20T11:00 -       Dépot      400.00$ -> Solde :    1200.00$
2025-02-15T14:00 -     Retrait     -100.00$ -> Solde :    1100.00$
2025-03-10T16:30 -     Retrait     -200.00$ -> Solde :     900.00$
2025-04-25T10:00 -     Retrait     -150.00$ -> Solde :     750.00$
2025-06-01T13:00 -     Retrait     -100.00$ -> Solde :     650.00$
2025-06-01T13:00 -     Retrait       -5.00$ -> Solde :     645.00$
2025-12-10T10:00 -       Dépot     5000.00$ -> Solde :    5645.00$
2025-12-10T10:00 -     Retrait       -5.00$ -> Solde :    5640.00$

--- Fin d'année - Compte Normal ---
Aucune opération spécifique pour Compte.

Solde final Compte Normal : 5640.00$
```


## Q2 50%

Vous devez développer un système complet permettant de gérer des individus et des entreprises. 

Les individus et les entreprises doivent au minimum comporter un nom et une adresse électronique. Ces informations doivent être accessibles dès la création et pouvoir être affichées à tout moment.

Les individus possèdent, en plus des données communes, un âge et un numéro de téléphone. De leur côté, les entreprises ont un secteur d’activité ainsi qu’une adresse postale. L’affichage d’un contact doit toujours restituer l’ensemble des informations pertinentes à son type.

Le système doit permettre de centraliser la gestion de tous les contacts via un outil dédié. Cet outil doit :

- Démarrer avec aucun contact enregistré.

- Permettre l’ajout de nouveaux contacts, qu’ils soient des individus ou des entreprises. Il doit vérifier que le nom du contact est unique avant l'ajout et s'il ne l'est pas, il doit refuser l'ajout.

- Permettre l'affichage de tous les contacts enregistrés dans leur intégralité.

- Permettre la recherche d’un contact à partir de son nom exact, et en restituer les informations si trouvé.

- Offrir la possibilité de retirer un contact en se basant sur son nom, et indiquer clairement si l’opération a abouti.

La structure de votre programme doit être modulaire, claire et cohérente avec une approche orientée objet. Assurez-vous d’exploiter les mécanismes de généralisation, de spécialisation, de redéfinition comportementale, et de polymorphisme lorsqu’ils sont pertinents.

Dans votre code principal, réalisez les opérations suivantes :

Ajoutez les contacts de la sortie attendue.

Affichez tous les contacts pour vérifier la bonne intégration.

Lancez une recherche ciblée par nom et affichez le résultat.

Supprimez les contact comme dans la sortie attendue.

### Sortie attendue

```

Nom : Maxime
Age : 99
Courriel : maxime.fournier@cegepmv.ca
Tel. : 123-456-7899



Nom : Alice
Age : 28
Courriel : alice.dupont@email.com
Tel. : 514-123-4567



Nom : TechNova
Secteur d'activié : Technologie
Adresse postale : 456 rue des Érables, Montréal
Courriel : contact@technova.com



Nom : Jean
Age : 34
Courriel : jean.martin@email.ca
Tel. : 438-765-4321



Nom : Boulangerie BelleVie
Secteur d'activié : Alimentation
Adresse postale : 123 boul. Saint-Laurent, Québec
Courriel : info@bellevie.ca


--------------------------------------------


Nom : Jean
Age : 34
Courriel : jean.martin@email.ca
Tel. : 438-765-4321


--------------------------------------------


Retrait de Boulangerie BelleVie effectué avec succès


Retrait de Alice effectué avec succès


Retrait de TechNova effectué avec succès


Échec du retrait de Harry Potter

--------------------------------------------

Nom : Maxime
Age : 99
Courriel : maxime.fournier@cegepmv.ca
Tel. : 123-456-7899



Nom : Jean
Age : 34
Courriel : jean.martin@email.ca
Tel. : 438-765-4321
```