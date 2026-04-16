# Bank Management System

A desktop-based ATM/Bank Management System built with Java Swing and MySQL. Simulates core banking operations including account creation, login, and transactions through a graphical user interface.

---

## Features

- Multi-page account signup (personal details, additional details, account setup)
- Secure login with card number and PIN
- Deposit money
- Withdraw money (max Rs. 10,000 per transaction)
- Fast cash with preset amounts
- Balance enquiry
- Mini statement (last 6 transactions)
- PIN change

---

## Tech Stack

| Layer      | Technology              |
|------------|-------------------------|
| Language   | Java (JDK 17+)          |
| GUI        | Java Swing / AWT        |
| Database   | MySQL 8.0               |
| JDBC       | mysql-connector-java 8.0.28 |
| Date Picker| JCalendar 1.4           |

---

## Project Structure

```
Bank-Management-System-/
├── src/
│   └── bank/management/system/
│       ├── Login.java          # ATM login screen (entry point)
│       ├── Signup.java         # Signup page 1 - personal details
│       ├── Signup2.java        # Signup page 2 - additional details
│       ├── Signup3.java        # Signup page 3 - account setup
│       ├── main_Class.java     # Main transaction menu
│       ├── Deposit.java        # Deposit screen
│       ├── Withdrawl.java      # Withdrawal screen
│       ├── FastCash.java       # Fast cash screen
│       ├── BalanceEnquriy.java # Balance enquiry screen
│       ├── mini.java           # Mini statement screen
│       ├── Pin.java            # PIN change screen
│       └── Connn.java          # MySQL database connection
├── src/icon/                   # PNG image assets
├── lib/                        # External JAR dependencies
├── out/                        # Compiled class files
└── .vscode/settings.json       # VS Code classpath config
```

---

## Database Setup

### 1. Install and start MySQL

```bash
sudo apt install mysql-server
sudo systemctl start mysql
sudo mysql_secure_installation
```

### 2. Create database, tables, and user

```bash
sudo mysql
```

```sql
CREATE DATABASE bankSystem;
USE bankSystem;

CREATE TABLE signup (
    formno VARCHAR(20), name VARCHAR(50), fname VARCHAR(50),
    dob VARCHAR(20), gender VARCHAR(10), email VARCHAR(50),
    marital VARCHAR(20), address VARCHAR(100), city VARCHAR(30),
    pincode VARCHAR(10), state VARCHAR(30)
);

CREATE TABLE Signuptwo (
    formno VARCHAR(20), rel VARCHAR(20), cate VARCHAR(20),
    inc VARCHAR(20), edu VARCHAR(30), occ VARCHAR(30),
    pan VARCHAR(20), addhar VARCHAR(20), scitizen VARCHAR(5),
    eAccount VARCHAR(5)
);

CREATE TABLE signupthree (
    formno VARCHAR(20), atype VARCHAR(20), cardno VARCHAR(20),
    pin VARCHAR(10), fac VARCHAR(20)
);

CREATE TABLE login (
    formno VARCHAR(20), cardno VARCHAR(20), pin VARCHAR(10)
);

CREATE TABLE bank (
    pin VARCHAR(10), date VARCHAR(30), type VARCHAR(20), amount VARCHAR(20)
);

CREATE USER 'bankapp'@'localhost' IDENTIFIED BY 'bankpass123';
GRANT ALL PRIVILEGES ON bankSystem.* TO 'bankapp'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Running the Project

### 1. Download dependencies into `lib/`

```bash
mkdir -p lib
cd lib
wget https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.28/mysql-connector-java-8.0.28.jar
wget https://repo1.maven.org/maven2/com/toedter/jcalendar/1.4/jcalendar-1.4.jar
cd ..
```

### 2. Compile

```bash
javac -cp "lib/*" -d out src/bank/management/system/*.java
```

### 3. Run

```bash
java -cp "out:lib/*:src" bank.management.system.Login
```

---

## First Time Usage

1. Click **Sign Up** on the login screen
2. Fill in all 3 pages of the application form
3. Note your **Card Number** and **PIN** from page 3
4. Log in with those credentials
5. Use the main menu to perform transactions

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Table doesn't exist` | Missing DB tables | Re-run the SQL setup above |
| `Communications link failure` | MySQL not running | `sudo systemctl start mysql` |
| `Access denied for user` | Wrong DB credentials | Check `Connn.java` credentials |
| `NullPointerException` on image | `src/` not in classpath | Use `-cp "out:lib/*:src"` when running |
