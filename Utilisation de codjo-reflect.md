##Package **```com.agf.reflect.collect```**

{div:style=padding:0 0 0 1em;}
Le package ```reflect``` permet de rechercher un ensemble de classes ou de ressource (image, etc.) contenue dans le ```CLASS_PATH``` avec des critères de recherche.

Ce package permet ainsi de rechercher un ensemble de classes en fitrant par package, par héritage ou par exclusion d'une classe. La recherche s'effectue en itérant sur un répértoire et/ou sur un jar. 

Les classes de ce package sont répertoriées en 3 catégories:

    - Les [[collecteurs|codjo-reflect - Package collect - Composants de type Collecteurs]] : ils permettent de collecter dans le classpath ```ClassCollector```.
    - Les [[filtres|codjo-reflect - Package collect - Composants de type Filtres]] : ils permettent de trier les classes et implémentent l'interface ```ClassFilter```.
    - Les [[itérateurs|codjo-reflect - Composants de type Iterateurs]] : ils permettent de parcourir les classes dans un environnement donné (répertoire, jar). 
\\ \\ \\

#### Exemple d'utilisation
{div}

{div:style=padding:0 0 0 2em;}
Dans cet exemple, on crée un collecteur de classe qui va charger les classes du projet Orbis qui sont sérialisables. On met donc en place 2 filtres (un filtre d'héritage et un filter de package).

```
ClassCollector collector = new ClassCollector();
collector.addClassFilter(new PackageFilter("com.agf.orbis", true));
collector.addClassFilter(new InheritanceFilter("java.io.Serializable"));
Class[[]] javaLangClasses = collector.collect();
```

\\
{quote}
**Note**
\\ \\
On peut imaginer de rajouter des critères de sélection des classes. Il suffit pour cela d'implémenter l'interface ```ClassFilter```.
{quote}
{div}


##Package **```com.agf.reflect.util```**

{div:style=padding:0 0 0 1em;}
Le package ```util``` contient la classe utilitaire ```ReflectHelper``` contenant des méthodes utilitaires pour faciliter l'uitilisation de la réflection sur une classe particulière.
{div}