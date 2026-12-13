# Electricity Bill Management System

A beginner-friendly Java Swing + MySQL desktop application for maintaining customer details, generating monthly electricity bills, recording payments, and viewing billing records.

## Features

- Add and view customer records.
- Generate a monthly bill using consumed units.
- View bills and payment history.
- Record a full bill payment and update its status to `PAID`.
- JDBC database connection with credentials kept outside source control.

## Technology

- Java 17
- Java Swing
- JDBC
- MySQL 8+
- Maven

## Prerequisites

Install JDK 17+, Maven, and MySQL Server. Make sure the MySQL service is running.

## Setup

1. Create the database and tables by running `database/schema.sql` in MySQL Workbench or the MySQL command line.
2. Copy `src/main/resources/db.properties.example` to `src/main/resources/db.properties`.
3. Edit `db.properties` with your local MySQL username and password. Do not commit this file to GitHub.
4. Open a terminal in the project folder and run:

   ```bash
   mvn clean compile
   mvn exec:java -Dexec.mainClass="com.example.ebms.Main"
   ```

   If the `exec:java` command is unavailable in your Maven setup, add the Maven Exec Plugin or run the `com.example.ebms.Main` class from your IDE after Maven has downloaded dependencies.

## Demo billing slabs

The example calculator uses these rates:

| Units | Rate |
|---|---:|
| First 100 | ₹1.50/unit |
| Next 100 | ₹2.50/unit |
| Next 300 | ₹4.00/unit |
| Above 500 | ₹6.00/unit |

These are illustrative project rates, not an official electricity tariff. Change `BillCalculator.java` to use the tariff applicable to your project/demo.

## Usage

1. Start the application.
2. In **Customers**, add a customer and note the generated customer ID.
3. In **Generate Bill**, enter that customer ID and the units consumed.
4. In **Billing Records**, refresh the bill list and note the bill ID.
5. In **Payments**, enter the bill ID and the exact bill amount to record payment.
6. Refresh the records to see the updated status and payment entry.

## Database design

- `customers`: customer contact information.
- `bills`: monthly consumption, calculated amount, and payment status.
- `payments`: payment amount, date, and method.

## Important notes

- This is an educational/demo project, not a production utility billing platform.
- The sample app supports adding and viewing customers; edit/delete, authentication, PDF receipts, and partial payments are not included.
- The schema permits one bill per customer per billing month.
- Keep real customer data and database passwords out of public repositories.

## Suggested GitHub repository description

`Java Swing and MySQL desktop application for customer management, electricity bill calculation, and payment tracking.`
