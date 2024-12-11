# Member Variable
A member variable is a variable declared in a class that is tied to the object.

```cpp
class Car {
private:
    string make;  // Private member variable
    string model; // Private member variable
    int year;     // Private member variable

public:
    // Constructor to initialize member variables
    Car(string m, string mod, int y) : make(m), model(mod), year(y) {}

    // Public method to display car details
    void displayDetails() const {
        cout << "Make: " << make << ", Model: " << model << ", Year: " << year << endl;
    }
};
```