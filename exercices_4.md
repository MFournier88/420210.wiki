### Consigne générale :
Pour le problème suivant, **analysez la situation**, puis :

1. Identifiez les entités du domaine et transformez-les en **classes**.  
2. Listez les **attributs et méthodes** pertinents pour chaque classe.  
3. Décrivez les **relations entre les classes** (association, composition, héritage s’il y en a).  
4. Représentez votre solution sous forme de **diagramme de classes UML simplifié**.

---

## Sujet 1 – Gestion d’un garage automobile

Un garage souhaite une application pour gérer les **réparations de véhicules**. Chaque véhicule est lié à un **client** et possède une **marque**, un **modèle**, un **immatriculation**, et un **état de réparation** (ex. : en attente, en cours, terminé). Le **client** a un **nom** et un **numéro de téléphone**.

Le garage emploie plusieurs **mécaniciens**. Chaque réparation est assignée à un mécanicien et comprend une **description du problème**, une **liste de pièces utilisées**, une **date d’entrée** et une **date de sortie prévue**.

---

## Sujet 2 – Système universitaire

L’université doit gérer les **étudiants**, les **enseignants** et les **cours**.  
Un **étudiant** peut être inscrit à plusieurs cours. Un **cours** est enseigné par un seul **enseignant**, se déroule dans une **salle** précise et possède un **planning** (jour + horaire).  
On souhaite pouvoir afficher la liste des étudiants inscrits à chaque cours et les cours suivis par un étudiant.

---

## Sujet 3 – E-commerce : gestion des commandes

Vous devez modéliser un **site de vente en ligne**.  
On y gère :
- Des **clients**, avec leurs informations personnelles
- Des **produits**, avec un prix, un stock, une référence
- Des **commandes**, qui contiennent plusieurs produits et sont liées à un client

Chaque commande a un **statut** (en cours, expédiée, livrée), une **adresse de livraison**, et une **date de commande**.

---

## Sujet 4 – Réservation de séances de cinéma

Un cinéma projette plusieurs **films** dans différentes **salles**.  
Chaque **séance** concerne un film, a une date, une heure et une salle.  
Les **clients** peuvent réserver des **places** pour une séance donnée.  
Chaque billet est associé à un client, à une séance, et à un numéro de place. Le système doit permettre de vérifier les disponibilités.

---
