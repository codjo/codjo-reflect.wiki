\\
** Interface **ClassFilter*
{quote}
```
package com.agf.reflect.collect;
...
public interface ClassFilter {...
```

Filtre de classe. Cette interface permet de limiter les classes selectionnées par le ```ClassCollector```. 

Méthodes:
{table}
|```boolean **accept**(java.lang.String fullClassName)\\throws java.lang.ClassNotFoundException```|Retourne ```true``` si le filtre accepte la classe designé par le paramètre ```fullClassName```.|
{table}
{quote}
\\

** Interface **ResourceFilter*
{quote}
```
package com.agf.reflect.collect;
...
public interface ResourceFilter{...
```

Filtre de classe. Cette interface permet de limiter les ressources selectionnées par le ```ResourceCollector```. 

Méthodes:
{table}
|```boolean **accept**(java.lang.String resourcePath)```|Retourne ```true``` si le filtre accepte la ressource designée par le paramètre ```resourcePath```.|
{table}
{quote}
\\

** Classe **DirectoryFilter*
{quote}
```
package com.agf.reflect.collect;
...
public class DirectoryFilter implements ResourceFilter {...
```
Filtre de ressource par répertoire et sous-répertoire (optionnel). 

Constructeurs:

{table}
|```public **DirectoryFilter**(java.lang.String folderName)```|```folderName``` - Nom de repertoire accepté (ex: ```"/java/lang"```)|
|```public **DirectoryFilter**(java.lang.String folderName, boolean includeSubFolder)```|```folderName``` - Nom de repertoire accepté (ex: ```"/java/lang"```)\\ \\ ```includeSubFolder``` - booléen permettant d'indiquer la prise en compte des sous-répertoire \\ \\Ce constructeur envoie une exception ```IllegalArgumentException``` si ```folderName``` est incorrect|
{table}

Méthodes:
{table}
|```public boolean **accept**(java.lang.String fullResourceName)```|Retourne ```true``` si le filtre accepte la ressource designée par ```fullResourceName```.|
{table}
{quote}
\\

** Classe **ExcludeFilter*
{quote}
```
package com.agf.reflect.collect;
...
public class ExcludeFilter implements ClassFilter, ResourceFilter {...
```
Filtre de classe par exclusion d'une classe, ou d'une ressource. 

Constructeurs:

{table}
|```**ExcludeFilter**(java.lang.Class excludedClass)```|
|```**ExcludeFilter**(java.lang.String excludedResources)```|
{table}

Méthodes:
{table}
|```boolean **accept**(java.lang.String fullClassName)```|Retourne ```true``` si le filtre accepte la classe designée par ```fullClassName```.|
{table}
{quote}
\\

** Classe **ImageFilter*
{quote}
```
package com.agf.reflect.collect;
...
public class ImageFilter implements ResourceFilter {...
```
Filtre de ressource des images.

Constructeurs:
{table}
|```**ImageFilter**()```|
{table}

Méthodes:
{table}
|```boolean accept(java.lang.String fullResourceName)```|Retourne ```true``` si le filtre accepte la ressource designé par ```fullResourceName```|
{table}

{quote}
\\

** Classe **InheritanceFilter*
{quote}
```
package com.agf.reflect.collect;
...
public class InheritanceFilter implements ClassFilter{...
```
Filtre de classe par héritage.

Constructeurs:
{table}
|```**InheritanceFilter**(java.lang.Class rootClass)```|```rootClass``` - Classe / Interface racine|
|```**InheritanceFilter**(java.lang.Class rootClass, boolean withAbstractClasses)```|```rootClass``` - Classe / Interface racine \\ \\ ```withAbstractClasses``` - indique si les classes abstraite sont filtrées|
{table}

Méthodes:
{table}
|```boolean **accept**(java.lang.String fullClassName) throws java.lang.ClassNotFoundException```|Retourne ```true``` si le filtre accepte la ressource designé par ```fullResourceName```|
{table}

{quote}


** Classe **PackageFilter*
{quote}
```
package com.agf.reflect.collect;
...
public class PackageFilter implements ClassFilter {...
```
Filtre de classe par package et sous-package (optionnel). 

Constructeurs:
{table}
|```**PackageFilter**(java.lang.String packageName)```|```packageName``` - Nom de package accepté (ex: "```java.lang```")|
|```**PackageFilter**(java.lang.String packageName, boolean includeSubPackage)```)}}|```packageName``` - Nom de package accepté (ex: "```java.lang```") \\ \\ ```includeSubPackage``` - indique si les sous-packages sont pris en compte \\ \\Ce constructeur envoit une exception ```IllegalArgumentException``` si ```packageName``` est nul |
{table}

Méthodes:
{table}
|```boolean **accept**(java.lang.String fullClassName)```|Retourne ```true``` si le filtre accepte la classe designée par ```fullClassName```|
{table}

{quote}
