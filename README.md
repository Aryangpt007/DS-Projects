# DS-Projects

A comprehensive collection of Data Structures and Algorithms implementations in C++. This repository contains various fundamental and advanced data structures with complete functionality, including an encryption/decryption system using binary tree traversals.

## Data Structures Implemented

### Linear Data Structures

#### Linked Lists
- **Singly Linked List** (`linked_list.cpp`)
  - Create, display, and traverse
  - Insert at start, end, or specific position
  - Delete from start, end, or specific position
  - Search and reverse operations
  - Concatenation and sorting

- **Doubly Linked List** (`DLL.cpp`)
  - Bidirectional traversal
  - Insert and delete operations
  - Enhanced flexibility for complex operations

- **Circular Linked List** (`Circular_Linked_List.cpp`)
  - Circular traversal
  - Dynamic memory management
  - Insert and delete operations

#### Stack
- **Stack using Linked List** (`Stack_sll.cpp`)
  - Push and pop operations
  - LIFO (Last In First Out) implementation

- **Linear Stack** (`linear_stack.cpp`)
  - Array-based implementation
  - Basic stack operations

#### Queue
- **Queue using Linked List** (`Queue_sll.cpp`)
  - Enqueue and dequeue operations
  - FIFO (First In First Out) implementation

### Non-Linear Data Structures

#### Trees
- **Binary Tree** (`binary tree.cpp`, `Tree.cpp`)
  - Node creation and insertion
  - Tree traversals (inorder, preorder, postorder, level-order)
  - Tree copying and mirroring operations
  - Node counting (total nodes and leaf nodes)

- **Binary Search Tree** (`BST1.cpp`, `Binary_search_tree.cpp`)
  - Ordered binary tree implementation
  - Efficient search, insert, and delete operations
  - Maintains BST properties

### Additional Implementations

#### Polynomial Operations
- **Polynomial using Linked List** (`poly_list.cpp`)
  - Polynomial representation
  - Arithmetic operations on polynomials

#### Encryption/Decryption System
- **Tree-Based Encryption** (`Enc_Dec.cpp`, `enc.cpp`)
  - Multi-level encryption using binary tree traversals
  - File and text encryption/decryption
  - Key generation using tree preorder traversal
  - Encryption algorithm:
    - Level 1: ASCII manipulation with position swapping
    - Level 2: Binary tree construction with alternate level reversal
  - Supports both text and file encryption

## Features

- Object-Oriented Programming (OOP) approach using C++ classes
- Interactive menu-driven programs
- Comprehensive error handling
- Well-commented code for better understanding
- Memory management using dynamic allocation
- Real-world application examples (encryption system)

## Requirements

- C++ Compiler (GCC/G++, MinGW, or any C++11 compatible compiler)
- Windows OS (uses `conio.h` for some programs)
- Basic knowledge of C++ and data structures

## Compilation

To compile any program, use the following command:

```bash
g++ filename.cpp -o output
```

Example:
```bash
g++ linked_list.cpp -o linked_list
```

For encryption program:
```bash
g++ Enc_Dec.cpp -o encryption
```

## Usage

After compilation, run the executable:

```bash
./output
```

Or on Windows:
```bash
output.exe
```

Each program provides an interactive menu to perform various operations. Follow the on-screen prompts to:
- Create data structures
- Insert elements
- Delete elements
- Search for elements
- Display contents
- Perform specialized operations (sort, reverse, concatenate, etc.)

### Encryption System Usage

The encryption program (`Enc_Dec.cpp`) offers:

1. **Encrypt Text**: Enter plaintext and receive encrypted text with a key
2. **Encrypt File**: Provide file path to encrypt entire file
3. **Decrypt Text**: Use encrypted text and key to retrieve original text
4. **Decrypt File**: Decrypt files using the generated key file (`key.txt`)

## Project Structure

```
DS-Projects/
├── linked_list.cpp          # Singly linked list implementation
├── DLL.cpp                  # Doubly linked list
├── Circular_Linked_List.cpp # Circular linked list
├── Stack_sll.cpp            # Stack using linked list
├── linear_stack.cpp         # Array-based stack
├── Queue_sll.cpp            # Queue using linked list
├── Tree.cpp                 # Binary tree with operations
├── binary tree.cpp          # Alternative binary tree implementation
├── BST1.cpp                 # Binary search tree (version 1)
├── Binary_search_tree.cpp   # Binary search tree (version 2)
├── poly_list.cpp            # Polynomial operations
├── Enc_Dec.cpp              # Complete encryption/decryption system
├── enc.cpp                  # Alternative encryption implementation
└── README.md                # This file
```

## Key Concepts Covered

- Dynamic memory allocation and deallocation
- Pointer manipulation
- Recursion and iteration
- Tree traversal algorithms
- Sorting and searching algorithms
- Stack and queue operations
- Class inheritance and encapsulation
- File I/O operations
- ASCII manipulation
- Algorithm complexity and optimization

## Learning Outcomes

This repository is ideal for:
- Students learning data structures and algorithms
- Understanding practical implementations of theoretical concepts
- Preparing for technical interviews
- Building foundation for complex algorithm design
- Learning C++ programming paradigms

## Notes

- Some programs use `conio.h` which is specific to Windows/DOS environments
- The executable files (`.exe`) are pre-compiled binaries for Windows
- Test files (`abc.txt`, `key.txt`, etc.) are used by the encryption programs
- Press `ESC` key to exit most programs
- Press `Enter` to return to main menu in interactive programs

## Contributing

Feel free to:
- Report bugs or issues
- Suggest improvements
- Add new data structure implementations
- Optimize existing code
- Improve documentation

## License

This project is available for educational purposes.

## Author

Created as part of data structures and algorithms coursework.

---

**Happy Learning!** 🚀
