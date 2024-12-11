# Object Relationships (Association, Aggregation, Composition)
Object relationships describe the ways in which objects interact and depend on each other. These relationships define how objects are associated, combined, or composed to create a modular and flexible system. The primary types of object relationships include Association, Aggregation, and Composition. Association is a relationship between two or more objects where they are connected to work together while maintaining their independence. It represents a "uses" or "works with" relationship between classes. Aggregation is a specialized form of association where one object (the "whole") contains other objects (the "parts"), but the parts can exist independently of the whole. It represents a "has-a" relationship. Composition is a stronger form of aggregation where the "whole" owns the "parts," and the parts cannot exist independently of the whole. It represents a "contains-a" relationship.

```java
class Teacher {
    String name;
    Teacher(String name) { this.name = name; }
}

class Student {
    String name;
    Teacher teacher;
    Student(String name, Teacher teacher) {
        this.name = name;
        this.teacher = teacher;
    }
}

public class Main {
    public static void main(String[] args) {
        Teacher teacher = new Teacher("Mr. Smith");
        Student student = new Student("Alice", teacher);
        System.out.println(student.name + " is taught by " + student.teacher.name);
    }
}
```

```cpp
class Professor {
public:
    string name;
    Professor(string name) : name(name) {}
};

class Department {
public:
    string name;
    vector<Professor*> professors;
    Department(string name) : name(name) {}
    void addProfessor(Professor* prof) {
        professors.push_back(prof);
    }
};

int main() {
    Professor prof1("Dr. Jones");
    Professor prof2("Dr. Smith");
    Department dept("Computer Science");
    dept.addProfessor(&prof1);
    dept.addProfessor(&prof2);
    cout << dept.name << " department professors: " << prof1.name << ", " << prof2.name << endl;
    return 0;
}
```

```py
class Engine:
    def __init__(self, horsepower):
        self.horsepower = horsepower

class Car:
    def __init__(self, model, engine_horsepower):
        self.model = model
        self.engine = Engine(engine_horsepower)

car = Car("Toyota", 120)
print(f"The {car.model} has an engine with {car.engine.horsepower} horsepower.")
```