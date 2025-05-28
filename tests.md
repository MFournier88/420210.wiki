# Tache
```java
System.out.println("\n\n\n###############################          Test pour Tache          ###############################\n\n");
        
// Affichage

Tache t1 = new Tache("Préparer la présentation", "Créer les slides PowerPoint.", 10);
Tache t2 = new Tache("Installer l'environnement", "Configurer les outils de développement.",6);

System.out.println(t1);
System.out.println(t2);


System.out.println();
System.out.println();
t1.travailler(-1);
System.out.println();
System.out.println();
System.out.println();

t1.travailler(5);
t2.travailler(4);

System.out.println(t1);
System.out.println(t2);

t1.travailler(5);
t2.travailler(1);

System.out.println();

System.out.println(t1.toString() + "La tâche est : " + t1.getEtat());
System.out.println(t2.toString() + "La tâche est : " + t2.getEtat());
```
## Sortie attendue :

```
###############################          Test sur Tache          ###############################


Préparer la présentation                                    Temps restant estimé : 10h
                Créer les slides PowerPoint.

Installer l'environnement                                   Temps restant estimé : 6h
                Configurer les outils de développement.



Erreur : le nombre d'heures travaillées ne peut être négatif ou égal à 0



Préparer la présentation                                    Temps restant estimé : 5h
                Créer les slides PowerPoint.

Installer l'environnement                                   Temps restant estimé : 2h
                Configurer les outils de développement.


Préparer la présentation                                    Temps restant estimé : 0h
                Créer les slides PowerPoint.
La tâche est : FAIT
Installer l'environnement                                   Temps restant estimé : 1h
                Configurer les outils de développement.
La tâche est : EN_ATTENTE
```

# TacheAvecDate

```java
System.out.println("\n\n\n###############################          Test sur TacheAvecDate          ###############################\n\n");
TacheAvecDate t3 = new TacheAvecDate("Soumettre la version bêta", "Envoyer la version à l'equipe QA.", 12, LocalDateTime.now().plusDays(2));
TacheAvecDate t4 = new TacheAvecDate("Faire la demo", "Presenter la demo au client.", 2, LocalDateTime.now().plusSeconds(80000));
TacheAvecDate t5 = new TacheAvecDate("Evaluer les risques", "Faire une analyse des risques projet.",4, LocalDateTime.now().plusDays(3));

System.out.println(t3);
System.out.println(t4);
System.out.println(t5);


System.out.println(t3.getNiveauUrgence());
System.out.println(t4.getNiveauUrgence());
System.out.println(t5.getNiveauUrgence());

System.out.println("-------------  MAJ  -------------");

t3.majNiveauUrgence();
t4.majNiveauUrgence();
t5.majNiveauUrgence();

System.out.println(t3.getNiveauUrgence());
System.out.println(t4.getNiveauUrgence());
System.out.println(t5.getNiveauUrgence());
```
## Sortie attendue :

```
###############################          Test sur TacheAvecDate          ###############################


Soumettre la version bêta                                   Temps restant estimé : 12h
                Envoyer la version à l'equipe QA.
                Jours restants : 2

Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 0

Evaluer les risques                                         Temps restant estimé : 4h
                Faire une analyse des risques projet.
                Jours restants : 3

0
0
0
-------------  MAJ  -------------
6
2
1
```

# Tableau

```java
System.out.println("\n\n\n###############################          Test Tableau         ###############################\n\n");
        
Tableau tableau = new Tableau();

tableau.addTache("Soumettre la version bêta", "Envoyer la version à l'equipe QA.", 9, LocalDateTime.now().plusDays(2).plusSeconds(10));
tableau.addTache("Evaluer les risques", "Faire une analyse des risques projet.", 4, LocalDateTime.now().plusDays(2));
tableau.addTache("Tâche oubliee", "Ancienne tâche non faite.", 4, LocalDateTime.now().minusYears(1).plusDays(1));
tableau.addTache("Faire la demo", "Presenter la demo au client.", 2, LocalDateTime.now().plusDays(5));

System.out.println(tableau);

System.out.println(tableau.getTacheParNom("Soumettre la version bêta").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Evaluer les risques").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Tâche oubliee").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Faire la demo").getNiveauUrgence());
tableau.travaillerSurUneTache("Evaluer les risques",4);

System.out.println("Mise à jour!\n");

tableau.majNiveauUrgence();

System.out.println(tableau);
System.out.println(tableau.getTacheParNom("Soumettre la version bêta").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Evaluer les risques").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Tâche oubliee").getNiveauUrgence());
System.out.println(tableau.getTacheParNom("Faire la demo").getNiveauUrgence());

System.out.println("--- getTacheParNom ---");

System.out.println(tableau.getTacheParNom("Faire la demo"));


System.out.println();
tableau.retirerTache("Harry Potter");
tableau.retirerTache("Faire la demo");

System.out.println();
System.out.println(tableau);
```

## Sortie attendue

