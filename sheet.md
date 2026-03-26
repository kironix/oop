## 1) What is a JAVA thread?

A thread is a small unit of work (execution) inside a program. Java can run multiple threads at the same time.

---

## 2) Explain Java threads with code

```java
class A extends Thread {
    public void run() {
        System.out.println("A thread");
    }
}
public class Main {
    public static void main(String[] args) {
        A t = new A();
        t.start();
        System.out.println("Main thread");
    }
}
```

---

## 3) Thread life cycle

```text
NEW -> RUNNABLE -> RUNNING -> TERMINATED
          |            |
          |            -> WAITING / SLEEP / BLOCKED
          -> (back to RUNNABLE)
```

---

## 4) 3x3 matrix add (A+B)

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] A = new int[3][3], B = new int[3][3];

        for(int i=0;i<3;i++) for(int j=0;j<3;j++) A[i][j]=sc.nextInt();
        for(int i=0;i<3;i++) for(int j=0;j<3;j++) B[i][j]=sc.nextInt();

        for(int i=0;i<3;i++){
            for(int j=0;j<3;j++){
                System.out.print((A[i][j]+B[i][j])+" ");
            }
            System.out.println();
        }
        sc.close();
    }
}
```

---

## 5) 3x3 matrix multiply (A*B)

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] A = new int[3][3], B = new int[3][3], C = new int[3][3];

        for(int i=0;i<3;i++) for(int j=0;j<3;j++) A[i][j]=sc.nextInt();
        for(int i=0;i<3;i++) for(int j=0;j<3;j++) B[i][j]=sc.nextInt();

        for(int i=0;i<3;i++){
            for(int j=0;j<3;j++){
                int sum=0;
                for(int k=0;k<3;k++) sum += A[i][k]*B[k][j];
                C[i][j]=sum;
            }
        }

        for(int i=0;i<3;i++){
            for(int j=0;j<3;j++) System.out.print(C[i][j]+" ");
            System.out.println();
        }
        sc.close();
    }
}
```

---

## 6) 3x3 matrix subtract (A-B)

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] A = new int[3][3], B = new int[3][3];

        for(int i=0;i<3;i++) for(int j=0;j<3;j++) A[i][j]=sc.nextInt();
        for(int i=0;i<3;i++) for(int j=0;j<3;j++) B[i][j]=sc.nextInt();

        for(int i=0;i<3;i++){
            for(int j=0;j<3;j++){
                System.out.print((A[i][j]-B[i][j])+" ");
            }
            System.out.println();
        }
        sc.close();
    }
}
```

---

## 7) Add exception handling

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        try {
            Scanner sc = new Scanner(System.in);
            int a = sc.nextInt();
            int b = sc.nextInt();
            System.out.println(a / b);
            sc.close();
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        } catch (Exception e) {
            System.out.println("Invalid input");
        }
    }
}
```

---

## 8) 7 strings, 2 threads, 200ms delay, separate task

```java
import java.util.*;

class PrintStrings implements Runnable {
    ArrayList<String> a;
    int start;
    PrintStrings(ArrayList<String> a, int start){ this.a=a; this.start=start; }

    public void run() {
        for(int i=start;i<a.size();i+=2){
            System.out.println(a.get(i));
            try { Thread.sleep(200); } catch(Exception e) {}
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ArrayList<String> a = new ArrayList<>();
        a.add("A"); a.add("B"); a.add("C"); a.add("D"); a.add("E"); a.add("F"); a.add("G");

        new Thread(new PrintStrings(a,0)).start();
        new Thread(new PrintStrings(a,1)).start();
    }
}
```

---

## 9) 12 chars: one thread vowels, one consonants

```java
import java.util.*;

class PrintVowels implements Runnable {
    ArrayList<Character> a;
    PrintVowels(ArrayList<Character> a){ this.a=a; }
    public void run() {
        for(char c: a){
            char x = Character.toLowerCase(c);
            if(x=='a'||x=='e'||x=='i'||x=='o'||x=='u') System.out.println(c);
        }
    }
}

class PrintConsonants implements Runnable {
    ArrayList<Character> a;
    PrintConsonants(ArrayList<Character> a){ this.a=a; }
    public void run() {
        for(char c: a){
            char x = Character.toLowerCase(c);
            if(Character.isLetter(x) && !(x=='a'||x=='e'||x=='i'||x=='o'||x=='u')) System.out.println(c);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ArrayList<Character> a = new ArrayList<>();
        a.add('A'); a.add('b'); a.add('c'); a.add('E'); a.add('x'); a.add('i');
        a.add('O'); a.add('t'); a.add('u'); a.add('Z'); a.add('#'); a.add('m');

        new Thread(new PrintVowels(a)).start();
        new Thread(new PrintConsonants(a)).start();
    }
}
```

