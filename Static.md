# Static
Static keyword is used to define class-level members (variables and methods) that belong to the class itself rather than to instances (objects) of the class. This means that static variables and static methods are shared among all instances of a class, and they can be accessed without creating an object of that class.

```cpp
class MyClass {
public:
    static int count;  // Static variable declaration

    MyClass() {
        count++;  // Increment the static count for each object created
    }
};

class MyClass {
public:
    static int count;  // Static variable
    static void displayCount() {  // Static method
        cout << "Total objects: " << count << endl;
    }
};

int MyClass::count = 0;
```