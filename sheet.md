## 1) Two Threads: Fibonacci + Prime

```java
class FibonacciThread extends Thread {
    public void run() {
        int a = 0, b = 1;
        for (int i = 1; i <= 10; i++) {
            System.out.println("Fibonacci: " + a);
            int c = a + b;
            a = b;
            b = c;
        }
    }
}

class PrimeThread extends Thread {
    private boolean isPrime(int x) {
        if (x < 2) return false;
        for (int i = 2; i * i <= x; i++) {
            if (x % i == 0) return false;
        }
        return true;
    }

    public void run() {
        int count = 0, num = 2;
        while (count < 10) {
            if (isPrime(num)) {
                System.out.println("Prime: " + num);
                count++;
            }
            num++;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t1 = new FibonacciThread();
        Thread t2 = new PrimeThread();
        t1.start();
        t2.start();
    }
}
```

---

## 2) Two Threads: Even 2–20 + Odd 1–19 

```java
class EvenTask implements Runnable {
    public void run() {
        for (int i = 2; i <= 20; i += 2) {
            System.out.println("Even: " + i);
        }
    }
}

class OddTask implements Runnable {
    public void run() {
        for (int i = 1; i <= 19; i += 2) {
            System.out.println("Odd: " + i);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(new EvenTask());
        Thread t2 = new Thread(new OddTask());
        t1.start();
        t2.start();
    }
}
```

---

## 3) Two Threads: Numbers 1–5 + Letters A–E 

```java
class NumberThread extends Thread {
    public void run() {
        for (int i = 1; i <= 5; i++) System.out.println("Number: " + i);
    }
}

class LetterThread extends Thread {
    public void run() {
        for (char c = 'A'; c <= 'E'; c++) System.out.println("Letter: " + c);
    }
}

public class Main {
    public static void main(String[] args) {
        new NumberThread().start();
        new LetterThread().start();
    }
}
```

---

## 4) Employee → Manager/Developer + Interface WorkPolicy 

```java
interface WorkPolicy {
    int workHours();
}

class Employee {
    private int id;
    private String name;
    private double salary;

    public Employee(int id, String name, double salary) {
        this.id = id; this.name = name; this.salary = salary;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public double getSalary() { return salary; }

    public void setName(String name) { this.name = name; }
    public void setSalary(double salary) { this.salary = salary; }

    public double calculateBonus() { return 0; } // overridden
}

class Manager extends Employee implements WorkPolicy {
    public Manager(int id, String name, double salary) { super(id, name, salary); }
    @Override public double calculateBonus() { return getSalary() * 0.20; }
    @Override public int workHours() { return 9; }
}

class Developer extends Employee implements WorkPolicy {
    public Developer(int id, String name, double salary) { super(id, name, salary); }
    @Override public double calculateBonus() { return getSalary() * 0.10; }
    @Override public int workHours() { return 8; }
}

public class CompanySystem {
    public static void main(String[] args) {
        Manager m = new Manager(1, "Alex", 50000);
        Developer d = new Developer(2, "Kiron", 40000);

        System.out.println("Manager Bonus: " + m.calculateBonus());
        System.out.println("Manager Work Hours: " + m.workHours());

        System.out.println("Developer Bonus: " + d.calculateBonus());
        System.out.println("Developer Work Hours: " + d.workHours());
    }
}
```

---

## 5) Vehicle Rental: Vehicle → Car/Bike + RentalPolicy 

```java
interface RentalPolicy {
    int calculateRentalFee(int days);
}

class Vehicle {
    private int id;
    private String model;
    private String type;
    private boolean isAvailable;

    public Vehicle(int id, String model, String type) {
        this.id = id; this.model = model; this.type = type;
        this.isAvailable = true;
    }

    public int getId() { return id; }
    public String getModel() { return model; }
    public String getType() { return type; }
    public boolean isAvailable() { return isAvailable; }

    public void rentVehicle() { isAvailable = false; }
}

class Car extends Vehicle implements RentalPolicy {
    public Car(int id, String model) { super(id, model, "Car"); }
    public int calculateRentalFee(int days) { return days * 1000; }
}

class Bike extends Vehicle implements RentalPolicy {
    public Bike(int id, String model) { super(id, model, "Bike"); }
    public int calculateRentalFee(int days) { return days * 500; }
}

public class RentalSystem {
    public static void main(String[] args) {
        Car car = new Car(101, "Toyota Axio");
        Bike bike = new Bike(201, "Yamaha");

        car.rentVehicle();
        System.out.println("Car available? " + car.isAvailable());
        System.out.println("Car fee (3 days): " + car.calculateRentalFee(3));

        bike.rentVehicle();
        System.out.println("Bike available? " + bike.isAvailable());
        System.out.println("Bike fee (4 days): " + bike.calculateRentalFee(4));
    }
}
```

