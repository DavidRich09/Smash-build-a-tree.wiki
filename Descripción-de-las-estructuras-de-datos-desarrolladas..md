Para este proyecto, las estructuras de datos utilizadas fueron los 4 árboles con que trabaja el juego; BST, AVL, BTrees y Splay. Como la idea del juego es construir árboles, la función de mayor importancia para cada árbol fue el "insert", pero la manera en que se insertaban elementos variaba dependiendo del árbol. 

Para el BST, la función insert(int key) suma uno al atributo "count" del árbol, el cual indica cuántos elementos el árbol tiene, y luego llama a la función insertRec(Node root, int key) donde los parámetros son la raíz del árbol y el elemento que se desea insertar. 
´´´´
void insert(int key)  
    {  
        count++;
        root = insertRec(root, key);
    }
´´´´

De aquí, si la raíz del árbol es vacía, entonces el elemento se convierte en la raíz, y si la raíz no es vacía, insertRec va a ir comparando el valor del elemento con el valor de la raíz. Si "key" es menor que la raíz, se volverá a llamar insertRec, pero esta vez la raíz es el hijo izquierdo de la raíz original, y si "key" es mayor que la raíz, se llamará insertRec pero el parámetro root es el hijo derecho de la raíz original. En esencia se repiten las comparaciones en sub-árboles del árbol original. 
´´´´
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
´´´´

Esto ocurre de tal forma que las comparaciones continúan infinitamente hasta que el elemento se encuentre en el lugar apropiado para quedar, donde el elemento se retorna, lo cual indica que la función ha terminado. En caso de que el elemento ya exista en el árbol, la función no entra a ningun if y la función termina temprano.