---

## 10) 10 integers using foreach loop + 2 threads

```java
import java.util.*;

class PrintAll implements Runnable {
    ArrayList<Integer> a;
    PrintAll(ArrayList<Integer> a){ this.a=a; }
    public void run() {
        for(int x: a) System.out.println(x);
    }
}

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> a = new ArrayList<>();
        for(int i=1;i<=10;i++) a.add(i);

        new Thread(new PrintAll(a)).start();
        new Thread(new PrintAll(a)).start();
    }
}
```

---

## 11) Exam table SQL + JSP insert + 3 threads (2/3/5)

**SQL**

```sql
CREATE TABLE Exam (
  ExamID NUMBER PRIMARY KEY,
  CourseCode VARCHAR2(20),
  ExamDate DATE,
  DurationMinutes NUMBER CHECK (DurationMinutes > 0),
  Venue VARCHAR2(50)
);
```

**JSP insert (only execution code)**

```jsp
<%@ page import="java.sql.*" %>
<%
try{
    Class.forName("oracle.jdbc.driver.OracleDriver");
    Connection con = DriverManager.getConnection(
        "jdbc:oracle:thin:@localhost:1521:XE","USERNAME","PASSWORD");

    PreparedStatement ps = con.prepareStatement(
        "INSERT INTO Exam VALUES(?,?,?,?,?)");

    ps.setInt(1, Integer.parseInt(request.getParameter("ExamID")));
    ps.setString(2, request.getParameter("CourseCode"));
    ps.setDate(3, java.sql.Date.valueOf(request.getParameter("ExamDate")));
    ps.setInt(4, Integer.parseInt(request.getParameter("DurationMinutes")));
    ps.setString(5, request.getParameter("Venue"));

    ps.executeUpdate();
    out.println("Inserted");
    ps.close();
    con.close();
}catch(SQLException e){
    out.println("SQL Error");
}
%>
```

**3 threads (multiples of 2/3/5)**

```java
class M implements Runnable{
    int X, m;
    M(int X,int m){this.X=X; this.m=m;}
    public void run(){
        for(int i=1;i<=X;i++) if(i%m==0) System.out.println(i);
    }
}
public class Main{
    public static void main(String[] args){
        int X = 123;
        new Thread(new M(X,2)).start();
        new Thread(new M(X,3)).start();
        new Thread(new M(X,5)).start();
    }
}
```

---

## 12) Teacher table SQL + JSP select by department + 3 threads odd numbers

**SQL**

```sql
CREATE TABLE Teacher (
  TeacherID NUMBER PRIMARY KEY,
  Name VARCHAR2(50),
  Email VARCHAR2(100) UNIQUE,
  Department VARCHAR2(50),
  Contact VARCHAR2(30)
);
```

**JSP select**

```jsp
<%@ page import="java.sql.*" %>
<%
try{
    Class.forName("oracle.jdbc.driver.OracleDriver");
    Connection con = DriverManager.getConnection(
        "jdbc:oracle:thin:@localhost:1521:XE","USERNAME","PASSWORD");

    PreparedStatement ps = con.prepareStatement(
        "SELECT * FROM Teacher WHERE Department=?");
    ps.setString(1, request.getParameter("Department"));

    ResultSet rs = ps.executeQuery();
    while(rs.next()){
        out.println(rs.getInt("TeacherID")+" "+rs.getString("Name")+"<br>");
    }
    rs.close(); ps.close(); con.close();
}catch(Exception e){
    out.println("Error");
}
%>
```

**3 threads odd numbers**

```java
class Odd implements Runnable{
    int X;
    Odd(int X){this.X=X;}
    public void run(){
        for(int i=1;i<=X;i+=2) System.out.println(i);
    }
}
public class Main{
    public static void main(String[] args){
        int X = 123;
        new Thread(new Odd(X)).start();
        new Thread(new Odd(X)).start();
        new Thread(new Odd(X)).start();
    }
}
```

