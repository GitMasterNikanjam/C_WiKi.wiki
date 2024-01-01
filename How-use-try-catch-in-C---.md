In C++, the try and catch blocks are used for exception handling. Exception handling allows you to manage errors and unexpected situations in your code gracefully, without causing the program to crash. Here's a basic example:

```C++
#include <iostream>

int main() {
    try {
        // Code that may throw an exception
        int numerator, denominator, result;
        
        std::cout << "Enter numerator: ";
        std::cin >> numerator;
        
        std::cout << "Enter denominator: ";
        std::cin >> denominator;
        
        if (denominator == 0) {
            throw std::runtime_error("Division by zero is not allowed.");
        }

        result = numerator / denominator;

        std::cout << "Result: " << result << std::endl;
    } catch (const std::exception& e) {
        // Code to handle the exception
        std::cerr << "Exception caught: " << e.what() << std::endl;
    }

    return 0;
}
```
In this example:   

- The code inside the **try** block is the code that may potentially throw an exception. In this case, it involves taking user input for numerator and denominator, performing division, and handling the case where the denominator is zero.   

- If an exception occurs, the control is transferred to the corresponding **catch** block. The **catch** block takes a reference to a **std::exception** (or a derived class) as its parameter, allowing you to access information about the exception.   

- In the **catch** block, we use **std::cerr** to output an error message indicating that an exception has been caught and print the exception's message using **e.what()**.    

In this specific example, if the user enters a denominator of 0, a **std::runtime_error** is thrown, and the **catch** block handles the exception by printing an error message.   