# Database Engineering — MySQL & PostgreSQL

### Beginner to Advanced | SQL | Database Design | System Architecture

A comprehensive learning resource for understanding relational databases, writing SQL queries, designing scalable database schemas, managing transactions, optimizing performance, and implementing secure, production-ready database systems.

---

## Table of Contents

1. [Overview](#overview)
2. [Learning Objectives](#learning-objectives)
3. [Database Fundamentals](#database-fundamentals)
4. [SQL Language Categories](#sql-language-categories)
5. [Database Design & Architecture](#database-design--architecture)
6. [MySQL & PostgreSQL](#mysql--postgresql)
7. [SQL Queries: Beginner to Advanced](#sql-queries-beginner-to-advanced)
8. [Relationships & Joins](#relationships--joins)
9. [Normalization & Data Integrity](#normalization--data-integrity)
10. [ACID & Transaction Management](#acid--transaction-management)
11. [Locks & Concurrency Control](#locks--concurrency-control)
12. [Indexing & Query Optimization](#indexing--query-optimization)
13. [Database Security](#database-security)
14. [ERD, DFD & Database Diagrams](#erd-dfd--database-diagrams)
15. [Database Tools & IDE Setup](#database-tools--ide-setup)
16. [System Design: Real-World Examples](#system-design-real-world-examples)
17. [Database Operations & Reliability](#database-operations--reliability)
18. [ORM Integration](#orm-integration)
19. [AI-Assisted Database Engineering](#ai-assisted-database-engineering)
20. [Learning Roadmap](#learning-roadmap)
21. [Production Readiness Checklist](#production-readiness-checklist)

---

## Overview

This documentation covers relational database engineering from foundational concepts to advanced production-level practices.

**Databases covered:**

- PostgreSQL
- MySQL
- SQL
- Relational Database Management Systems (RDBMS)

**Core engineering areas:**

- Database architecture and schema design
- SQL query writing and optimization
- Entity relationships and normalization
- Transactions, ACID, and concurrency
- Indexing and performance engineering
- Database security and access control
- Multi-tenant SaaS architecture
- Backup, replication, and disaster recovery

## Learning Objectives

After completing this documentation, you should understand how to:

- Analyze business requirements before designing a database.
- Convert requirements into entities, relationships, and database schemas.
- Write SQL queries from beginner to advanced levels.
- Understand the differences between MySQL and PostgreSQL.
- Design relational databases for real-world applications.
- Manage transactions, locks, and concurrent requests.
- Optimize queries using indexes and execution plans.
- Secure databases using roles, permissions, and appropriate isolation.
- Design scalable database architectures for SaaS and enterprise applications.
- Inspect and manage databases using DataGrip and VS Code.

---

## Database Fundamentals

### Important Terminology

| Term        | Meaning                                                    |
| ----------- | ---------------------------------------------------------- |
| DB          | Database                                                   |
| DBMS        | Database Management System                                 |
| RDBMS       | Relational Database Management System                      |
| SQL         | Structured Query Language                                  |
| Schema      | Logical structure or namespace containing database objects |
| Table       | Collection of related records                              |
| Row         | A single record                                            |
| Column      | A field or attribute                                       |
| Primary Key | Unique identifier for a record                             |
| Foreign Key | Reference to another table's key                           |
| Constraint  | Rule that protects data integrity                          |
| Index       | Data structure that improves data retrieval                |
| Query       | Instruction sent to a database                             |
| Transaction | A logical unit of database operations                      |
| View        | Virtual table based on a query                             |
| Migration   | Version-controlled database structure change               |

### What is an RDBMS?

An RDBMS stores data in tables and connects those tables through relationships.

Example:

A clinic application may have:

- Patients
- Doctors
- Appointments
- Branches
- Invoices

An appointment can reference a patient and a doctor through foreign keys.

---

## SQL Language Categories

| Category | Full Form                    | Purpose                                 |
| -------- | ---------------------------- | --------------------------------------- |
| DDL      | Data Definition Language     | Defines and changes database structures |
| DML      | Data Manipulation Language   | Inserts, updates, and deletes records   |
| DQL      | Data Query Language          | Retrieves records                       |
| DCL      | Data Control Language        | Controls permissions                    |
| TCL      | Transaction Control Language | Controls transactions                   |

### DDL — Data Definition Language

Used to create, modify, and remove database structures.

Examples:

```sql
CREATE DATABASE clinic_db;

CREATE TABLE patients (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

ALTER TABLE patients
ADD COLUMN email VARCHAR(255);

DROP TABLE patients;
```

### DML — Data Manipulation Language

```sql
INSERT INTO patients (id, name)
VALUES (1, 'Hasan');

UPDATE patients
SET name = 'Nahid'
WHERE id = 1;

DELETE FROM patients
WHERE id = 1;
```

### DQL — Data Query Language

```sql
SELECT * FROM patients;

SELECT name
FROM patients
WHERE id = 1;
```

### DCL — Data Control Language

```sql
GRANT SELECT ON patients TO reporting_user;

REVOKE SELECT ON patients FROM reporting_user;
```

### TCL — Transaction Control Language

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

COMMIT;
```

Use `ROLLBACK` to cancel uncommitted changes.

---

## Database Design & Architecture

### Requirement Analysis Before Database Design

Never start by creating tables immediately.

First understand:

1. Business requirements.
2. Application users and roles.
3. Business entities.
4. Data ownership.
5. Relationships between entities.
6. Required business operations.
7. Data consistency requirements.
8. Security and permission requirements.
9. Expected traffic and query patterns.
10. Backup and recovery requirements.

### Database Design Process

```text
Business Requirements
        |
        v
Requirement Analysis
        |
        v
Entity Identification
        |
        v
Relationship Analysis
        |
        v
ER Diagram
        |
        v
Logical Database Design
        |
        v
Physical Database Design
        |
        v
SQL Schema Creation
        |
        v
Indexes & Constraints
        |
        v
Migrations & Testing
        |
        v
Production Deployment
```

### Database Models

| Model            | Description                                             |
| ---------------- | ------------------------------------------------------- |
| Conceptual Model | High-level business entities                            |
| Logical Model    | Attributes, keys, and relationships                     |
| Physical Model   | Actual database tables, types, indexes, and constraints |

### Keys

- Primary Key (PK)
- Foreign Key (FK)
- Candidate Key
- Composite Key
- Natural Key
- Surrogate Key
- Unique Key

### Relationships

| Relationship     | Example                |
| ---------------- | ---------------------- |
| One-to-One       | User → User Profile    |
| One-to-Many      | Patient → Appointments |
| Many-to-Many     | Students ↔ Courses     |
| Self-Referencing | Employee → Manager     |

---

## MySQL & PostgreSQL

### Default Ports

| Database   | Default Port |
| ---------- | -----------: |
| PostgreSQL |         5432 |
| MySQL      |         3306 |

### Important Differences

| Feature                | PostgreSQL                    | MySQL                                    |
| ---------------------- | ----------------------------- | ---------------------------------------- |
| Database type          | Relational                    | Relational                               |
| Default storage engine | PostgreSQL storage engine     | InnoDB                                   |
| Auto-generated ID      | IDENTITY                      | AUTO_INCREMENT                           |
| JSON support           | JSON and JSONB                | JSON                                     |
| Upsert                 | ON CONFLICT                   | ON DUPLICATE KEY UPDATE                  |
| Full outer join        | Native support                | No native FULL OUTER JOIN                |
| Row-level security     | Native RLS                    | No equivalent native RLS feature         |
| Index types            | B-tree, GIN, GiST, BRIN, etc. | B-tree and other engine-specific indexes |
| Transactions           | Supported                     | Supported with InnoDB                    |
| Stored procedures      | Supported                     | Supported                                |

### PostgreSQL Example

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### MySQL Example

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## SQL Queries: Beginner to Advanced

### SELECT

Retrieves data.

```sql
SELECT * FROM patients;

SELECT name, email
FROM patients;
```

### WHERE

Filters records.

```sql
SELECT *
FROM patients
WHERE id = 10;
```

### AND / OR

```sql
SELECT *
FROM patients
WHERE status = 'ACTIVE'
AND branch_id = 2;
```

### IN

```sql
SELECT *
FROM appointments
WHERE status IN ('SCHEDULED', 'CONFIRMED');
```

### BETWEEN

```sql
SELECT *
FROM invoices
WHERE amount BETWEEN 1000 AND 5000;
```

### LIKE

```sql
SELECT *
FROM patients
WHERE name LIKE 'Has%';
```

### ORDER BY

```sql
SELECT *
FROM patients
ORDER BY created_at DESC;
```

### LIMIT and OFFSET

```sql
SELECT *
FROM patients
ORDER BY id
LIMIT 20 OFFSET 40;
```

### DISTINCT

```sql
SELECT DISTINCT status
FROM appointments;
```

### COUNT, SUM, AVG, MIN, MAX

```sql
SELECT COUNT(*) FROM patients;

SELECT SUM(amount) FROM invoices;

SELECT AVG(amount) FROM invoices;

SELECT MIN(amount), MAX(amount)
FROM invoices;
```

### GROUP BY

```sql
SELECT status, COUNT(*) AS total
FROM appointments
GROUP BY status;
```

### HAVING

Filters grouped results.

```sql
SELECT patient_id, COUNT(*) AS total
FROM appointments
GROUP BY patient_id
HAVING COUNT(*) > 5;
```

### CASE

```sql
SELECT
    id,
    amount,
    CASE
        WHEN amount >= 5000 THEN 'HIGH'
        WHEN amount >= 2000 THEN 'MEDIUM'
        ELSE 'LOW'
    END AS invoice_category
FROM invoices;
```

### COALESCE

Returns the first non-NULL value.

```sql
SELECT COALESCE(phone, 'Not provided')
FROM patients;
```

### NULLIF

Returns NULL when two expressions are equal.

```sql
SELECT NULLIF(discount, 0)
FROM invoices;
```

### Subquery

```sql
SELECT *
FROM patients
WHERE id IN (
    SELECT patient_id
    FROM appointments
);
```

### Common Table Expression (CTE)

```sql
WITH appointment_counts AS (
    SELECT patient_id, COUNT(*) AS total
    FROM appointments
    GROUP BY patient_id
)
SELECT *
FROM appointment_counts
WHERE total > 3;
```

### Recursive CTE

Useful for hierarchical data such as organizational structures.

```sql
WITH RECURSIVE employee_tree AS (
    SELECT id, manager_id, name
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.manager_id, e.name
    FROM employees e
    JOIN employee_tree t
      ON e.manager_id = t.id
)
SELECT *
FROM employee_tree;
```

### Window Functions

```sql
SELECT
    patient_id,
    amount,
    ROW_NUMBER() OVER (
        PARTITION BY patient_id
        ORDER BY created_at DESC
    ) AS row_number
FROM invoices;
```

Other useful window functions:

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LAG()
- LEAD()
- SUM() OVER()
- AVG() OVER()

### UNION

Combines results and removes duplicates.

```sql
SELECT email FROM patients
UNION
SELECT email FROM doctors;
```

### UNION ALL

Combines results without removing duplicates.

```sql
SELECT email FROM patients
UNION ALL
SELECT email FROM doctors;
```

### EXISTS

```sql
SELECT *
FROM patients p
WHERE EXISTS (
    SELECT 1
    FROM appointments a
    WHERE a.patient_id = p.id
);
```

### UPSERT

PostgreSQL:

```sql
INSERT INTO users (email, name)
VALUES ('user@example.com', 'Hasan')
ON CONFLICT (email)
DO UPDATE SET name = EXCLUDED.name;
```

MySQL:

```sql
INSERT INTO users (email, name)
VALUES ('user@example.com', 'Hasan')
ON DUPLICATE KEY UPDATE
name = VALUES(name);
```

### Views

```sql
CREATE VIEW active_patients AS
SELECT *
FROM patients
WHERE status = 'ACTIVE';
```

### Indexes

```sql
CREATE INDEX idx_patients_email
ON patients(email);
```

### Transactions

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

### Important SQL Execution Concepts

The conceptual logical order of a SELECT query is:

```text
FROM / JOIN
     |
   WHERE
     |
 GROUP BY
     |
   HAVING
     |
  SELECT
     |
 DISTINCT
     |
 ORDER BY
     |
   LIMIT
```

This is the logical processing model, not necessarily the physical execution order chosen by the database optimizer.

---

## Relationships & Joins

### INNER JOIN

Returns matching records from both tables.

```sql
SELECT
    p.name,
    a.appointment_date
FROM patients p
INNER JOIN appointments a
    ON a.patient_id = p.id;
```

### LEFT JOIN

Returns every row from the left table and matching rows from the right table.

```sql
SELECT
    p.name,
    a.id AS appointment_id
FROM patients p
LEFT JOIN appointments a
    ON a.patient_id = p.id;
```

### RIGHT JOIN

Returns every row from the right table and matching rows from the left table.

```sql
SELECT *
FROM appointments a
RIGHT JOIN patients p
    ON a.patient_id = p.id;
```

### FULL OUTER JOIN

Returns matching and non-matching records from both sides.

```sql
SELECT *
FROM patients p
FULL OUTER JOIN appointments a
    ON a.patient_id = p.id;
```

PostgreSQL supports this directly. MySQL requires an alternative approach, commonly combining LEFT JOIN and RIGHT JOIN results with UNION.

### CROSS JOIN

Returns combinations of rows.

```sql
SELECT *
FROM doctors
CROSS JOIN branches;
```

### SELF JOIN

Joins a table with itself.

```sql
SELECT
    employee.name,
    manager.name AS manager_name
FROM employees employee
LEFT JOIN employees manager
    ON employee.manager_id = manager.id;
```

---

## Normalization & Data Integrity

### Normalization

| Normal Form | Purpose                                  |
| ----------- | ---------------------------------------- |
| 1NF         | Atomic values and no repeating groups    |
| 2NF         | No partial dependency on a candidate key |
| 3NF         | No inappropriate transitive dependency   |
| BCNF        | Every determinant is a candidate key     |

### Constraints

```sql
CREATE TABLE patients (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT CHECK (age >= 0)
);
```

Important constraints:

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT

### Referential Integrity

```sql
CREATE TABLE appointments (
    id BIGINT PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    FOREIGN KEY (patient_id)
        REFERENCES patients(id)
);
```

A foreign key ensures that the referenced patient exists.

---

## ACID & Transaction Management

ACID stands for:

| Property    | Meaning                                                                              |
| ----------- | ------------------------------------------------------------------------------------ |
| Atomicity   | All operations succeed or the transaction is rolled back                             |
| Consistency | Constraints and valid database rules remain satisfied                                |
| Isolation   | Concurrent transactions are controlled                                               |
| Durability  | Committed changes survive failures according to the database's durability guarantees |

### COMMIT

Permanently commits the current transaction.

### ROLLBACK

Cancels uncommitted changes.

### SAVEPOINT

Creates a point inside a transaction to which you can roll back.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

SAVEPOINT payment_step;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

### Isolation Levels

- Read Uncommitted
- Read Committed
- Repeatable Read
- Serializable

Important concurrency anomalies:

- Dirty Read
- Non-repeatable Read
- Phantom Read
- Serialization Conflict

---

## Locks & Concurrency Control

### Types of Locks

- Shared Lock
- Exclusive Lock
- Row-Level Lock
- Table-Level Lock

### SELECT FOR UPDATE

Used to lock selected rows while a transaction is active.

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Other relevant concepts:

- Deadlocks
- Lock Timeout
- Optimistic Locking
- Pessimistic Locking
- MVCC — Multi-Version Concurrency Control

Always keep transactions short and implement bounded retries for retryable concurrency failures.

---

## Indexing & Query Optimization

### What is an Index?

An index helps the database locate records without scanning every row.

```sql
CREATE INDEX idx_appointments_date
ON appointments(appointment_date);
```

### Index Types

PostgreSQL:

- B-tree
- Hash
- GIN
- GiST
- BRIN

MySQL:

- B-tree
- Full-text
- Spatial indexes
- Other engine-specific index structures

### Composite Index

```sql
CREATE INDEX idx_appointments_branch_date
ON appointments(branch_id, appointment_date);
```

Index column order matters. For a B-tree composite index, the leftmost-prefix principle is important.

### EXPLAIN

```sql
EXPLAIN
SELECT *
FROM appointments
WHERE branch_id = 2;
```

PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM appointments
WHERE branch_id = 2;
```

MySQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM appointments
WHERE branch_id = 2;
```

### Performance Concepts

- Query Execution Plan
- Sequential Scan
- Index Scan
- Nested Loop Join
- Hash Join
- Merge Join
- Selectivity
- Cardinality
- Covering Index
- Composite Index
- Query Statistics
- Connection Pooling
- N+1 Query Problem
- Cursor Pagination
- Partitioning
- Read Replicas
- Caching

Avoid creating indexes on every column. Indexes consume storage and add write overhead.

---

## Database Security

### Core Principles

1. Principle of Least Privilege.
2. Use separate application and migration roles.
3. Use parameterized queries.
4. Encrypt database connections using TLS.
5. Keep credentials outside source code.
6. Restrict network access.
7. Audit sensitive operations.
8. Protect backups.
9. Avoid using superuser credentials in applications.
10. Review access permissions regularly.

### Parameterized Query

Never build SQL by concatenating untrusted user input.

Conceptual example:

```sql
SELECT *
FROM users
WHERE email = $1;
```

The placeholder syntax depends on the database driver.

### Row-Level Security

PostgreSQL supports native Row-Level Security (RLS).

```sql
ALTER TABLE appointments
ENABLE ROW LEVEL SECURITY;
```

Policies should be designed carefully and tested with the actual application roles.

MySQL does not provide an equivalent native RLS feature. Tenant isolation must be enforced through application authorization, database permissions, and carefully designed views or other controls.

---

## ERD, DFD & Database Diagrams

### ERD — Entity Relationship Diagram

An ERD describes entities, their attributes, and relationships.

Example:

```mermaid
erDiagram
    PATIENTS ||--o{ APPOINTMENTS : books
    DOCTORS ||--o{ APPOINTMENTS : handles
    BRANCHES ||--o{ APPOINTMENTS : hosts

    PATIENTS {
        bigint id PK
        varchar name
        varchar email
    }

    DOCTORS {
        bigint id PK
        varchar name
    }

    BRANCHES {
        bigint id PK
        varchar name
    }

    APPOINTMENTS {
        bigint id PK
        bigint patient_id FK
        bigint doctor_id FK
        bigint branch_id FK
        timestamp appointment_date
    }
```

### DFD — Data Flow Diagram

DFD means **Data Flow Diagram**.

It describes how information moves through a system.

A DFD commonly contains:

- External Entities
- Processes
- Data Stores
- Data Flows

Example:

```mermaid
flowchart TD
    U[Patient] --> A[Appointment API]
    A --> V[Validate Request]
    V --> DB[(Database)]
    DB --> B[Booking Result]
    B --> U
```

**Important distinction:**

- DDL is a SQL language category.
- DFD is a system-analysis diagram.
- ERD is a database relationship diagram.

---

## Database Tools & IDE Setup

### DataGrip

DataGrip is a standalone database IDE from JetBrains.

Useful features:

- Database connections
- SQL console
- Table inspection
- Schema navigation
- Relationship visualization
- ER diagrams
- Query execution plans
- Index inspection
- Database introspection

### VS Code

Useful extensions include:

- SQLTools
- SQLTools PostgreSQL/Cockroach Driver
- SQLTools MySQL/MariaDB Driver
- PostgreSQL
- Database Client JDBC

JDBC means **Java Database Connectivity**. DataGrip uses database drivers, commonly JDBC-based drivers. JDBC is not required for a Node.js application's database connection.

### Connection Information

| Field    | PostgreSQL Example                    |
| -------- | ------------------------------------- |
| Host     | localhost                             |
| Port     | 5432                                  |
| Database | clinic_db                             |
| Username | postgres                              |
| Password | Stored securely                       |
| Schema   | public                                |
| SSL      | According to deployment configuration |

Never commit real credentials to Git.

---

## System Design: Real-World Examples

### Multi-Tenant Clinic SaaS

A typical database may contain:

```text
tenants
  |
  +-- branches
  |
  +-- patients
  |
  +-- doctors
  |
  +-- appointments
  |
  +-- invoices
```

### PostgreSQL Example Schema

```sql
CREATE TABLE tenants (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE branches (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,
    UNIQUE (tenant_id, id)
);

CREATE TABLE patients (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (tenant_id, id)
);

CREATE TABLE doctors (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,
    UNIQUE (tenant_id, id)
);

CREATE TABLE appointments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    patient_id BIGINT NOT NULL,
    doctor_id BIGINT NOT NULL,
    branch_id BIGINT NOT NULL,
    appointment_date TIMESTAMPTZ NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'SCHEDULED',

    FOREIGN KEY (tenant_id, patient_id)
        REFERENCES patients(tenant_id, id),

    FOREIGN KEY (tenant_id, doctor_id)
        REFERENCES doctors(tenant_id, id),

    FOREIGN KEY (tenant_id, branch_id)
        REFERENCES branches(tenant_id, id)
);
```

The composite foreign keys help prevent accidental cross-tenant references. Application authorization and, where appropriate, PostgreSQL RLS should provide additional isolation.

### Query: Appointments with Patient and Doctor

```sql
SELECT
    a.id,
    p.name AS patient_name,
    d.name AS doctor_name,
    a.appointment_date,
    a.status
FROM appointments a
JOIN patients p
    ON p.id = a.patient_id
   AND p.tenant_id = a.tenant_id
JOIN doctors d
    ON d.id = a.doctor_id
   AND d.tenant_id = a.tenant_id
WHERE a.tenant_id = 1
ORDER BY a.appointment_date DESC;
```

### Query: Daily Appointment Report

```sql
SELECT
    DATE(appointment_date) AS appointment_day,
    COUNT(*) AS total_appointments
FROM appointments
WHERE tenant_id = 1
GROUP BY DATE(appointment_date)
ORDER BY appointment_day DESC;
```

### Query: Appointments by Status

```sql
SELECT
    status,
    COUNT(*) AS total
FROM appointments
WHERE tenant_id = 1
GROUP BY status;
```

### Query: Find Patients Without Appointments

```sql
SELECT p.*
FROM patients p
LEFT JOIN appointments a
    ON a.patient_id = p.id
   AND a.tenant_id = p.tenant_id
WHERE a.id IS NULL
AND p.tenant_id = 1;
```

---

## Database Operations & Reliability

### Database Migrations

A migration changes the database schema in a controlled, versioned way.

Examples:

- Create a table.
- Add a column.
- Add a foreign key.
- Create an index.
- Change a constraint.

### Backup & Recovery

Important concepts:

- Logical Backup
- Physical Backup
- Point-in-Time Recovery (PITR)
- Replication
- Failover
- Disaster Recovery
- Restore Testing

### RPO & RTO

| Term | Full Form                | Meaning                             |
| ---- | ------------------------ | ----------------------------------- |
| RPO  | Recovery Point Objective | Maximum acceptable data-loss window |
| RTO  | Recovery Time Objective  | Maximum acceptable recovery time    |

A backup is only useful when the restore process has been tested.

---

## ORM Integration

Popular ORMs:

- Prisma
- TypeORM
- Sequelize
- Drizzle ORM

An ORM does not eliminate the need to understand SQL.

You should understand:

- Generated SQL
- Database transactions
- Query performance
- Indexes
- Foreign keys
- Connection pooling
- Migration safety
- Raw SQL execution

Always review generated migrations before applying them to production.

---

## AI-Assisted Database Engineering

AI coding agents can assist with:

- Requirement analysis
- Entity identification
- ERD generation
- DFD generation
- SQL schema generation
- Migration generation
- Query writing
- Test-case generation
- Query optimization suggestions
- Documentation generation

### Example Agent Prompt

```text
Act as a senior database architect.

Analyze the application requirements.

1. Identify all entities.
2. Identify attributes and data types.
3. Define primary and foreign keys.
4. Identify one-to-one, one-to-many,
   and many-to-many relationships.
5. Create an ER diagram.
6. Design a normalized PostgreSQL schema.
7. Add appropriate constraints and indexes.
8. Identify tenant-isolation requirements.
9. Generate database migrations.
10. Generate sample SQL queries.
11. Explain performance and security tradeoffs.

Do not modify production data.
Require human review before applying migrations.
```

Never provide production passwords, secrets, or unrestricted database credentials to an AI agent.

---

## Learning Roadmap

| Level              | Topics                                             |
| ------------------ | -------------------------------------------------- |
| Beginner           | Database concepts, SQL basics, CRUD                |
| Intermediate       | Joins, relationships, constraints, normalization   |
| Upper Intermediate | Transactions, indexes, subqueries, CTEs            |
| Advanced           | Window functions, locks, execution plans           |
| System Design      | Multi-tenancy, replication, partitioning, caching  |
| Production         | Security, migrations, monitoring, backup, recovery |

### Recommended Practice Projects

1. Student Management System
2. Inventory Management System
3. E-commerce Database
4. Banking Transaction Database
5. Appointment Booking System
6. Multi-Tenant SaaS Database

---

## Production Readiness Checklist

### Schema Design

- [ ] Requirements analyzed.
- [ ] ERD reviewed.
- [ ] Primary keys defined.
- [ ] Foreign keys defined.
- [ ] Constraints added.
- [ ] Relationships validated.
- [ ] Tenant isolation reviewed.

### Query Engineering

- [ ] Queries tested.
- [ ] Parameterized queries used.
- [ ] Indexes reviewed.
- [ ] Execution plans inspected.
- [ ] N+1 queries checked.
- [ ] Pagination strategy implemented.

### Security

- [ ] Least-privilege roles configured.
- [ ] Credentials secured.
- [ ] TLS configured where required.
- [ ] Sensitive data protected.
- [ ] Access permissions reviewed.
- [ ] Audit requirements considered.

### Operations

- [ ] Migration process established.
- [ ] Backup configured.
- [ ] Restore tested.
- [ ] Monitoring enabled.
- [ ] Slow queries monitored.
- [ ] Recovery strategy documented.

---

## Final Notes

Database engineering is more than writing SQL queries. A production-ready database requires careful requirement analysis, correct relational modeling, data integrity, transaction management, query optimization, security, and operational reliability.

**Core principle:**

> Design for data correctness first, optimize based on measured workload, and scale according to actual system requirements.

**Technologies:** PostgreSQL · MySQL · SQL · DataGrip · VS Code · Prisma · Database System Design

**Documentation Level:** Beginner → Intermediate → Advanced → Production Engineering
