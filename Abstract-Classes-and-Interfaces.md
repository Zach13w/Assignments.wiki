# Abstract Classes and Interfaces
An abstract class, also known as an interface, is a class that cannot be instantiated. Abstract classes contain at least one virtual function that is used as a template for classes that inherits from it.

```c++
class Shape {
   public:
      virtual int getArea() = 0;
      }
};
 
// Derived classes
class Rectangle: public Shape {
   public:
      int getArea() { 
         return (width * height); 
      }
};

class Triangle: public Shape {
   public:
      int getArea() { 
         return (width * height)/2; 
      }
};
```
![image](https://github.com/user-attachments/assets/6d571c34-fd60-49be-a613-b0e3342ed0a1)
