# Method
A method in object-oriented programming is a block of code associated with a class or object that defines a specific behavior or functionality. Methods are essentially functions that belong to a class and operate on its data (attributes) or perform a specific task. They can be called or invoked to execute their defined logic.

```cpp
class Calculator {
public:
    // Method to add two numbers
    int add(int a, int b) {
        return a + b;
    }

    // Static method to display a message
    static void displayMessage() {
        cout << "Welcome to the Calculator!" << endl;
    }
};
```