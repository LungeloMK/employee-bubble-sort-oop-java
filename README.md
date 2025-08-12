# Employee Bubble Sort (OOP in Java)

##  Overview
This Java program demonstrates sorting an `ArrayList` of `Employee` objects by their IDs using **manual bubble sort**.  
It shows basic **Object-Oriented Programming (OOP)** concepts including encapsulation and working with lists of objects.

---

##  Features
- `Employee` class with `id` and `name`.
- Manual bubble sort implementation to order employees by ID.
- Simple and clear output of sorted employees.

---

##  Technologies Used
- **Java** (JDK 8 or higher)

---

##  Code

### Employee.java
```java
public class Employee {
    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    @Override
    public String toString() {
        return "Employee{id=" + id + ", name='" + name + "'}";
    }
}
