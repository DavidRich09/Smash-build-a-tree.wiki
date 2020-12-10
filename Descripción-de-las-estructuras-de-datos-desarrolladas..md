Para este proyecto, las estructuras de datos utilizadas fueron los 4 árboles con que trabaja el juego; BST, AVL, BTrees y Splay. Como la idea del juego es construir árboles, la función de mayor importancia para cada árbol fue el "insert", pero la manera en que se insertaban elementos variaba dependiendo del árbol. 

Los árboles BST permiten búsquedas de números, porque son ordenados con base en los valores de sus nodos, donde siempre se encontrarán los nodos más grandes a la derecha y los nodos más pequeños a la izquierda. Esto porque la naturaleza de los BST es que partiendo de un nodo padre, el valor de su hijo izquierdo debe ser menor que el valor del padre, el hijo derecho debe ser mayor que el valor del padre y no hay nodos con valores repetidos. Debido a esto, cuando se inserta un elemento, se necesita una función que refleje esta naturaleza.

Para el BST, la función insert(int key) suma uno al atributo "count" del árbol, el cual indica cuántos elementos el árbol tiene, y luego llama a la función insertRec(Node root, int key) donde los parámetros son la raíz del árbol y el elemento que se desea insertar. 
```
void insert(int key)  
    {  
        count++;
        root = insertRec(root, key);
    }
```

De aquí, si la raíz del árbol es vacía, entonces el elemento se convierte en la raíz, y si la raíz no es vacía, insertRec va a ir comparando el valor del elemento con el valor de la raíz. Si "key" es menor que la raíz, se volverá a llamar insertRec, pero esta vez la raíz es el hijo izquierdo de la raíz original, y si "key" es mayor que la raíz, se llamará insertRec pero el parámetro root es el hijo derecho de la raíz original. En esencia se repiten las comparaciones en sub-árboles del árbol original. 
```
Node insertRec(Node root, int key) 
    { 
  
        if (root == null)  
        { 
            root = new Node(key); 
            return root; 
        } 

        if (key < root.key) 
            root.left = insertRec(root.left, key); 
        else if (key > root.key) 
            root.right = insertRec(root.right, key); 

        return root; 
    }
```

Esto ocurre de tal forma que las comparaciones continúan infinitamente hasta que el elemento se encuentre en el lugar apropiado para quedar, donde el elemento se retorna, lo cual indica que la función ha terminado. En caso de que el elemento ya exista en el árbol, la función no entra a ningun if y la función termina temprano.

Los árboles AVL funcionan como los árboles BST, pero con una condición más. Al igual que los BST, se requiere que partiendo de un nodo padre, el hijo izquierdo sea menor que el padre y que el hijo derecho sea mayor, además, tampoco se repiten valores. Lo que diferencia los árboles AVL de los árboles BST es su factor "balance", donde cada elemento tiene un factor balance que varía entre -1 y 1. Este factor se calcula cuando tomas la cantidad de elementos que un nodo tiene a su derecha, y le restas la cantidad de elementos que tiene a su izquierda. Si algún nodo tiene un valor afuera del rango de -1 a 1, se dice que el árbol está desbalanceado. Para balancear un árbol de nuevo, hay que aplicar rotaciones simples o dobles, dependiendo del caso del desbalanceo. 

La función insert de AVL funciona por 3 pasos para cumplir con cada uno de estos requerimientos del árbol.

```

```

