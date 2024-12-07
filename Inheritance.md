# Inheritance
Inheritance is a mechanism that allows a class, called a child class or subclass, to derive properties and behaviors, such as fields and methods, from another class, called a parent class or superclass. This enables the reuse of existing code, promotes code organization, and supports hierarchical relationships between classes. The subclass can inherit, override, or extend the functionality of the parent class, allowing developers to create more specialized and efficient systems.

```cpp
// Base class (Parent class)
class Animal 
{

public:
    void eat() 
    {
        cout << "This animal eats food." << endl;
    }
};

// Derived class (Child class)
class Dog : public Animal 
{

public:
    void bark() 
    {
        cout << "The dog barks." << endl;
    }
};
```

![image](https://github.com/user-attachments/assets/cac46492-4947-4c47-b0e0-a433c1722c6c)