---

## 13) Employee table SQL + JSP update salary + 3 threads prime numbers

**SQL**

```sql
CREATE TABLE Employee (
  EmpID NUMBER PRIMARY KEY,
  EmpName VARCHAR2(50),
  Salary NUMBER NOT NULL,
  Designation VARCHAR2(50),
  Phone VARCHAR2(30)
);
```

**JSP update**

```jsp
<%@ page import="java.sql.*" %>
<%
try{
    Class.forName("oracle.jdbc.driver.OracleDriver");
    Connection con = DriverManager.getConnection(
        "jdbc:oracle:thin:@localhost:1521:XE","USERNAME","PASSWORD");

    PreparedStatement ps = con.prepareStatement(
        "UPDATE Employee SET Salary=? WHERE EmpID=?");
    ps.setDouble(1, Double.parseDouble(request.getParameter("Salary")));
    ps.setInt(2, Integer.parseInt(request.getParameter("EmpID")));

    ps.executeUpdate();
    out.println("Updated");
    ps.close(); con.close();
}catch(Exception e){
    out.println("Error");
}
%>
```

**3 threads prime numbers**

```java
class Prime implements Runnable{
    int X;
    Prime(int X){this.X=X;}
    boolean isPrime(int n){
        if(n<2) return false;
        for(int i=2;i*i<=n;i++) if(n%i==0) return false;
        return true;
    }
    public void run(){
        for(int i=1;i<=X;i++) if(isPrime(i)) System.out.println(i);
    }
}
public class Main{
    public static void main(String[] args){
        int X = 123;
        new Thread(new Prime(X)).start();
        new Thread(new Prime(X)).start();
        new Thread(new Prime(X)).start();
    }
}
```

---

## 14) Course + VideoCourse + TextCourse + interface

```java
interface AssessmentPolicy{
    double calculateScore(int total, int obtained);
}

class Course{
    private String courseId, courseName, instructor;
    private boolean isAvailable;

    Course(String id,String name,String ins,boolean av){
        courseId=id; courseName=name; instructor=ins; isAvailable=av;
    }
    public void enrollStudent(){ isAvailable=false; }
}

class VideoCourse extends Course implements AssessmentPolicy{
    VideoCourse(String id,String name,String ins,boolean av){ super(id,name,ins,av); }
    public double calculateScore(int total,int obtained){
        return obtained*100.0/total;
    }
}

class TextCourse extends Course implements AssessmentPolicy{
    TextCourse(String id,String name,String ins,boolean av){ super(id,name,ins,av); }
    public double calculateScore(int total,int obtained){
        double s = obtained*100.0/total;
        return s + s*0.05;
    }
}

public class CourseSystem{
    public static void main(String[] args){
        VideoCourse v = new VideoCourse("1","Java","Sir",true);
        TextCourse t = new TextCourse("2","OOP","Maam",true);

        v.enrollStudent();
        t.enrollStudent();

        System.out.println(v.calculateScore(100,80));
        System.out.println(t.calculateScore(100,80));
    }
}
```

---

## 15) Bank system

```java
class InsufficientFundsException extends Exception{
    InsufficientFundsException(){ super("Insufficient funds"); }
}

interface Transaction{
    void performTransaction(double amount);
}

class Account{
    private String accountNo, accountHolder;
    private double balance;

    Account(String no,String holder,double bal){
        accountNo=no; accountHolder=holder; balance=bal;
    }
    public String getAccountNo(){ return accountNo; }
    public String getAccountHolder(){ return accountHolder; }
    public double getBalance(){ return balance; }

    public void deposit(double amount){ balance += amount; }

    protected void withdraw(double amount) throws InsufficientFundsException{
        if(amount>balance) throw new InsufficientFundsException();
        balance -= amount;
    }

    public void displayInfo(){ System.out.println(accountNo+" "+accountHolder); }
}

class SavingsAccount extends Account implements Transaction{
    SavingsAccount(String no,String h,double b){ super(no,h,b); }
    public void displayInfo(){ System.out.println("Savings "+getAccountNo()+" "+getAccountHolder()); }
    public void performTransaction(double amount){
        try{ withdraw(amount); System.out.println("Withdrawn"); }
        catch(Exception e){ System.out.println("Error"); }
    }
}

class CheckingAccount extends Account implements Transaction{
    CheckingAccount(String no,String h,double b){ super(no,h,b); }
    public void displayInfo(){ System.out.println("Checking "+getAccountNo()+" "+getAccountHolder()); }
    public void performTransaction(double amount){
        try{ withdraw(amount); System.out.println("Withdrawn"); }
        catch(Exception e){ System.out.println("Error"); }
    }
}

public class BankSystem{
    public static void main(String[] args){
        SavingsAccount s = new SavingsAccount("S1","A",200);
        CheckingAccount c = new CheckingAccount("C1","B",100);
        s.displayInfo(); s.performTransaction(300);
        c.displayInfo(); c.performTransaction(50);
    }
}
```