```
###############################          Test Tableau         ###############################


-------------------- EN_ATTENTE --------------------
Evaluer les risques                                         Temps restant estimé : 4h
                Faire une analyse des risques projet.
                Jours restants : 1

Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 4

Soumettre la version bêta                                   Temps restant estimé : 9h
                Envoyer la version à l'equipe QA.
                Jours restants : 2

Tâche oubliee                                               Temps restant estimé : 4h
                Ancienne tâche non faite.
                Jours restants : -364


0
0
0
0
Mise à jour!

-------------------- EXPIRE --------------------
Tâche oubliee                                               Temps restant estimé : 4h
                Ancienne tâche non faite.
                Jours restants : -364

-------------------- EN_ATTENTE --------------------
Soumettre la version bêta                                   Temps restant estimé : 9h
                Envoyer la version à l'equipe QA.
                Jours restants : 2

Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 4

-------------------- FAIT --------------------
Evaluer les risques                                         Temps restant estimé : 0h
                Faire une analyse des risques projet.
                Jours restants : 1


4
0
0
0
--- getTacheParNom ---
Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 4


Retrait impossible, car aucune tâche portant ce nom n'a été trouvée

-------------------- EXPIRE --------------------
Tâche oubliee                                               Temps restant estimé : 4h
                Ancienne tâche non faite.
                Jours restants : -364

-------------------- EN_ATTENTE --------------------
Soumettre la version bêta                                   Temps restant estimé : 9h
                Envoyer la version à l'equipe QA.
                Jours restants : 2

-------------------- FAIT --------------------
Evaluer les risques                                         Temps restant estimé : 0h
                Faire une analyse des risques projet.
                Jours restants : 1

```

# Test Final

```java
System.out.println("\n\n\n###############################          Test Final         ###############################\n\n");



Tableau tableauFinal = new Tableau();



// Taches
tableauFinal.addTache("Analyser les besoins", "Recueillir les besoins des utilisateurs.", 7);
tableauFinal.addTache("Organiser la reunion", "Planifier une reunion de projet.", 4);
tableauFinal.addTache("Organiser la reunion", "Planifier une reunion de projet.", 4);
tableauFinal.addTache("Ecrire les tests", "Creer des tests unitaires.", 2); 
tableauFinal.addTache("Faire le diagramme UML", "Concevoir les diagrammes de classes.", 4);

// Taches avec limite
tableauFinal.addTache("Soumettre la version bêta", "Envoyer la version à l'equipe QA.", 9, LocalDateTime.now().plusHours(400));
tableauFinal.addTache("Faire la demo", "Presenter la demo au client.", 2, LocalDateTime.now().plusHours(4));
tableauFinal.addTache("Evaluer les risques", "Faire une analyse des risques projet.", 4, LocalDateTime.now().plusDays(2));
tableauFinal.addTache("Tâche oubliee", "Ancienne tâche non faite.", 4, LocalDateTime.now().minusYears(1).plusDays(1));
tableauFinal.addTache("Corriger le bug critique", "Resoudre le problème en production.", 4, LocalDateTime.now().minusDays(45));
tableauFinal.addTache("Corriger le bug critique", "Resoudre le problème en production.", 4, LocalDateTime.of(2024,6,28,12,0,0));




// Affichage
System.out.println("\n\n   #################################   Avant la maj  #############################\n\n");
System.out.println(tableauFinal);

// Actions
tableauFinal.majNiveauUrgence();
tableauFinal.travaillerSurUneTache("Evaluer les risques", 10000);
tableauFinal.travaillerSurUneTache("Faire le diagramme UML", 3);
tableauFinal.travaillerSurUneTache("Analyser les besoins", 7);

System.out.println("\n\n   #################################   Après la maj  #############################\n\n");
System.out.println(tableauFinal);
```

## Sortie attendue

```
###############################          Test Final         ###############################


Impossible d'ajouter cette tâche, car une autre tâche porte le même nom
Impossible d'ajouter cette tâche, car une autre tâche porte le même nom


   #################################   Avant la maj  #############################


-------------------- EN_ATTENTE --------------------
Analyser les besoins                                        Temps restant estimé : 7h
                Recueillir les besoins des utilisateurs.

Corriger le bug critique                                    Temps restant estimé : 4h
                Resoudre le problème en production.
                Jours restants : -45

Ecrire les tests                                            Temps restant estimé : 2h
                Creer des tests unitaires.

Evaluer les risques                                         Temps restant estimé : 4h
                Faire une analyse des risques projet.
                Jours restants : 1

Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 0

Faire le diagramme UML                                      Temps restant estimé : 4h
                Concevoir les diagrammes de classes.

Organiser la reunion                                        Temps restant estimé : 4h
                Planifier une reunion de projet.

Soumettre la version bêta                                   Temps restant estimé : 9h
                Envoyer la version à l'equipe QA.
                Jours restants : 16

Tâche oubliee                                               Temps restant estimé : 4h
                Ancienne tâche non faite.
                Jours restants : -364




   #################################   Après la maj  #############################


-------------------- EXPIRE --------------------
Corriger le bug critique                                    Temps restant estimé : 4h
                Resoudre le problème en production.
                Jours restants : -45

Tâche oubliee                                               Temps restant estimé : 4h
                Ancienne tâche non faite.
                Jours restants : -364

-------------------- EN_ATTENTE --------------------
Faire la demo                                               Temps restant estimé : 2h
                Presenter la demo au client.
                Jours restants : 0

Ecrire les tests                                            Temps restant estimé : 2h
                Creer des tests unitaires.

Faire le diagramme UML                                      Temps restant estimé : 1h
                Concevoir les diagrammes de classes.

Organiser la reunion                                        Temps restant estimé : 4h
                Planifier une reunion de projet.

Soumettre la version bêta                                   Temps restant estimé : 9h
                Envoyer la version à l'equipe QA.
                Jours restants : 16

-------------------- FAIT --------------------
Analyser les besoins                                        Temps restant estimé : 0h
                Recueillir les besoins des utilisateurs.

Evaluer les risques                                         Temps restant estimé : 0h
                Faire une analyse des risques projet.
                Jours restants : 1    
```