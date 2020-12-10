Para este proyecto, las estructuras de datos utilizadas fueron los 4 árboles con que trabaja el juego; BST, AVL, BTrees y Splay. Como la idea del juego es construir árboles, la función de mayor importancia para cada árbol fue el "insert", pero la manera en que se insertaban elementos variaba dependiendo del árbol. 

## BST

Los árboles BST permiten búsquedas de números, porque son ordenados con base en los valores de sus nodos, donde siempre se encontrarán los nodos más grandes a la derecha y los nodos más pequeños a la izquierda. Esto porque la naturaleza de los BST es que, partiendo de un nodo padre, el valor de su hijo izquierdo debe ser menor que el valor del padre, el hijo derecho debe ser mayor que el valor del padre y no hay nodos con valores repetidos. Debido a esto, cuando se inserta un elemento, se necesita una función que refleje esta naturaleza.

Para el BST, la función insert(int key) suma uno al atributo "count" del árbol, el cual indica cuántos elementos el árbol tiene, y luego llama a la función insertRec(Node root, int key) donde los parámetros son la raíz del árbol y el elemento que se desea insertar. 
```
void insert(int key)  
    {  
        count++;
        root = insertRec(root, key);
    }
```

De aquí, si la raíz del árbol es vacía, entonces el elemento se convierte en la raíz, y si la raíz no es vacía, insertRec va a ir comparando el valor del elemento con el valor de la raíz. Si "key" es menor que la raíz, se volverá a llamar insertRec, pero esta vez la raíz es el hijo izquierdo de la raíz original, y si "key" es mayor que la raíz, se llamará insertRec pero el parámetro root es el hijo derecho de la raíz original. En esencia se repiten las comparaciones en subárboles del árbol original. 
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

Esto ocurre de tal forma que las comparaciones continúan infinitamente hasta que el elemento se encuentre en el lugar apropiado para quedar, donde el elemento se retorna, lo cual indica que la función ha terminado. En caso de que el elemento ya exista en el árbol, la función no entra a ningún if y la función termina temprano.

## AVL

Los árboles AVL funcionan como los árboles BST, pero con una condición más. Al igual que los BST, se requiere que, partiendo de un nodo padre, el hijo izquierdo sea menor que el padre y que el hijo derecho sea mayor, además, tampoco se repiten valores. Lo que diferencia los árboles AVL de los árboles BST es su factor "balance", donde cada elemento tiene un factor balance que varía entre -1 y 1. Este factor se calcula cuando tomas el nivel más bajo al que llegan los elementos a la derecha del nodo, y le restas el nivel más bajo al que llegan los elementos a la izquierda del árbol. Si algún nodo tiene un valor afuera del rango de -1 a 1, se dice que el árbol está desbalanceado. Para balancear un árbol de nuevo, hay que aplicar rotaciones simples o dobles, dependiendo del caso del desbalanceo. 

La función insert de AVL funciona por 3 pasos para cumplir con cada uno de estos requerimientos del árbol.
Primero, se inserta el elemento igual a como se insertaría en un árbol BST:
```
Node insert(Node node, int key) {
        if (node == null)
            return (new Node(key)); 
  
        if (key < node.key) 
            node.left = insert(node.left, key); 
        else if (key > node.key) 
            node.right = insert(node.right, key); 
        else 
            return node; 
  
```

Luego, se actualiza la altura del nodo que se acaba de insertar
```
        node.height = 1 + max(height(node.left), 
                              height(node.right)); 
```

Finalmente, se evalúa el balance del nuevo nodo, en caso de que desbalancee el árbol, la función hace las rotaciones necesarias para volver a restaurar el balance del árbol.
```
        int balance = getBalance(node); 

        if (balance > 1 && key < node.left.key) 
            return rightRotate(node); 
  
        if (balance < -1 && key > node.right.key) 
            return leftRotate(node); 
  
        if (balance > 1 && key > node.left.key) { 
            node.left = leftRotate(node.left); 
            return rightRotate(node); 
        } 
  
        if (balance < -1 && key < node.right.key) { 
            node.right = rightRotate(node.right); 
            return leftRotate(node); 
        } 
  
        return node; 
    }

    int getBalance(Node N) { 
        if (N == null) 
            return 0; 
  
        return height(N.left) - height(N.right); 
    } 
```

## BTree 
Los árboles B tienen de fortaleza de que reducen operaciones en el disco duro, y son estructurados para ser almacenados en función de "disk blocks". Funcionan de manera que cada hoja se encuentra en el mismo nivel, y tienen un orden determinado donde cada hoja puede tener "orden - 1" elementos en él. Dentro de estas hojas o nodos, los elementos están ordenados de izquierda a derecha en orden creciente. Cuando se inserta un elemento, se busca insertar de una manera similar pero no igual a los árboles BST, donde elementos menores a los elementos del nodo se insertan a la izquierda del nodo, los mayores se insertan a la derecha del nodo, y los elementos que ya están en el árbol no se insertan otra vez. La diferencia con árboles BST es que estas inserciones pueden ser a la izquierda o derecha de un nodo, pero también pueden ser dentro del nodo, en caso de ser menor que ciertos elementos en un nodo, pero mayor que otros. En ese caso, se inserta el elemento al nodo, y el menor elemento del nodo se mueve a la izquierda del nodo, formando uno nuevo.

```
public void insert(int key){
        if(array0[0] == 0){
            array0[0] = key;
            count++;
        }
        else if (array0[1] == 0){
            array0[1] = key;
            orderArray(array0);
            count++;
        }
        else{
            if(key < array0[0]){
                insert1(key);
            }
            else if (key > array0[0] && key < array0[1]){
                insert1(array0[0]);
                array0[0] = key;
            }
            else{
                insert4(key);
            }
        }
    }
```

## Splay
Finalmente, los árboles Splay funcionan con base en localidad, es decir, en acceso frecuente. Estos árboles se especializan en minimizar tiempo de acceso a nodos recientes, y no se preocupan por el balanceo de sí mismo como lo hace el AVL. La manera que funciona es que cuando se inserta o accesa un elemento, ese elemento se convierte en la raíz del árbol, para que en caso de que se vuelva a acceder, será el primer elemento que es revisado y así se minimiza tiempos de búsqueda. En la inserción de elementos, para lograr que sea la nueva raíz, se deben hacer ciertas rotaciones, denominados Zig, Zig-Zag, y Zig-Zig. Cada uno se aplica dependiendo del caso de inserción y la forma del árbol.

```
public void insert(int ele)
     {
         SplayNode z = root;
         SplayNode p = null;
         while (z != null)
         {
             p = z;
             if (ele > p.element)
                 z = z.right;
             else
                 z = z.left;
         }
         z = new SplayNode();
         z.element = ele;
         z.parent = p;
         if (p == null)
             root = z;
         else if (ele > p.element)
             p.right = z;
         else
             p.left = z;
         Splay(z);
         count++;
     }
```


