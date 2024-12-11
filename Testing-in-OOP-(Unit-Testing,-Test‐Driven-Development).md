# Testing in OOP (Unit Testing, Test-Driven Development)
Testing refers to the process of evaluating and verifying the behavior, correctness, and functionality of a program or its individual components. Testing is crucial in ensuring that the system meets its requirements and works as expected. There are various approaches to testing, such as Unit Testing and Test-Driven Development (TDD), which are commonly used in OOP to maintain code quality and reduce defects. Unit Testing involves testing individual components or "units" of a software system in isolation to verify that they function as expected. A unit could be a single method, function, or class. Test-Driven Development (TDD) is a software development approach where tests are written before the actual code.

```cpp
class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }
    int subtract(int a, int b) {
        return a - b;
    }
};

// Unit test for add() method
void testAdd() {
    Calculator calc;
    assert(calc.add(2, 3) == 5); // Test case: 2 + 3 should equal 5
}

// Unit test for subtract() method
void testSubtract() {
    Calculator calc;
    assert(calc.subtract(5, 3) == 2); // Test case: 5 - 3 should equal 2
}
```

```cpp
void testMultiply() {
    Calculator calc;
    assert(calc.multiply(2, 3) == 6); // Test case: 2 * 3 should equal 6
}
```