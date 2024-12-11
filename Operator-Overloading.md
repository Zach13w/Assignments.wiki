# Operator Overloading
Operator Overloading is a feature that allows developers to redefine or extend the behavior of standard operators (e.g., +, -, *, ==) for user-defined types, such as classes or structs. By overloading operators, objects of a class can be manipulated using these operators as if they were built-in types.

```cpp
class Complex {
public:
    double real, imag;
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Overload the + operator
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};
```