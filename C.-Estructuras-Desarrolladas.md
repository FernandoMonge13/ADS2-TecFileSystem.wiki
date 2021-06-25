### Binary Tree
Un árbol binario de búsqueda, es un árbol binario con la propiedad de que todos los elementos almacenados en el subárbol izquierdo de cualquier nodo x son menores o iguales que el elemento almacenado en x ,y todos los elementos almacenados en el subárbol derecho de x son mayores o iguales que el elemento almacenado en x.
Se muestra el recorrido del árbol, donde debido al analisis requrido se va analizando el mismos dependiendo del codigo binario derivado de una previa codificación de un string:

`

    std::string Huffman::decode_file(struct MinHeapNode *root, std::string s) {

        std::string ans = "";
        struct MinHeapNode* curr = minHeap.top();
        for (int i=0;i<s.size();i++){
            if (s[i] == '0'){
                curr = curr->left;
            }
            else{
                curr = curr->right;
            }

            if (curr->left==NULL and curr->right==NULL){
                ans += curr->data;
                curr = root;
            }
        }
        return ans;
    }

`