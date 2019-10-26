# QuickSort
Este es un algoritmo de ordenamiento considerado uno de los algoritmos más eficientes(en la mayoría de los casos) para ordenar elementos de una lista. Este algoritmo consiste en hacer particiones de la lista recursivamente hasta que esté ordenada. El algoritmo toma un elemento de la lista(no importan la posición del elemento, es decisión del programador escoger de donde se tomará el pivote, por convención es del centro) que será el pivote, y busca elementos mayores que el pivote a la izquierda(con un puntero que inicia a la izquierda) de la lista y a la derecha(con un puntero que inicia a la derecha) de la lista los elementos que sean menores y los intercambia, de manera que a la izquierda los elementos que quedan son menores y a la derecha mayores. Cuando los punteros izquierda y derecha se cruzan es cuando se hace la partición de la lista recursiva hasta que se haya ordenado por completo.

En el proyecto este algoritmo fue utilizado para ordenar los documentos una vez que se buscaba una palabra, de acuerdo al nombre del archivo. El nombre del documento se obtiene mediante su búsqueda por medio del url del documento(que se encuentra almacenado en la lista de ocurrencias de la palabra) y después se hace una comparación lexicográfica entre los nombres de los diferentes documentos existentes y se re-acomodan. 

#

# BubbleSort
El BubbleSort es otro algoritmo de ordenamiento menos eficiente que el quickSort. El algoritmo recorre todo el arreglo comparando cada uno de los elementos con el elemento siguiente e intercambiándolos en caso de ser necesario. Al finalizar este proceso, el elemento mayor queda ubicado en la última posición de arreglo, mientras que todos los elementos menores han "ascendido" una posición. El proceso se continúa repitiendo nuevamente desde la posición inicial del arreglo hasta que cada elemento se encuentre en su posición correcta.

En el proyecto este algoritmo se utilizó para ordenar los documentos cargados mediante su fecha de modificación, la cual se obtiene con un método que carga la diferencia de tiempo entre el actual y en el que fue editado el documento. Esta fecha igualmente se obtiene mediante el url almacenado en la lista de ocurrencias de la palabra y una vez obtenida la fecha, se hace una comparación con el BubbleSort que hace el ordenamiento de menor a mayor.

# 

# RadixSort

El RadixSort es un algoritmo de ordenamiento que ordena números enteros analizando sus dígitos de forma individual. Como los enteros pueden representar cadenas de caracteres (como nombres o fechas) se puede decir que radix sort no está limitado sólo a los enteros. Este algoritmo ordena los elementos la cantidad de veces de dígitos que tenga el número con mayor cantidad de dígitos, por lo que si el número tiene muchos dígitos el algoritmo se puede volver sumamente ineficiente. 

Este algoritmo fue utilizado en el proyecto para ordenar los documentos de acuerdo a la cantidad de bytes de estos documentos, de igual manera los ordena ascendentemente y los bytes del documento se obtienen como se explicoó en los algoritmos anteriores. 

#