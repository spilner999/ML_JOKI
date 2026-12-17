# ML_JOKI — Mobile Legends Joki Service Database Management System

**Database Management System Project — INF209 Basis Data**  
**Universitas Pembangunan Jaya | Informatika | 2026**

---

## Project Team

| No. | Name | Student ID |
|---|---|---|
| 1 | Azriel Ahsan | 2025071007 |
| 2 | Muhammad Al Farel Ariansyah | 2025071038 |

---

## 1. Project Overview

**ML_JOKI** is a relational database management project designed to model and manage the business operations of a Mobile Legends: Bang Bang (MLBB) account-boosting and gaming assistance service.

The project focuses on developing a structured database system capable of managing customers, service providers (jokis), service packages, orders, payments, order progress, and customer reviews.

The database is developed using **Oracle AI Database 26ai** and implemented through SQL and PL/SQL.

This project demonstrates the practical application of database design, relational modeling, data integrity, SQL operations, transaction management, database optimization, and procedural database programming.

The primary objective is to build a consistent, structured, and maintainable database that represents the operational workflow of a digital gaming service business.

## 2. Project Objectives

The main objectives are:

- Design and implement a relational database based on business requirements.
- Establish relationships between customers, service providers, services, and transactions.
- Maintain data consistency through primary keys, foreign keys, and database constraints.
- Implement SQL operations for data manipulation and business reporting.
- Apply views, indexes, and triggers to support database operations.
- Demonstrate transaction management using COMMIT, ROLLBACK, and SAVEPOINT.
- Implement PL/SQL features for procedural database operations.
- Evaluate database integrity and query execution.

## 3. System Scope

The database focuses on the following operational processes:

1. Customer management.
2. Joki (service provider) management.
3. Service catalog management.
4. Order creation and management.
5. Payment recording and monitoring.
6. Joki assignment and order progress tracking.
7. Customer review management.
8. Business reporting and data analysis.

### System Limitations

This project focuses on the database layer rather than a complete web or mobile application.

The system does not directly integrate with Mobile Legends game servers and does not automate in-game activities.

All development and testing data are intended to be synthetic. The database design does not require customer passwords, OTPs, authentication tokens, or other sensitive gaming credentials.

## 4. Database Architecture

The database consists of seven core relational tables.

| Table | Description |
|---|---|
| `ML_PELANGGAN` | Stores customer information and contact details. |
| `ML_JOKI` | Stores service provider information and availability status. |
| `ML_LAYANAN` | Stores available service packages, rank targets, prices, and estimated completion time. |
| `ML_PESANAN` | Stores customer orders, selected services, assigned jokis, and order status. |
| `ML_PEMBAYARAN` | Stores payment transactions and payment statuses. |
| `ML_PROGRES_PESANAN` | Records order progress and status changes. |
| `ML_ULASAN` | Stores customer ratings and reviews. |

### Database Relationships

The relational structure follows these primary business relationships:

- One customer can create multiple orders.
- One service can be associated with multiple orders.
- One joki can handle multiple orders over time.
- One order can have multiple payment records.
- One order can have multiple progress records.
- One order can have a maximum of one customer review.

Primary keys and foreign keys are used to maintain relational integrity between tables.

## 5. Technology Stack

| Component | Technology |
|---|---|
| Database Management System | Oracle AI Database 26ai |
| Database Language | SQL |
| Procedural Language | PL/SQL |
| Database Development Environment | Oracle SQL Developer |
| Additional Development Environment | Visual Studio Code |
| Database Service | FREEPDB1 |
| Schema | ML_JOKI |
| Version Control | Git / GitHub |

## 6. Database Implementation

The implementation covers several important database development components.

### 6.1 Data Definition Language (DDL)

DDL operations are used to create and configure database structures.

Implemented components include:

- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- UNIQUE
- CHECK constraints
- Identity columns

### 6.2 Data Manipulation Language (DML)

DML operations manage records within the database.

Implemented operations include:

- INSERT
- UPDATE
- DELETE

Synthetic records are used to demonstrate the database workflow.

### 6.3 Data Query Language (DQL)

SQL queries are developed to retrieve and analyze business information.

Implemented query techniques include:

