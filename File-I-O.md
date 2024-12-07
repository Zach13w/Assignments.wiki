# File I/O
File I/O (Input/Output) in OOP refers to the process of reading data from files and writing data to files using classes and objects. It enables programs to persist data between executions, handle large datasets, and exchange information with other applications.

```cpp
int main() 
    {
    // Writing to a file
    ofstream outFile("example.txt");  // Create and open file for writing
    if (outFile.is_open()) 
    {
        outFile << "Hello, File I/O in C++!" << endl;
        outFile.close();  // Close the file
    } 
    else 
    {
        cout << "Failed to open file for writing." << endl;
    }

    // Reading from a file
    ifstream inFile("example.txt");  // Open file for reading
    if (inFile.is_open()) 
        {
        string line;
        while (getline(inFile, line)) {  // Read line by line
            cout << line << endl;       // Output: Hello, File I/O in C++!
        }
        inFile.close();  // Close the file
    } 
    else 
    {
        cout << "Failed to open file for reading." << endl;
    }

    return 0;
}
```

![image](https://github.com/user-attachments/assets/8cb2411b-9b6e-4818-a373-a02acdaa8a25)
