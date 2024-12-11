#  Memory Management (Garbage Collection, Pointers)
Memory management in OOP refers to the practice of efficiently allocating, using, and reclaiming memory for objects and data structures during a program's execution. It ensures optimal resource utilization and prevents issues like memory leaks and dangling references. Two key aspects of memory management in OOP are garbage collection and pointers. Garbage collection a process in which the system automatically identifies and reclaims memory occupied by objects that are no longer accessible or needed, thus preventing memory leaks. A pointer is a variable that stores the memory address of another variable or object. Pointers provide direct access to memory, enabling dynamic memory allocation and manipulation.

```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int(10);  // Dynamically allocate memory
    cout << "Value: " << *ptr << endl;

    delete ptr;  // Deallocate memory
    ptr = nullptr;  // Avoid dangling pointer
    return 0;
}
```

```java
public class GarbageCollectionExample {
    public static void main(String[] args) {
        String str = new String("Hello, World!");
        str = null;  // The object is now eligible for garbage collection.
        System.gc(); // Request garbage collection (not guaranteed).
    }
}
```