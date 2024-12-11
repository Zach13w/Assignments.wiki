# Public / Private / Protected
Public, Private, and Protected are access specifiers that define the visibility and accessibility of class members (variables and methods) from outside the class. They are fundamental to the concept of encapsulation, which is one of the pillars of OOP. These access specifiers help control how data is accessed and modified, and how the implementation details are hidden from users of the class.

```cpp
class Base {
protected:
    int protectedVariable; // Protected member variable

public:
    void setProtectedVariable(int value) { // Public method to set protected member
        protectedVariable = value;
    }
};

class Derived : public Base {
public:
    void displayProtectedVariable() {
        cout << "Protected Variable: " << protectedVariable << endl; // Accessible in derived class
    }
};
```

![image](https://github.com/user-attachments/assets/d33c7bd7-424e-498f-af3c-8ea75f3f8527)
