# Attributes / Properties
Attributes, also known as properties, are tools used to modify the behavior of compilers by adding or removing possible warnings that may appear.

```c++
[[nodiscard]] int compute();  // Warns if the return value is ignored

[[deprecated("Use newFunction() instead")]]
void oldFunction();  // Generates a warning if used

```

![image](https://github.com/user-attachments/assets/27c7072f-5b6c-42c9-877f-2ea9630dd41f)
