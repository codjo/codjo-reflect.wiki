** Classe **AbstractCollector*
{quote}
```
package com.agf.reflect.collect;
...
class AbstractCollector {...
```

Méthodes:
{table}
|```**AbstractCollector**()```|Constructeur|
|```protected java.util.Iterator **newIteratorForPath**(java.lang.String path)                              throws java.io.IOException```|Retourne un itérateur adapté pour le chemin specifié.|
|```static java.lang.String **determinePathFrom**(java.lang.Class aClass)```|Determine le chemin contenant la definition de la classe.|
|```static java.lang.String[[]] **parseClassPath**()```|Parse le ```CLASS_PATH```, et le decoupe dans un tableau de String.|
|```static java.lang.String[[]] **parsePath**(java.lang.String classPath)```|Parse La String contenant une liste de chemin, et le decoupe dans un tableau de String.|
|```static java.lang.String **toClassFile**(java.lang.Class aClass)```|Retourne le nom du fichier contenant la définition de la classe. \\ \\ (ex : "```/java/lang/String.class```")|
{table}
{quote}
\\
** Classe **ClassCollector*
{quote}
```
package com.agf.reflect.collect;
...
public class ClassCollector extends AbstractCollector {...
```

Collecteur de classe.

Cette classe permet de scanner le ```CLASS_PATH``` (ou une partie) pour collecter les classes qui respecte les filtres de collecte.

Exemple d'utilisation, ce code retourne seulement les classes du package ```java.lang``` :

```
ClassCollector collector = new ClassCollector();
collector.addClassFilter(new PackageFilter("java.lang", false));
Class[[]] javaLangClasses = collector.collect();
```

Méthodes:
{table}
|```**ClassCollector**()```|Constructeur par défaut.|
|```**ClassCollector**(java.lang.Class fromPath)```|Constructeur permettant de réduire le chemins de collecte au chemin contenant la classe fromPath.|
|```void **addClassFilter**(ClassFilter cf)```|Ajoute un filtre de collecte.|
|```java.lang.Class[[]] **collect**()```|Retourne toutes les classes se trouvant dans le chemin de recherche et respectant les filtres.|
{table}
{quote}
\\

** Classe **ResourceCollector*
{quote}
```
package com.agf.reflect.collect;
...
public class ResourceCollector extends AbstractCollector {...
```

Cette classe permet de scanner le ```CLASS_PATH``` (ou une partie) pour collecter les resources qui respectent les filtres de collecte. 

Exemple d'utilisation, ce code retourne seulement les images du packages java.lang : 
```
ResourceCollector collector = new ResourceCollector();
collector.addResourceFilter(new PackageFilter("/java/lang", false));
String[[]] javaLangClasses = collector.collect();
```

Constructeurs:
{table}
|```**ResourceCollector**()```|Constructeur par défaut. Recherche dans tous le ```CLASS_PATH```.|
|```**ResourceCollector**(java.lang.Class fromPath)```|Constructeur permettant de réduire le chemins de collecte au chemin contenant la classe ```fromPath```.|
{table}

Méthodes
{table}
|```void **setExcludeClassFile**(boolean exclude)```||
|```void **addResourceFilter**(ResourceFilter cf)```|Ajoute un filtre de collecte.\\ \\Paramètres: ```cf``` - Le ClassFilter à ajouter.|
|```java.lang.String[[]] **collect**()\\throws java.io.IOException```|Retourne toutes les resources se trouvant dans le chemin de recherche et respectant les filtres.|
{table}
{quote}
\\

