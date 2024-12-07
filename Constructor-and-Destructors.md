# Constructor
A constructor is a special method in a class that is automatically run when an object of the class is created. Its primary purpose is to initialize the object's attributes and allocate necessary resources. A destructors is special method that releases resources that were allocated during the lifetime of the object.

```c++

class Person {
private:
    string name;

public:
    // Constructor
    Person(string personName) {
        name = personName;
        cout << "Constructor called for " << name << endl;
    }

    // Destructor
    ~Person() {
        cout << "Destructor called for " << name << endl;
    }
};

int main() {
    Person p1("Alice");  // Constructor called for Alice
    return 0;            // Destructor called for Alice (when p1 goes out of scope)
}
```

