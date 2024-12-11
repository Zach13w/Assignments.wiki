# Virtual
The virtual keyword is used to declare methods or functions that can be overridden in derived (child) classes. It enables polymorphism, allowing a base class method to be redefined in a subclass, and the correct method to be invoked based on the type of the object at runtime, rather than the type of the reference or pointer.

```cpp
class Base {
public:
    // Declare a virtual function
    virtual void show() {
        cout << "Base class show function" << endl;
    }

    // Virtual destructor to ensure proper cleanup in derived classes
    virtual ~Base() {
        cout << "Base class destructor" << endl;
    }
};

class Derived : public Base {
public:
    // Override the virtual function
    void show() override {
        cout << "Derived class show function" << endl;
    }

    // Destructor for the derived class
    ~Derived() {
        cout << "Derived class destructor" << endl;
    }
};
```

![image](https://github.com/user-attachments/assets/785c0d6e-a326-4303-93a4-16379feede77)
