<div align="center">

# ⚡ Electricity Billing System

**A desktop billing application built with Java Swing and MySQL/JDBC**

![Java](https://img.shields.io/badge/Java-Swing-orange?logo=java&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-JDBC-4479A1?logo=mysql&logoColor=white)
![Classes](https://img.shields.io/badge/Classes-10-blue)
![License](https://img.shields.io/badge/License-MIT-green)

*Made by **Nina** · July 2026*

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Core Features](#-core-features)
- [Architecture](#-architecture)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [How to Run](#-how-to-run)
- [Roadmap / Known Issues](#-roadmap--known-issues)
- [Credits](#-credits)

---

## 🔍 Overview

The **Electricity Billing System** is a desktop GUI application built with **Java Swing**. It lets a user manage electricity billing operations end to end — secure login, customer registration, bill calculation, bill generation, and payment — all backed by a **MySQL** database via **JDBC**.

It was built as a self-contained learning project to demonstrate a full Swing + JDBC application: multiple linked windows, form-driven data entry, SQL-backed persistence, and a simple report/printing flow.

## ✨ Core Features

| Feature | Description |
|---|---|
| 🔐 **Secure Login** | Personal login screen gates access to the system |
| 🧾 **Customer Management** | Add new customers and view all stored customer records |
| 🧮 **Bill Calculation** | Computes the electricity bill from units consumed |
| 💳 **Bill Payment** | Routes the user to an online bill payment page |
| 📄 **Bill Generation** | Produces a formatted, printable bill per customer |
| 📊 **Bill History** | Retrieves a customer's most recent bill(s) |

## 🏗 Architecture

The application is composed of **10 Java classes**, each with a single responsibility:

| Class | File | Responsibility |
|---|---|---|
| Splash Screen | `splash.java` | Startup splash screen shown on launch |
| Login | `login.java` | Authenticates the user before granting access |
| Main System | `Project.java` | Main menu / dashboard, routes to all other features |
| Add Customer | `new_customer.java` | Registers a new customer's details |
| Customer Details | `customer_details.java` | Displays stored customer records |
| Calculate Bill | `calculate_bill.java` | Computes the bill amount from units consumed |
| Pay Bill | `pay_bill.java` | Handles bill payment |
| Generate Bill | `generate_bill.java` | Produces the final formatted bill |
| Last Bill | `LastBill.java` | Retrieves a customer's most recent bill |
| DB Connection | `conn.java` | Sets up the JDBC connection to MySQL |

**Flow:** `splash.java` → `login.java` → `Project.java` (dashboard) → feature windows (`new_customer`, `customer_details`, `calculate_bill`, `pay_bill`, `generate_bill`, `LastBill`), each of which talks to MySQL through `conn.java`.

## 🗄 Database Schema

The application's database (`ebs`) contains **4 tables**:

| Table | Columns |
|---|---|
| `Login` | `UserName`, `Password` |
| `Bill` | `MeterNumber`, `Units`, `Month`, `Amount` |
| `Emp` | `Name`, `MeterNumber`, `Address`, `State`, `City`, `Email`, `Phone` |
| `Tax` | `MeterLocation`, `MeterType`, `PhaseCode`, `BillType`, `Days`, `MeterRent`, `MCB_Rent`, `ServiceRent`, `GST` |

Java communicates with these tables using **JDBC** (Java Database Connectivity), via the shared `Connection`/`Statement` set up in `conn.java`.

## 📂 Project Structure

```
Electricity_Billing_System/
├── README.md
├── .gitignore
├── src/
│   ├── Project.java           # main menu
│   ├── login.java
│   ├── splash.java
│   ├── new_customer.java
│   ├── customer_details.java
│   ├── calculate_bill.java
│   ├── pay_bill.java
│   ├── generate_bill.java
│   ├── LastBill.java
│   ├── conn.java               # JDBC setup
│   └── images/                 # icons, splash graphics
└── screenshots/
    ├── 01_login_screen.jpg
    ├── 02_main_menu.jpg
    ├── 03_add_customer.jpg
    ├── 04_calculate_bill.jpg
    ├── 05_customer_details.jpg
    └── 06_generate_bill.jpg
```

## 🖼 Screenshots

### 1. Login Screen
Secure personal login required before accessing the main system.

![Login Screen](screenshots/01_login_screen.jpg)

### 2. Main Menu
Central dashboard with access to all system features — Add Customer, Pay Bill, Generate Bill, and more.

![Main Menu](screenshots/02_main_menu.jpg)

### 3. Add Customer
Form for registering a new customer with meter number, address, and contact details.

![Add Customer](screenshots/03_add_customer.jpg)

### 4. Calculate Bill
Calculates the electricity bill amount based on units consumed.

![Calculate Bill](screenshots/04_calculate_bill.jpg)

### 5. Customer Details
Displays stored customer records retrieved from the database.

![Customer Details](screenshots/05_customer_details.jpg)

### 6. Generate Bill
Produces the final formatted bill for a customer.

![Generate Bill](screenshots/06_generate_bill.jpg)

## 🚀 How to Run

1. **Set up MySQL** — create a database and the 4 tables listed in [Database Schema](#-database-schema).
2. **Configure credentials** — update the connection details in `conn.java` to match your local MySQL setup:
   ```java
   c = DriverManager.getConnection("jdbc:mysql://localhost/ebs", "root", "password");
   ```
3. **Open the project** in IntelliJ IDEA (or any Java IDE).
4. **Add the JDBC driver** — make sure the MySQL Connector/J `.jar` is on the project's classpath.
5. **Run it** — launch `splash.java` (or `Project.java` directly) to start the application.

## 🛣 Roadmap / Known Issues

This project favors simplicity for learning purposes. A few improvements worth making before any real-world use:

- [ ] Replace string-concatenated SQL with `PreparedStatement` to prevent SQL injection
- [ ] Move DB credentials out of `conn.java` into a config file or environment variables
- [ ] Hash stored passwords instead of comparing plaintext
- [ ] Update the JDBC driver reference from the legacy `com.mysql.jdbc.Driver` to `com.mysql.cj.jdbc.Driver`
- [ ] Add unit tests around bill calculation logic

## 🙌 Credits

Made by **Nina** · July 2026
