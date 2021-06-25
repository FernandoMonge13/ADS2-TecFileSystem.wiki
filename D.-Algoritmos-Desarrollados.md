# Controller Node

El Controller Node se encarga de guardar la información en bits, junto con su paridad, de forma distribuida entre los diferentes discos. Además, permite interpretar los bits para obtener la información original y también puede recontruir la información si un disco falla.

### Almacenamiento de información

Para guardar información, se toma un string (puede obtenerse de un archivo de texto) y este se divide en chars. Una vez se tiene la información convertida en chars, se convierten cada char en bitsets de 8 bits y se guarda 4 bits en cada disco, en un tercer disco se almacena la paridad (se utiliza paridad distribuida). A continuación se observa el respectivo código encargado de realizar tales funciones:

    void ControllerNode::saveInRaid(std::string data) {
    
        // escribe el string del usuario en un txt
        std::ofstream ofs("../TECFS-Disk/metadata.txt");
        if (ofs) {
            ofs << data << std::endl; // easy way, use the stream insertion operator   https://stackoverflow.com/questions/778378/how-to-write-bitset-data-to-a-file
        }
    
        // lee el txt y lo transforma en un vector de char
        std::ifstream input("../TECFS-Disk/metadata.txt", std::ios::binary);
        std::vector<char> charVector((std::istreambuf_iterator<char>(input)),(std::istreambuf_iterator<char>()));
        charVector.pop_back();
        input.close();
    
        // Escritores de los bytes en los bloques
        std::ofstream writer_d0("../TECFS-Disk/Disks/Disk 0/block " + std::to_string(blocks) + ".txt");
        std::ofstream writer_d1("../TECFS-Disk/Disks/Disk 1/block " + std::to_string(blocks) + ".txt");
        std::ofstream writer_d2("../TECFS-Disk/Disks/Disk 2/block " + std::to_string(blocks) + ".txt");
    
        // recorre cada char, lo tranforma en byte, lo divide y guarda junto con su paridad
        for (int i = 0; i < charVector.size(); i++) {
    
            std::bitset<8> charBytes(charVector.at(i));
            std::cout << "charBytes " << charBytes << std::endl;
    
            // divide el byte en bits
            std::bitset<4> charBytes1(0);
            charBytes1.set(3, charBytes[7]);
            charBytes1.set(2, charBytes[6]);
            charBytes1.set(1, charBytes[5]);
            charBytes1.set(0, charBytes[4]);
    
            std::bitset<4> charBytes2(0);
            charBytes2.set(3, charBytes[3]);
            charBytes2.set(2, charBytes[2]);
            charBytes2.set(1, charBytes[1]);
            charBytes2.set(0, charBytes[0]);
    
            std::bitset<4> charBytesParity = (charBytes1 ^ charBytes2);
    
            // se escribe un par de bits en un bloque de cada disco
            if (parity_disk_turn == 2){
    
                writer_d0 << charBytes1 << std::endl;
                writer_d1 << charBytes2 << std::endl;
                writer_d2 << charBytesParity << std::endl;
            }
            else if (parity_disk_turn == 1){
                writer_d0 << charBytes1 << std::endl;
                writer_d1 << charBytesParity << std::endl;
                writer_d2 << charBytes2  << std::endl;
            }
            else if(parity_disk_turn == 0){
                writer_d0 << charBytesParity << std::endl;
                writer_d1 << charBytes1 << std::endl;
                writer_d2 << charBytes2 << std::endl;
            }
        }
        // asigna al siguiente disco en el que se guardará la paridad
        if (parity_disk_turn == 2){
    
            parity_disk_turn--;
        }
        else if (parity_disk_turn == 1){
    
            parity_disk_turn--;
        }
        else if(parity_disk_turn == 0){
    
            parity_disk_turn = 2;
        }
    
        blocks++;
        usedMemory += charVector.size();
        std::cout << "usedMemory (bytes): " << usedMemory << std::endl;
    }