- SELECT
- WHERE
- ORDER BY
- INNER JOIN
- LEFT JOIN
- GROUP BY
- HAVING
- Subqueries
- Aggregate functions

### 6.4 Views

Database views are implemented to simplify data retrieval and provide structured access to information.

The implementation includes simple, joined, and aggregate view concepts.

### 6.5 Indexing and Optimization

Indexes are implemented to support data retrieval and improve query performance.

Query optimization is also included in the project scope through execution-plan analysis.

### 6.6 Transaction Management

Transaction control operations are included:

- COMMIT
- ROLLBACK
- SAVEPOINT

These operations demonstrate how database changes can be committed or reverted.

### 6.7 PL/SQL Implementation

Procedural database programming is included through:

- Triggers
- Cursors
- Exception handling
- Automated database operations

These components support business rules and database-level processing.

## 7. Implementation Summary

The current database implementation has the following recorded inventory:

| Component | Recorded Result |
|---|---:|
| Core Tables | 7 |
| Views | 3 |
| Indexes | 16 |
| Constraints | 61 |
| Triggers | 4 |
| Total Test Records | 60 |

### Initial Data Distribution

| Table | Records |
|---|---:|
| ML_PELANGGAN | 8 |
| ML_JOKI | 5 |
| ML_LAYANAN | 5 |
| ML_PESANAN | 10 |
| ML_PEMBAYARAN | 12 |
| ML_PROGRES_PESANAN | 15 |
| ML_ULASAN | 5 |
| **Total** | **60** |

*Note: These figures represent the recorded implementation inventory and data counts. They do not imply that every functional test has passed.*

## 8. Business Intelligence and Reporting

The database supports business-oriented queries that can be used to evaluate operational performance.

Examples include:

- Total orders handled by each joki.
- Total successful payment transactions.
- Revenue generated from completed transactions.
- Most frequently ordered services.
- Customer transaction history.
- Customer ratings and average review scores.
- Order progress and status monitoring.

These queries demonstrate how relational database systems can support operational reporting and business decision-making.

## 9. Repository Structure

The repository contains SQL scripts used throughout the database development process.

## 10. Installation and Execution

To reproduce the database implementation, follow these steps.

### Prerequisites

- Oracle AI Database 26ai.
- Oracle SQL Developer or a compatible Oracle SQL development environment.
- Access to the FREEPDB1 database service.
- A database account with the required privileges.

### Step 1 — Create or Access the Database Schema

Connect to the Oracle database using the project schema:

```text
Username: ML_JOKI
Service Name: FREEPDB1
```

### Step 2 — Open the SQL Scripts

Open the SQL scripts available in the repository.

### Step 3 — Execute the Preparation Script

Execute the preparation script according to the database setup requirements.

### Step 4 — Execute the Main SQL Script

Run the main SQL implementation script in the intended execution order.

The script contains the database structures, data operations, queries, and additional database implementations.

### Step 5 — Verify the Database

Verify the created tables, records, constraints, views, indexes, and other database objects using Oracle data dictionary queries.

**Important:** Execute the scripts using the intended schema and verify existing objects before rerunning creation statements.

## 11. Testing and Validation

Testing was conducted through SQL execution and database result inspection.

The implementation includes testing activities involving:

- Database object creation.
- Data insertion and retrieval.
- Relational queries.
- Data integrity constraints.
- Database object verification.
- Transaction operations.
- PL/SQL implementation.

Some advanced functional tests and edge cases remain incompletely validated due to project time constraints.

One identified issue involved a duplicate identifier during the execution of an audit-status trigger (`ORA-00001`). This remains a known limitation and should be addressed before considering the trigger fully validated.

Therefore, the current implementation should be considered a completed core database development with some outstanding validation activities, rather than a fully production-validated system.

## 12. Academic Context

**Course:** INF209 – Database Management  
**Institution:** Universitas Pembangunan Jaya  
**Study Program:** Informatika  
**Project:** Mobile Legends Joki Service Database Management System  
**Academic Year:** 2026

## 13. Authors

**Azriel Ahsan**  
**Muhammad Al Farel Ariansyah**

Universitas Pembangunan Jaya  
Informatika — 2026
