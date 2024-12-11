# Polymorphism
Polymorphism is a core concept that allows objects of different classes to be treated as objects of a common superclass. The key idea is that polymorphism enables a single entity (method, operator, or class) to take on multiple forms. This allows one interface to be used for a general class of actions, simplifying code and improving flexibility.

```cpp
class Printer {
public:
    void print(int i) {
        cout << "Printing integer: " << i << endl;
    }

    void print(double d) {
        cout << "Printing double: " << d << endl;
    }

    void print(string s) {
        cout << "Printing string: " << s << endl;
    }
};
```

![image](https://github.com/user-attachments/assets/eccd326a-a3b7-4bda-95d1-5b712dfbff9c)


