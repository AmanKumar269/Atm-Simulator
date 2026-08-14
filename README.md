# ATM Simulator 🏧

A desktop **ATM Management System** built with **Java Swing** (GUI) and **MySQL** (JDBC) that simulates real-world ATM operations — from opening a new bank account to withdrawing cash and checking your balance.

---

## ✨ Features

- **User Login** — Secure sign-in using Card Number and PIN
- **New Account Signup** — Multi-page application form (Personal Details → Additional Details → Account Details) with an auto-generated card number and application form number
- **Deposit** — Add money to your account
- **Cash Withdrawal** — Withdraw money with a maximum limit check (₹10,000)
- **Fast Cash** — One-tap withdrawal for preset amounts (₹100 to ₹10,000)
- **Balance Enquiry** — Instantly check your current balance
- **Mini Statement** — View recent account/transaction details
- **PIN Change** — Update your ATM PIN securely
- **Exit / Transaction Menu** — Simple navigation between all ATM operations

---

## 🛠️ Tech Stack

| Component        | Technology                          |
|-------------------|--------------------------------------|
| Language          | Java                                 |
| GUI               | Java Swing (AWT)                     |
| Database          | MySQL                                |
| DB Connectivity   | JDBC (`com.mysql.cj.jdbc.Driver`)    |
| Extra Library     | [JCalendar](https://toedter.com/jcalendar/) (`JDateChooser` for date picking in Signup) |

---

## 📂 Project Structure

```
java code/
├── Login.java           # Login screen (entry point)
├── Signup.java          # New account signup - Page 1 (Personal Details)
├── Signup2.java         # New account signup - Page 2 (Additional Details)
├── Signup3.java         # New account signup - Page 3 (Account Details)
├── Transactions.java    # Main transaction menu after login
├── Deposit.java         # Deposit money
├── Withdrawl.java       # Cash withdrawal
├── FastCash.java        # Quick withdrawal for fixed amounts
├── BalanceEnquiry.java  # Check account balance
├── MiniStatement.java   # View mini statement
├── Pin.java             # Change ATM PIN
└── Conn.java            # MySQL database connection class
```

---

## ⚙️ Prerequisites

- JDK 8 or above
- MySQL Server
- MySQL Connector/J (JDBC driver)
- JCalendar library (for the date picker used in Signup)

---

## 🚀 Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/AmanKumar269/ATM-Simulator.git
   cd ATM-Simulator
   ```

2. **Create the database**

   Create a MySQL database named `bankmanagementsystem` and a `login` table with the required columns (card number, PIN, name, balance, etc.).

   ```sql
   CREATE DATABASE bankmanagementsystem;
   USE bankmanagementsystem;

   CREATE TABLE login (
       cardnumber VARCHAR(20),
       pin VARCHAR(10),
       balance DOUBLE
       -- add other columns used by your Signup forms as needed
   );
   ```

3. **Update database credentials**

   By default, the app connects using:
   ```java
   DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "root", "root");
   ```
   Update the username/password in `Conn.java` to match your local MySQL setup.

4. **Add required libraries**

   Add the following JARs to your project's build path:
   - MySQL Connector/J
   - JCalendar (`jcalendar-x.x.x.jar`)

5. **Run the application**

   Compile and run `Login.java` — this is the entry point of the application.
   ```bash
   javac -d bin src/prog/*.java
   java -cp "bin;lib/*" prog.Login
   ```

---

## 🖼️ Screens Overview

1. **Login Screen** — Enter Card Number & PIN to access your account
2. **Signup Screens (3 pages)** — Fill personal, additional, and account details to open a new account and get a card number
3. **Transactions Menu** — Choose from Deposit, Withdraw, Fast Cash, Mini Statement, PIN Change, or Balance Enquiry

---

## 📌 Notes

- This project is built for **educational purposes** to demonstrate Java Swing GUI development combined with JDBC database operations.
- Make sure MySQL service is running before launching the application.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is open-source and available for learning purposes.
