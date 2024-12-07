# Classes and Objects
A class is a user-defended data type that acts as a blueprint or template for creating objects. It defines the data (attributes) and the behavior (methods) that the objects created from the class will have. An object is a crated when a class is defined, while classes do not have memory allocated to them, when an objects is created memory is allocated based on the attributes of the class.

```c++
class Car {
public:
    // Attributes
    string brand;
    int speed;

    // Methods
    void drive() {
        cout << "Driving at " << speed << " km/h!" << endl;
    }
};

int main() {
    Car car1;  // car1 is an object of the Car class
    car1.brand = "Toyota";
    car1.speed = 120;

    car1.drive();  // Outputs: Driving at 120 km/h!
}
```

![image](https://github.com/user-attachments/assets/37d9255d-34b0-462c-9c0d-ca523a540185)