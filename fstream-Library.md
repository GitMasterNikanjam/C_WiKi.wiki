In C++, the `<fstream>` library provides facilities for performing input and output operations on file streams. The library defines three classes: `ifstream` (input file stream), `ofstream` (output file stream), and `fstream` (file stream, which can be used for both input and output). These classes are part of the broader <iostream> library.       

Here's a brief overview of these classes and how to use them:    

`ifstream` (Input File Stream):   

Used for reading from files.   
Example:    
```cpp
#include <iostream>
#include <fstream>

int main() {
    std::ifstream inputFile("example.txt");

    if (inputFile.is_open()) {
        // Read from the file using inputFile
        // ...

        inputFile.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
```
`ofstream` (Output File Stream):   

Used for writing to files.   
Example:   
```cpp
#include <iostream>
#include <fstream>

int main() {
    std::ofstream outputFile("output.txt");

    if (outputFile.is_open()) {
        // Write to the file using outputFile
        // ...

        outputFile.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
```
`fstream` (File Stream):   

Used for both reading from and writing to files.   
Example:   
```cpp
#include <iostream>
#include <fstream>

int main() {
    std::fstream file("example.txt", std::ios::in | std::ios::out);

    if (file.is_open()) {
        // Read from or write to the file using file
        // ...

        file.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
```

In C++, the <fstream> library provides facilities for performing input and output operations on file streams. The library defines three classes: ifstream (input file stream), ofstream (output file stream), and fstream (file stream, which can be used for both input and output). These classes are part of the broader <iostream> library.

Here's a brief overview of these classes and how to use them:

ifstream (Input File Stream):

Used for reading from files.
Example:
cpp
Copy code
#include <iostream>
#include <fstream>

int main() {
    std::ifstream inputFile("example.txt");

    if (inputFile.is_open()) {
        // Read from the file using inputFile
        // ...

        inputFile.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
ofstream (Output File Stream):

Used for writing to files.
Example:
cpp
Copy code
#include <iostream>
#include <fstream>

int main() {
    std::ofstream outputFile("output.txt");

    if (outputFile.is_open()) {
        // Write to the file using outputFile
        // ...

        outputFile.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
fstream (File Stream):

Used for both reading from and writing to files.
Example:
cpp
Copy code
#include <iostream>
#include <fstream>

int main() {
    std::fstream file("example.txt", std::ios::in | std::ios::out);

    if (file.is_open()) {
        // Read from or write to the file using file
        // ...

        file.close(); // Close the file when done
    } else {
        std::cout << "Unable to open the file.\n";
    }

    return 0;
}
In these examples, the file is opened with a specific mode (`std::ios::in` for input, `std::ios::out` for output) and checked to ensure that the file is successfully opened before performing any read or write operations. Additionally, after finishing the operations, it's good practice to close the file using the close() method.     

Remember to handle file operations carefully and check for errors to ensure the robustness of your program.     