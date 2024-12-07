# Composition
Composition is a design principle where one class contains an instance of another class as a member. Composition allows for the use of the code of a class without the need to copy the code.

```c++
class Engine {
public:
    void start() {
        cout << "Engine starts!" << endl;
    }
};

class Car {
private:
    Engine engine; 

public:
    void drive() {
        engine.start();  // Using the Engine object
        cout << "Car is driving!" << endl;
    }
};
```

![image](https://github.com/user-attachments/assets/a0485813-cb05-4e45-a6e8-3e34a27cea66)

