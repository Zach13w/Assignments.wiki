# Design Patterns (e.g., Singleton, Factory, Observer)
Design patterns are reusable, well-proven solutions to common problems or challenges encountered in software design. They are templates or guidelines for solving problems in a flexible and efficient manner.

```c++
class Singleton {
private:
    static Singleton* instance;

    // Private constructor to prevent direct instantiation
    Singleton() {}

public:
    // Public static method to provide a single instance
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

    void showMessage() {
        cout << "Singleton instance accessed!" << endl;
    }
};

// Initialize the static member
Singleton* Singleton::instance = nullptr;
```

![image](https://github.com/user-attachments/assets/0e13f33b-dd51-4c99-b1bd-f3c2984f4d16)
