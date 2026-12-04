# Huffman Compressor in C

A command-line text compressor and decompressor implementing **Huffman Coding** from scratch in C. Built as a Data Structures project, it covers the complete pipeline from character frequency analysis and Min-Heap tree construction to bit-level binary file packing and lossless decompression.

---

## Features

- **Dynamic Input Handling:** Reads arbitrarily long strings from `stdin` with automatic buffer resizing (`malloc` / `realloc`).
- **Frequency Analysis & Sorting:** Builds and sorts a unified table (`fr`) storing each character, its frequency, and its generated Huffman binary code.
- **Min-Heap Priority Queue:** Custom binary Min-Heap (`min_heap`) used to build the optimal Huffman tree in $O(N \log N)$ time.
- **Visual Tree Printer:** Displays the resulting Huffman tree in the terminal using an ASCII branch layout (`|--` for left / `0`, `` `-- `` for right / `1`).
- **Bit-Level Compression & Decompression:** Packs variable-length prefix codes into bytes (`archivo_comprimido.bin`) and reconstructs the original text (`archivo_descomprimido.txt`) by traversing the Huffman tree bit by bit.
- **Pointer Arithmetic:** Implemented using pointer arithmetic (`*(ptr + offset)`) rather than array bracket notation (`[]`).
- **Safe Memory Management:** Frees all dynamically allocated structures (input string, frequency table, binary code strings, heap, and tree nodes), including cleanup on error paths.

---

## Project Structure

```text
Huffman-compressor/
├── main.c          # Entry point, input reading, frequency table creation & sorting
├── compressor.h    # Struct definitions and public function declarations
├── compressor.c    # Min-Heap, Huffman tree, code generation, binary I/O & cleanup
└── README.md       # Project documentation
```

---

## How It Works

1. **Frequency Table:** Counts the occurrences of each unique character in the input string.
2. **Sorting:** Orders the frequency table in ascending order.
3. **Huffman Tree Construction:** Inserts all characters as leaf nodes into a Min-Heap, then repeatedly extracts the two nodes with the lowest frequencies and combines them under a new parent node until only the root remains.
4. **Code Generation:** Recursively traverses the tree (`0` for left, `1` for right) to assign a unique prefix-free binary code to every character.
5. **Compression:** Encodes the input string by packing each character's binary code into 8-bit bytes and writing them to a `.bin` file (with zero-padding on the final byte if needed).
6. **Decompression:** Reads the `.bin` file bit by bit, traversing from the root of the Huffman tree until reaching a leaf node, and stops once `raiz->frecuencia` characters have been decoded to ignore padding bits.

---

## Getting Started

### Prerequisites

- A C compiler such as `gcc` (MinGW on Windows, or GCC/Clang on Linux/macOS).

### Configuration

Before compiling, open `main.c` and update the output file paths to match your local directory:

```c
// ADAPTAR A TU RUTA
const char* ruta_comprimido = "archivo_comprimido.bin";
const char* ruta_descomprimido = "archivo_descomprimido.txt";
```

### Compilation

```bash
gcc -Wall -Wextra main.c compressor.c -o main
```

### Execution

- **Linux / macOS:**
  ```bash
  ./main
  ```
- **Windows (PowerShell / CMD):**
  ```powershell
  .\main.exe
  ```

---

## Example Output

Running the program with the input `abracadabra`:

```text
Ingresa la oracion: abracadabra

---------- Tabla de frecuencias desordenadas ----------

'a'| frec: 5
'b'| frec: 2
'r'| frec: 2
'c'| frec: 1
'd'| frec: 1

---------- Tabla de frecuencias ordenadas ----------

'c'| frec: 1
'd'| frec: 1
'r'| frec: 2
'b'| frec: 2
'a'| frec: 5

---------- Arbol de Huffman ----------

(*: 11)
|-- ['a': 5]
`-- (  6  )
    |-- ['r': 2]
    `-- (  4  )
        |-- ['b': 2]
        `-- (  2  )
            |-- ['c': 1]
            `-- ['d': 1]

---------- Generacion de codigos binarios ----------

'c'| frec: 1 | bin: 1110
'd'| frec: 1 | bin: 1111
'r'| frec: 2 | bin: 110
'b'| frec: 2 | bin: 10
'a'| frec: 5 | bin: 0

---------- Generacion de cadena binaria ----------

010110011100111101011000
```

---

## Known Limitations

- **Single Unique Character Input:** If the input consists of only one repeated character (e.g., `"aaaa"`), the Huffman tree contains only a single leaf node with no branches, so no `'0'`/`'1'` code is generated for compression.
- **In-Memory Tree for Decompression:** Decompression currently uses the Huffman tree already built in memory rather than serializing the tree/header into the `.bin` file.
