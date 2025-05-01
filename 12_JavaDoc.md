En Java, le **commentaire de méthode** sert à documenter ce que fait une méthode, ses paramètres, sa valeur de retour, et ses exceptions éventuelles. On utilise pour cela généralement des **commentaires JavaDoc** (`/** ... */`), qui peuvent ensuite être transformés automatiquement en documentation HTML avec l'outil `javadoc`.

### Exemple de commentaire de méthode Java (JavaDoc) :

```java
/**
 * Calcule la somme de deux entiers.
 *
 * @param a le premier entier
 * @param b le second entier
 * @return la somme des deux entiers
 */
public int additionner(int a, int b) {
    return a + b;
}
```

### Principaux tags JavaDoc :
- `@param` : pour chaque paramètre de la méthode
- `@return` : pour décrire la valeur retournée
- `@throws` ou `@exception` : pour décrire les exceptions levées
- `@see` : pour faire référence à d'autres classes ou méthodes
- `@deprecated` : pour signaler que la méthode ne doit plus être utilisée

### Bonnes pratiques :
- Toujours commenter l’objectif principal de la méthode en une ou deux phrases claires.Peut être plus si la méthode est compliqué, mais si elle l'est, il faut se demander si c'est nécessaire.
- Utiliser des verbes d'action à la 3e personne (ex : "Calcule", "Renvoie", "Modifie", etc.).
- Documenter tous les paramètres, le retour, et les exceptions s’il y en a.

