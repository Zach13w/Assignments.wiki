# Generics and Templates
Generics and templates are programming constructs that enable the creation of classes, methods, or functions that can operate on different data types without sacrificing type safety or code reusability. They allow developers to define generic behaviors that work for a variety of types, promoting flexibility and reducing redundancy in code.

```cpp
// Template for a generic function
template <typename T>
T add(T a, T b) 
{
    return a + b;
}

int main() 
{
    cout << "Sum of integers: " << add(3, 5) << endl;      // Output: 8
    cout << "Sum of doubles: " << add(2.5, 4.3) << endl;  // Output: 6.8
    return 0;
}
```


