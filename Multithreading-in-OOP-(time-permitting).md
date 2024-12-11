# Multithreading in OOP (time permitting)
Multithreading is a programming technique that allows multiple threads (smaller units of a process) to execute concurrently within a single program. In the context of object-oriented programming, multithreading enables objects and methods to run simultaneously, leveraging the concept of parallelism to improve performance and responsiveness.

```cpp
// Function to be executed by a thread
void printMessage(const std::string& message) {
    for (int i = 0; i < 5; i++) {
        std::cout << message << std::endl;
    }
}

int main() {
    // Create threads
    std::thread t1(printMessage, "Thread 1 is running");
    std::thread t2(printMessage, "Thread 2 is running");

    // Wait for threads to finish
    t1.join();
    t2.join();

    return 0;
}
```

![image](https://github.com/user-attachments/assets/ce6a72b0-baba-4198-8da8-b571dfd7129a)