---

## 6) Online Learning: Course → VideoCourse/TextCourse + AssessmentPolicy 

```java
interface AssessmentPolicy {
    double calculateScore(int totalMarks, int obtainedMarks);
}

class Course {
    private String courseId;
    private String courseName;
    private String instructor;
    private boolean isAvailable;

    public Course(String courseId, String courseName, String instructor) {
        this.courseId = courseId;
        this.courseName = courseName;
        this.instructor = instructor;
        this.isAvailable = true;
    }

    public String getCourseId() { return courseId; }
    public String getCourseName() { return courseName; }
    public String getInstructor() { return instructor; }
    public boolean isAvailable() { return isAvailable; }

    public void enrollStudent() { isAvailable = false; } // as given
}

class VideoCourse extends Course implements AssessmentPolicy {
    public VideoCourse(String id, String name, String ins) { super(id, name, ins); }
    public double calculateScore(int total, int obtained) {
        return (obtained * 100.0) / total;
    }
}

class TextCourse extends Course implements AssessmentPolicy {
    public TextCourse(String id, String name, String ins) { super(id, name, ins); }
    public double calculateScore(int total, int obtained) {
        double base = (obtained * 100.0) / total;
        return base + (base * 0.05);
    }
}

public class CourseSystem {
    public static void main(String[] args) {
        VideoCourse v = new VideoCourse("C101", "DSA Video", "Mr. A");
        TextCourse t = new TextCourse("C102", "OOP Text", "Mr. B");

        v.enrollStudent();
        t.enrollStudent();

        System.out.println("Video score: " + v.calculateScore(100, 80));
        System.out.println("Text score (+5%): " + t.calculateScore(100, 80));
    }
}
```

---

## 7) Bank System: Account + Savings/Checking + Transaction + Exception Handling 

```java
class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String msg) { super(msg); }
}

interface Transaction {
    void performTransaction(double amount);
}

class Account {
    private String accountNo;
    private String accountHolder;
    private double balance;

    public Account(String accountNo, String accountHolder, double balance) {
        this.accountNo = accountNo;
        this.accountHolder = accountHolder;
        this.balance = balance;
    }

    public String getAccountNo() { return accountNo; }
    public String getAccountHolder() { return accountHolder; }
    public double getBalance() { return balance; }

    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    protected void withdraw(double amount) throws InsufficientFundsException {
        if (amount <= 0) throw new ArithmeticException("Withdraw amount must be positive.");
        if (amount > balance) throw new InsufficientFundsException("Not enough balance!");
        balance -= amount;
    }

    public void displayInfo() {
        System.out.println("Account No: " + accountNo + ", Holder: " + accountHolder);
    }
}

class SavingsAccount extends Account implements Transaction {
    public SavingsAccount(String no, String holder, double bal) { super(no, holder, bal); }

    @Override
    public void performTransaction(double amount) {
        try {
            withdraw(amount);
            System.out.println("Savings Withdraw Success. New balance: " + getBalance());
        } catch (InsufficientFundsException e) {
            System.out.println("Savings Error: " + e.getMessage());
        } catch (ArithmeticException e) {
            System.out.println("Savings Error: " + e.getMessage());
        } catch (Exception e) {
            System.out.println("Savings Error: " + e.getMessage());
        }
    }

    @Override
    public void displayInfo() {
        System.out.println("[Savings Account]");
        super.displayInfo();
    }
}

class CheckingAccount extends Account implements Transaction {
    public CheckingAccount(String no, String holder, double bal) { super(no, holder, bal); }

    @Override
    public void performTransaction(double amount) {
        try {
            withdraw(amount);
            System.out.println("Checking Withdraw Success. New balance: " + getBalance());
        } catch (InsufficientFundsException e) {
            System.out.println("Checking Error: " + e.getMessage());
        } catch (ArithmeticException e) {
            System.out.println("Checking Error: " + e.getMessage());
        } catch (Exception e) {
            System.out.println("Checking Error: " + e.getMessage());
        }
    }

    @Override
    public void displayInfo() {
        System.out.println("[Checking Account]");
        super.displayInfo();
    }
}

public class BankSystem {
    public static void main(String[] args) {
        SavingsAccount sa = new SavingsAccount("SA-001", "Kiron", 1000);
        CheckingAccount ca = new CheckingAccount("CA-001", "Alex", 500);

        sa.displayInfo();
        sa.performTransaction(1200);

        ca.displayInfo();
        ca.performTransaction(200);
    }
}
```

