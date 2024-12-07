# Friends
Friends are functions or classes that are granted special access privileges to the private and protected members of another class.

```cpp
class Box 
{
private:
    double width;

public:
    // Constructor
    Box(double w) : width(w) {}

    // Friend function declaration
    friend void displayWidth(const Box& b);
};

// Friend function definition
void displayWidth(const Box& b) 
{
    // Can access private member of Box
    cout << "Width: " << b.width << endl;
}
```

![image](https://github.com/user-attachments/assets/6b93d3e5-e1c9-45ed-854a-02d64b709173)
