# Multiple Inheritance
Multiple inheritance is a feature in that allows a class to inherit attributes and methods from more than one parent class. This enables the derived class to combine and reuse the functionality of multiple base classes.

```cpp
// Base class 1
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Base class 2
class Bird {
public:
    void fly() {
        cout << "This bird can fly." << endl;
    }
};

// Derived class
class Bat : public Animal, public Bird {
public:
    void characteristics() {
        cout << "A bat is a mammal that can fly." << endl;
    }
};
```

![image](https://github.com/user-attachments/assets/91ddca05-25d6-437a-b321-6afe3f14f486)
