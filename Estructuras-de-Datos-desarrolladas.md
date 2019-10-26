# Árboles binarios 
Los árboles binarios son estructuras en las cuales los nodos se conectan de manera que hay hijos izquierdos y derechos. En este tipo de árboles un nodo no puede tener más de dos hijos y en todo caso, alguno de sus hijos puede ser que apunte a nulo, es porque solo tiene un hijo o bien, puede que no tenga hijos, a estos nodos se les llama hojas, pues son los nodos donde finaliza esa rama del árbol.

Para el proyecto, el árbol se utilizó para guardar las palabras de los documentos que se cargaban a la plataforma una vez que se seleccionaba la opción de buscar una palabra dentro de los documentos. Una vez que todas las palabras se añadían al árbol, se utiliza este elemento para realizar los algoritmos de ordenamiento para la estructuración de los documentos de acuerdo a lo requerido.
 
Es importante mencionar que para guardar las palabras de los documentos, esto se hacía por medio de un método que comparaba lexicográficamente las palabras, de manera que se aseguraba que una palabra que, alfabéticamente, era menor que otra, lo acomodaría en el árbol de acuerdo a su referencia. El padre del árbol sería la primera palabra que se leería en el primer documento cargado, y las demás palabras se acomodarían lexicográficamente de acuerdo a este. 

Cabe destacar que, si hay una palabra repetida en los documentos, esta palabra se guardará en una lista enlazada(tipo de estructura de datos que se explica posteriormente) nombrada como lista de ocurrencias. 


#
# Listas enlazadas
Las listas enlazadas son otro tipo de estructuras de datos en donde los nodos se enlazan entre sí mediante punteros, al siguiente o al anterior. La lista utilizada fue doblemente enlazada, esto quiere decir, que las listas sí podían recorrerse por medio de los punteros hacia delante o hacia atrás. 

Las listas enlazadas se utilizaron para almacenar datos cuando una palabra se repetía en un documento. Es importante mencionar que cada palabra tiene una lista enlazada asociada, y si la palabra se repetía se añadiría en la lista de ocurrencias de la palabra.

Esta lista almacena la información asociada al documento en el que se encontraba la palabra como el url del archivo en la computadora y la línea del documento donde se encontraba. Esta lista de ocurrencias fue la que se utilizaba para poder desarrollar los algoritmos de ordenamiento desarrollados en el apartado del trabajo de algoritmos de ordenamiento. 

#