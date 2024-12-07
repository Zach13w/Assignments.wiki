# Collections and Iterators
A collection is an object or a structure that groups multiple elements into a single unit. Collections are used to store, organize, and manage data efficiently in a program. They often provide methods for adding, removing, and accessing elements. An iterator is an object or construct that allows sequential access to elements in a collection without exposing its underlying representation. Iterators are typically used in loops to traverse collections, retrieve elements, or perform operations on them.

```c++
\\ collection
#include <vector>
#include <iostream>
using namespace std;

int main() 
{
    vector<int> numbers = {1, 2, 3, 4};  // A collection of integers
    numbers.push_back(5);  // Add an element to the collection

    for (int num : numbers) {
        cout << num << " ";  // Outputs: 1 2 3 4 5
    }
    return 0;
}
```


```c++
\\ iterators
#include <vector>
#include <iostream>
using namespace std;

int main() 
{
    vector<int> numbers = {1, 2, 3, 4, 5};
    vector<int>::iterator it;

    // Traverse the collection using an iterator
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " ";  // Outputs: 1 2 3 4 5
    }
    return 0;
}
```