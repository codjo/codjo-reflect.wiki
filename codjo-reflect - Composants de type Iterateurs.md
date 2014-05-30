\\
** Classe **DirectoryIterator*
{quote}
```
package com.agf.reflect.collect;
...
class DirectoryIterator implements java.util.Iterator {
```
Iterateur sur les classes contenu dans un répertoire. 

Constructeurs:
|```**DirectoryIterator**(java.lang.String directory) throws java.io.IOException```|```directory``` - Nom du fichier objs (ex : "```D:/classes```") \\ Envoit une exception ```java.io.IOException``` si le ficher est introuvable|

Méthodes:
|```public boolean **hasNext**()```| Idem interface ```java.util.Iterator```|
|```public java.lang.Object **next**()```|Idem interface ```java.util.Iterator```|
|```public void **remove**()```| Idem interface ```java.util.Iterator```|
{quote}