### Obtención de Información Guardada

Para obtener la información guardada en forma de bits, solo se deben unir los bits almacenados en dos discos, se ignora el disco donde se almacenó la paridad, el cual según el bloque de los discos donde se almacenó la información. A continuación se muestra el código en detalle:

    std::string ControllerNode::loadFromRaid(std::string block) {
    
        // determinar el disco en que se está la paridad
        int iblock = std::stoi(block);
        int counter= 0;
        int paritydisk = 2;
    
        while (counter < iblock){
            if (paritydisk == 0){
                paritydisk = 2;
                counter++;
            }
            else{
                paritydisk--;
                counter++;
            }
        }
    
        // obtiene la información
        std::ifstream openPort1;
        std::ifstream openPort2;
    
        if (paritydisk == 2){
    
            openPort1.open("../TECFS-Disk/Disks/Disk 0/block " + block + ".txt");
            openPort2.open("../TECFS-Disk/Disks/Disk 1/block " + block + ".txt");
        }
        else if (paritydisk == 1){
    
            openPort1.open("../TECFS-Disk/Disks/Disk 0/block " + block + ".txt");
            openPort2.open("../TECFS-Disk/Disks/Disk 2/block " + block + ".txt");
        }
        else if (paritydisk == 0){
    
            openPort1.open("../TECFS-Disk/Disks/Disk 1/block " + block + ".txt");
            openPort2.open("../TECFS-Disk/Disks/Disk 2/block " + block + ".txt");
        }
    
        std::vector<std::bitset<8>> byteVector;
        int index = 0;
        // lee y une los bits
        while (!openPort1.eof()){
            std::bitset<8> charBytes(0);
            std::bitset<4> charBits(0);
            openPort1 >> charBits;
            charBytes.set(7, charBits[3]);
            charBytes.set(6, charBits[2]);
            charBytes.set(5, charBits[1]);
            charBytes.set(4, charBits[0]);
            byteVector.push_back(charBytes);
        }
        openPort1.close();
        byteVector.pop_back();
        std::ofstream ofs("../TECFS-Disk/metadata.txt");
    
        while (!openPort2.eof() && index < byteVector.size()){
            std::bitset<4> charBits(0);
            openPort2 >> charBits;
            byteVector.at(index).set(3, charBits[3]);
            byteVector.at(index).set(2, charBits[2]);
            byteVector.at(index).set(1, charBits[1]);
            byteVector.at(index).set(0, charBits[0]);
    
            // convierte y escribe bytes a char
            unsigned long i = byteVector.at(index).to_ulong();
            unsigned char c = static_cast<unsigned char>( i );
            if (ofs) {
                ofs << c;
            }
    
            index++;
        }
        openPort2.close();
        ofs.close();
    
        // lee la info  de metadata
        std::string data;
        openPort1.open("../TECFS-Disk/metadata.txt");
        while (!openPort1.eof()){
            openPort1 >> data;
        }
    
        return data;
    }

### Recuperación de Información tras Perder un Disco

