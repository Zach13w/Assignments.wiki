# Method Overloading
Method overloading is a feature in object-oriented programming that allows a class to have multiple methods with the same name but different parameter lists. The compiler distinguishes these methods based on the number, types, or order of their parameters. Method overloading enhances code readability and flexibility by enabling a method to handle different types or amounts of data.

```cpp
class Calculator {
public:
    // Overloaded method for adding two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method for adding two doubles
    double add(double a, double b) {
        return a + b;
    }

    // Overloaded method for adding three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;
    cout << "Sum of two integers: " << calc.add(3, 5) << endl;       // Calls add(int, int)
    cout << "Sum of two doubles: " << calc.add(2.5, 4.3) << endl;   // Calls add(double, double)
    cout << "Sum of three integers: " << calc.add(1, 2, 3) << endl; // Calls add(int, int, int)
    return 0;
}
```