---

## 8) Course Enrollment: Course + Online/Offline + register() with Exceptions 

```java
interface EnrollmentPolicy {
    void register();
}

class Course {
    private String courseId;
    private String courseName;
    private int maxSeats;
    private int enrolledStudents;

    public Course(String courseId, String courseName, int maxSeats) {
        this.courseId = courseId;
        this.courseName = courseName;
        this.maxSeats = maxSeats;
        this.enrolledStudents = 0;
    }

    public String getCourseId() { return courseId; }
    public String getCourseName() { return courseName; }
    public int getMaxSeats() { return maxSeats; }
    public int getEnrolledStudents() { return enrolledStudents; }

    protected void enrollStudent() {
        enrolledStudents++;
    }

    public void displayInfo() {
        System.out.println("Course ID: " + courseId + ", Name: " + courseName);
    }

    protected void validateSeat() {
        if (maxSeats <= 0) throw new ArithmeticException("Invalid maxSeats.");
        if (enrolledStudents >= maxSeats) throw new IllegalStateException("Course is full!");
    }
}

class OnlineCourse extends Course implements EnrollmentPolicy {
    public OnlineCourse(String id, String name, int seats) { super(id, name, seats); }

    @Override
    public void register() {
        try {
            validateSeat();
            enrollStudent();
            System.out.println("Online registered. Total: " + getEnrolledStudents());
        } catch (ArithmeticException e) {
            System.out.println("Online Error: " + e.getMessage());
        } catch (IllegalStateException e) {
            System.out.println("Online Error: " + e.getMessage());
        }
    }

    @Override
    public void displayInfo() {
        System.out.println("[Online Course]");
        super.displayInfo();
    }
}

class OfflineCourse extends Course implements EnrollmentPolicy {
    public OfflineCourse(String id, String name, int seats) { super(id, name, seats); }

    @Override
    public void register() {
        try {
            validateSeat();
            enrollStudent();
            System.out.println("Offline registered. Total: " + getEnrolledStudents());
        } catch (ArithmeticException e) {
            System.out.println("Offline Error: " + e.getMessage());
        } catch (IllegalStateException e) {
            System.out.println("Offline Error: " + e.getMessage());
        }
    }

    @Override
    public void displayInfo() {
        System.out.println("[Offline Course]");
        super.displayInfo();
    }
}

public class CourseSystem {
    public static void main(String[] args) {
        OnlineCourse oc = new OnlineCourse("ON-1", "OOP Online", 1);
        OfflineCourse ofc = new OfflineCourse("OFF-1", "DB Offline", 2);

        oc.displayInfo();
        oc.register();
        oc.register();

        ofc.displayInfo();
        ofc.register();
    }
}
```

---

## 9) Convert Normal Code to Exception Handling 

**Given:** `A = b / c;`
**Handled version:**

```java
public class Main {
    public static void main(String[] args) {
        int b = 10;
        int c = 0;

        try {
            int A = b / c;
            System.out.println("A = " + A);
        } catch (ArithmeticException e) {
            System.out.println("Error: Division by zero is not allowed.");
        }
    }
}
```
