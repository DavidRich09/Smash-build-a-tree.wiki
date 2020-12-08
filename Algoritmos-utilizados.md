Este algoritmo fue implementando para crear un array con los nodos insertados además de rellenar los campos del árbol de profundidad 3 donde no haya un nodo dicho campo se rellena con un 0, así de esta forma generamos un array donde se puede representar un árbol el cual se recorrido de manera preorder. Dicho algoritmo fue pensado solo para los árboles de tipo BST, AVL y Splay.
```
    // This method mainly calls preorderRec() 
    void preorder()  
    {  
         preorderRec(root,0);  
    } 
  
    // A utility function to  
    // do preorder traversal of a tree
    void preorderRec(Node root, int profundidad) { 
        if (profundidad < 4){
            if (root != null) {  

                add(root.key); 
                preorderRec(root.left,profundidad + 1);             
                preorderRec(root.right, profundidad +1); 
                //return root.key;

            } 
            else{                
                switch (profundidad) {
                    case 0:
                        for (int i = 0; i < 15; i++){
                            add(0);
                        }   break;
                    case 1:
                        for (int i = 0; i < 7; i++){
                            add(0);
                        }   break;
                    case 2:
                        for (int i = 0; i < 3; i++){
                            add(0);
                        }   break;
                    case 3:
                        add(0);
                        break;
                }
            }
        }
    }  
```
Este método de la clase BST, AVL, SPLAY y B es el cual se encarga de mostrar el árbol que el jugador este construyendo en la partida, recibe como parámetro un int[] el cual consta de los nodos activos, el cual lo genera el algoritmo anterior y en un for recorre los hijos del Árbol y activa los nodos de las posiciones que el array indique.
```

    public void UpdateNodo(int[] nodosActivos)
    {

        for (int i = 0; i < transform.childCount; i++)
        {

            nodos[i].SetActive(false);

            if (i == nodosActivos[i])
            {
                nodos[i].SetActive(true);
            }
        }
    }
```

Este algoritmo es algo simple pero logra hacer que el juego este mejor el cual hace que voltee el jugador para que pueda ver a la derecha y a la izquierda, el cual nos ahorra el costo de hacer una animación espejo para cada estado del personaje.

```

    private void Voltear()
    {
        verDerecha = !verDerecha;
        float localScaleX = transform.localScale.x;
        localScaleX = localScaleX * -1f;
        transform.localScale = new Vector3(localScaleX, transform.localScale.y, transform.localScale.z);
    }

```
Este método propio de unity llamado update, se llama a cada frame del juego, gracias a esto aprovechamos dicha propiedad para mover el objeto token spawner por la zona de spawneo de los tokens automáticamente, lo cual permite que los tokens se puedan spawnear en diferentes zonas del mapa.

```
    void Update()
    {
        if (rb.position.x >= 2f)
        {
            movespeed = Lmovespeed;
        }
        else if (rb.position.x <= -3f)
        {
            movespeed = RmoveSpeed;
        }

        rb.velocity = new Vector2(movespeed, 0);      
    }

```