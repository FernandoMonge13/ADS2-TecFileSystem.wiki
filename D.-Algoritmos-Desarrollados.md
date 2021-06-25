# Controller Node

El Controller Node se encarga de guardar la información en bits, junto con su paridad, de forma distribuida entre los diferentes discos. Además, permite interpretar los bits para obtener la información original y también puede recontruir la información si un disco falla.

## Almacenamiento de información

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