---

## 16) Course enrollment system

```java
interface EnrollmentPolicy{
    void register();
}

class Course{
    private String courseId, courseName;
    private int maxSeats, enrolledStudents;

    Course(String id,String name,int max,int en){
        courseId=id; courseName=name; maxSeats=max; enrolledStudents=en;
    }
    public String getCourseId(){ return courseId; }
    public String getCourseName(){ return courseName; }

    protected void enrollStudent(){
        if(enrolledStudents>=maxSeats) throw new IllegalStateException();
        enrolledStudents++;
    }
    public void displayInfo(){ System.out.println(courseId+" "+courseName); }
}

class OnlineCourse extends Course implements EnrollmentPolicy{
    OnlineCourse(String id,String name,int max,int en){ super(id,name,max,en); }
    public void displayInfo(){ System.out.println("Online "+getCourseId()+" "+getCourseName()); }
    public void register(){
        try{ enrollStudent(); System.out.println("Registered"); }
        catch(Exception e){ System.out.println("Error"); }
    }
}

class OfflineCourse extends Course implements EnrollmentPolicy{
    OfflineCourse(String id,String name,int max,int en){ super(id,name,max,en); }
    public void displayInfo(){ System.out.println("Offline "+getCourseId()+" "+getCourseName()); }
    public void register(){
        try{ enrollStudent(); System.out.println("Registered"); }
        catch(Exception e){ System.out.println("Error"); }
    }
}

public class CourseSystem{
    public static void main(String[] args){
        OnlineCourse o = new OnlineCourse("1","Web",1,1);
        OfflineCourse f = new OfflineCourse("2","Lab",2,0);
        o.displayInfo(); o.register();
        f.displayInfo(); f.register();
    }
}
```

---

## 17) Two threads (Thread): Fibonacci 10 + prime 10

```java
class Fib extends Thread{
    public void run(){
        int a=0,b=1;
        for(int i=1;i<=10;i++){
            System.out.println(a);
            int c=a+b; a=b; b=c;
        }
    }
}
class Prime extends Thread{
    boolean isPrime(int n){
        if(n<2) return false;
        for(int i=2;i*i<=n;i++) if(n%i==0) return false;
        return true;
    }
    public void run(){
        int cnt=0,n=2;
        while(cnt<10){
            if(isPrime(n)){ System.out.println(n); cnt++; }
            n++;
        }
    }
}
public class Main{
    public static void main(String[] args){
        new Fib().start();
        new Prime().start();
    }
}
```

---

## 18) Two threads (Runnable): even 2–20 & odd 1–19

```java
class Even implements Runnable{
    public void run(){ for(int i=2;i<=20;i+=2) System.out.println(i); }
}
class Odd implements Runnable{
    public void run(){ for(int i=1;i<=19;i+=2) System.out.println(i); }
}
public class Main{
    public static void main(String[] args){
        new Thread(new Even()).start();
        new Thread(new Odd()).start();
    }
}
```

---

## 19) Two threads: numbers 1–5 and letters A–E

```java
class Num implements Runnable{
    public void run(){ for(int i=1;i<=5;i++) System.out.println(i); }
}
class Let implements Runnable{
    public void run(){ for(char c='A';c<='E';c++) System.out.println(c); }
}
public class Main{
    public static void main(String[] args){
        new Thread(new Num()).start();
        new Thread(new Let()).start();
    }
}
```