Dado que la información en dos discos está guardada en forma distribuida y en un tercer disco se guardaba la paridad, basta con aplicar XOR a la información de los 2 discos para reconstruir la información del disco faltante. A continuación se muestra su respectivo codigo:

    void ControllerNode::recoverData() {
    
        std::string pathDiskGood;
        std::string pathDiskGood2;
        std::string pathDiskToReconstruct;
    
        bool missingDisk = false;
    
        // Determina si en realidad falta un disco, en cuyo caso distingue los discos funcionales para realizar la recuperación
        if (mkdir("../TECFS-Disk/Disks/Disk 2", 0777) != -1) {
    
            std::cout << "Directory created" << std::endl;
            pathDiskGood = "../TECFS-Disk/Disks/Disk 0/block ";
            pathDiskGood2 = "../TECFS-Disk/Disks/Disk 1/block ";
            pathDiskToReconstruct = "../TECFS-Disk/Disks/Disk 2/block ";
            missingDisk = true;
        }
        else if (mkdir("../TECFS-Disk/Disks/Disk 1", 0777) != -1){
    
            pathDiskGood = "../TECFS-Disk/Disks/Disk 0/block ";
            pathDiskGood2 = "../TECFS-Disk/Disks/Disk 2/block ";
            pathDiskToReconstruct = "../TECFS-Disk/Disks/Disk 1/block ";
            missingDisk = true;
        }
        else if (mkdir("../TECFS-Disk/Disks/Disk 0", 0777) != -1){
    
            pathDiskGood = "../TECFS-Disk/Disks/Disk 1/block ";
            pathDiskGood2 = "../TECFS-Disk/Disks/Disk 2/block ";
            pathDiskToReconstruct = "../TECFS-Disk/Disks/Disk 0/block ";
            missingDisk = true;
        }
        else {
    
            std::cerr << "Error :  " << strerror(errno) << std::endl;
            std::cout << "Ningun disco ha fallado, no es necesario recuperar información" << std::endl;
        }
    
        // reconstruye la info
        int actual_block = 0;
        while (actual_block < blocks && missingDisk) {
    
            std::vector<std::bitset<4>> bitsetVector;
    
            std::ifstream openPort1;
            openPort1.open( pathDiskGood + std::to_string(actual_block) + ".txt");
    
            // obtiene los bits de un bloque y los guarda en un vector
            while (!openPort1.eof()) {
                std::bitset<4> charBits(0);
                openPort1 >> charBits;
                bitsetVector.push_back(charBits);
            }
            bitsetVector.pop_back();
            openPort1.close();
    
            openPort1.open(pathDiskGood2 + std::to_string(actual_block) + ".txt");
    
            int index = 0;
            std::ofstream ofs(pathDiskToReconstruct + std::to_string(actual_block) + ".txt");
            while (!openPort1.eof() && index < bitsetVector.size()) {
                std::bitset<4> charBits(0);
                openPort1 >> charBits;
    
                std::bitset<4> xorBits(0);
                xorBits = (bitsetVector.at(index) ^ charBits);
    
                if (ofs) {
                    ofs << xorBits << std::endl; // easy way, use the stream insertion operator   https://stackoverflow.com/questions/778378        /how-to-write-bitset-data-to-a-file
                }
                index++;
            }
            ofs.close();
            openPort1.close();
            actual_block++;
        }
    }

***
# Huffman
El Huffman Code es un algoritmo de compresión de información sin perdida, la idea es asignar a cada uno de los caracteres de entrada un camino o código, donde este se encuentra basado en la frecuencia de aparición de cada uno de los caracteres, donde el código de carácter más frecuente será a su vez el más pequeños, por ende, el carácter menos frecuente contará con el código más extenso.
Ahora se ejemplifica lo anterior mediante el respectivo código del cálculo de la frecuencia de los respectivos caracteres:

`

    void Huffman::calcFreq(std::string str, int n) {
        for (int i=0; i<str.size(); i++){
            freq[str[i]]++;
         }
    }


`


Por otra parte se muestra el proceso de codificación de los caracteres insertados, donde para este proceso es crucial conocer previamente la frecuencia de los distintos caracteres:

`

    void Huffman::HuffmanCodes(int size) {

        struct MinHeapNode *left, *right, *top;
        for (std::map<char, int>::iterator v=freq.begin(); v!=freq.end(); v++){
            minHeap.push(new MinHeapNode(v->first, v->second));
        }

        while (minHeap.size() != 1){
            left = minHeap.top();
            minHeap.pop();
            right = minHeap.top();
            minHeap.pop();
            top = new MinHeapNode('$', left->freq + right->freq);
            top->left = left;
            top->right = right;
            minHeap.push(top);
        }
        storeCodes(minHeap.top(), "");
    }


`










































