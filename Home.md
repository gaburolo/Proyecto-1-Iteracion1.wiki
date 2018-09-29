Welcome to the Proyecto-1-Iteracion1 wiki!

**Descripción del problema**

El programa creado, posé como fin crear una biblioteca dinámica que pueda ser utilizadas por cualquier usuario, esta biblioteca, posee como fin utilizar punteros llamados Mpointer que poseen características distintas a los punteros utilizados normalmente, estos reservan espacio en memoria y además son utilizados en listas doblemente enlazadas y al igual que los demás poseen destructores.
Por otra parte, se llevara acabo la creación de un servidor multiplicate, el cual, utilizará la memoria heap para almacenar los datos (valor , dirección de memoria de los punteros); además, la infprmación del servidor viajara por medio de archivos Json.

Este programa, será construido en dos partes; una encargada de verificación del funcionamiento de los punteros, esta llevara el nombre de primer iteración, en ella se utilizarán algoritmos de ordenamiento y listas doblemente enlazadas. La otra será la del servidor en donde, se almacenara los datos de los punteros y implementara los archivos Json.

**Algoritmos de ordenamiento**

**Bublesort ** 

El Ordenación de burbuja, funciona revisando cada elemento de una lista que va a ser comparado con el siguiente, intercambiándolos de posición si están en el orden equivocado. La lista será revisada un numero (n) de veces hasta que se encuentre ordenada completamente. Este algoritmo obtiene su nombre por la forma que suben por la lista los elementos durante los intercambios, como si fueran pequeñas "burbujas". También es conocido como el método del intercambio directo. Dado que solo usa comparaciones para operar elementos, se lo considera un algoritmo de comparación, siendo uno de los más sencillos de implementa, pero de los que más tardan en realizar el ordenamiento.

El método burbuja puede trabajar de dos maneras diferentes, llevando los elementos más pequeños hacia la parte izquierda o llevando los elementos mas grandes hacia la parte derecha.


**Quicksort**

QuickSort es un algoritmo de Dividir y Conquistar. Selecciona un elemento de una lista o matriz de datos como un pivote(eje en el aque funcionara el algoritmo) y divide la lista o matriz dada alrededor del pivote seleccionado. Hay muchas versiones diferentes de quickSort que realizán la selección  de diferentes maneras.
    1. Elija siempre el primer elemento como pivote.
    2. Siempre elija el último elemento como pivote.
    3. Elige un elemento aleatorio como pivote.
    4. Elije el elemento central como pivote.
El proceso clave en quickSort es la partición. El destino de las particiones, es dada una matriz y un elemento “x” de la matriz como pivote, coloca “x” en su posición correcta en la matriz ordenada y coloca todos los elementos más pequeños (más pequeños que “x”) antes de “x”, y coloca todos los elementos mayores (mayores que “x”) después de “x”. Es importante que todo esto se realice en tiempo lineal.
InsertSort

El ordenamiento por inserción suele resultar natural para el ser humano por ejemplo,  puede usarse fácilmente para ordenar un mazo de cartas numeradas en forma arbitraria. Requiere O(n²) operaciones para ordenar una lista de(n)elementos.
Inicialmente se tiene un solo elemento, que llega a ser es un conjunto ordenado. Después, cuando hay k elementos ordenados de menor a mayor, se toma el elemento k+1 y se compara con todos los elementos ya ordenados, insertandolo cuando se encuentra un elemento menor (los elementos mayores han sido desplazados una posición a la derecha) o cuando ya no se encuentran elementos (todos los elementos fueron desplazados y este es el más pequeño).

**Estructuras de datos**

**Listas doblemente enlazadas**

una lista doblemente enlazada, es una estructura de datos que consiste en un conjunto de nodos enlazados secuencialmente. Cada nodo contiene dos campos o enlaces, que son referencias al nodo siguiente y al anterior en la secuencia de nodos y el espacio para almacenar el dato. Un enlace al nodo anterior y un enlace al nodo siguiente. El ultimo nodo apuntan a un tipo de nodo que marca el final de la lista, normalmente un nodo centinela o puntero nulo,para facilitar el recorrido de la lista. 
El doble enlace de los nodos permite recorrer la lista en cualquier dirección. Mientras que agregar o eliminar un nodo en una lista doblemente enlazada requiere cambiar más enlaces que en estas mismas operaciones en una lista enlazada simple por lo que la vuelve un poco más compleja.

**Singleton**

El patrón Singleton o instancia única es un patrón de diseño que permite restringir la creación de objetos pertenecientes a una clase o el valor de un tipo a un único objeto.
Su intención consiste en garantizar que una clase solo tenga una instancia y proporcionar un punto de acceso global a ella.
El patrón singleton se implementa creando en nuestra clase un método que crea una instancia del objeto solo si todavía no existe alguna. Para asegurar que la clase no puede ser instanciada nuevamente se regula el alcance del constructor (con modificadores de acceso como protegido o privado).
***
****