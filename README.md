# ATM Simulator

A simple **ATM Management System** built using **Java Swing** and **MySQL**.
This project simulates basic ATM operations such as login, deposit, withdrawal, balance enquiry and PIN change.

## Features

* User login using Card Number and PIN
* New bank account registration
* Auto-generated Card Number and PIN
* Deposit money
* Withdraw money
* Fast Cash option
* Balance enquiry
* Mini statement
* Change ATM PIN
* Simple transaction menu

## Technologies Used

* **Java**
* **Java Swing / AWT** – GUI
* **MySQL** – Database
* **JDBC** – Database connectivity
* **JCalendar** – Date selection in signup form

## Project Structure

```text
ATM-Simulator/
│
├── Login.java
├── Signup.java
├── Signup2.java
├── Signup3.java
├── Transactions.java
├── Deposit.java
├── Withdrawl.java
├── FastCash.java
├── BalanceEnquiry.java
├── MiniStatement.java
├── Pin.java
└── Conn.java
```

## How It Works

1. The user logs in using their **Card Number and PIN**.
2. After successful login, the transaction menu is displayed.
3. The user can select operations such as:

   * Deposit
   * Withdraw
   * Fast Cash
   * Balance Enquiry
   * Mini Statement
   * PIN Change
4. All account and transaction-related data is stored in **MySQL** using JDBC.

## Requirements

Before running the project, make sure you have:

* JDK 8 or above
* MySQL Server
* MySQL Connector/J
* JCalendar library

## Database Setup

Create a MySQL database:

```sql
CREATE DATABASE bankmanagementsystem;
```

Then create the required tables according to the fields used in the Java classes.

Update your MySQL username and password in `Conn.java`:

```java
DriverManager.getConnection(
    "jdbc:mysql:///bankmanagementsystem",
    "root",
    "root"
);
```

Change the username and password according to your MySQL setup.

## Running the Project

1. Clone the repository.
2. Open the project in **IntelliJ IDEA / Eclipse / NetBeans**.
3. Add the MySQL Connector/J and JCalendar JAR files.
4. Create and configure the MySQL database.
5. Run `Login.java`.

## What I Learned

While building this project, I practiced:

* Java OOP concepts
* Java Swing GUI development
* JDBC and MySQL connectivity
* SQL queries
* Handling user input and validation
* Connecting a Java application with a database
* Working with multiple Java classes

## Note

This project was created for **learning and practice purposes** to understand how a Java desktop application can interact with a MySQL database.
