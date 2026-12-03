---
layout: page
title: Databases
permalink: /databases/
---

# Enhancement Three: Databases

## Android Inventory Management Application

**Original Course:** CS 360 – Mobile Architecture and Programming

**Enhancement Course:** CS 499 – Computer Science Capstone

**Technologies:** Java, Kotlin, SQLite, Android Studio, PBKDF2, JUnit

## Overview

This enhancement focuses on improving the database implementation, security, performance, and data integrity of the Android Inventory Management Application.

## Key Enhancements

- Relational database schema redesign
- One-to-many user and inventory relationships
- User-specific inventory access
- Foreign key enforcement
- Database integrity constraints
- Secure password hashing
- Parameterized database queries
- Composite database indexes
- Non-destructive database migration
- Legacy data preservation
- Application backup restrictions
- Automated instrumentation testing

## Technical Results

| Component | Result |
| --- | --- |
| Database version | Upgraded from Version 1 to Version 2 |
| Password hashing algorithm | PBKDF2 with HMAC-SHA256 |
| Password hashing iterations | 600,000 |
| Password salt length | 16 bytes |
| Password hash length | 256 bits |
| Original inventory lookup | O(n) |
| Indexed database lookup | Approximately O(log n) |
| Password hashing tests | 6 passed |
| Database operation tests | 18 passed |
| Database migration tests | 6 passed |
| Total instrumentation tests | 30 passed |
| Instrumentation test pass rate | 100% |
| Database verification queries | 8 completed |

## Source Code

[View Source Code on GitHub](https://github.com/NJohannesSNHU/CS-499-Capstone)

---

## Enhancement Narrative

### Artifact Description

The artifact I selected for my database enhancement is an Android Inventory Management Application originally developed in CS 360: Mobile Architecture and Programming.

The application was developed using Java and Kotlin in Android Studio and utilizes SQLite for persistent data storage. The original application allowed users to create accounts, log in, add inventory items, adjust item quantities, delete items, and configure SMS notifications.

Although the original application met its functional requirements, its database implementation had several limitations.

User passwords were stored in plaintext, inventory records were not associated with individual user accounts, and the database lacked sufficient constraints to enforce data integrity.

Additionally, the original database upgrade process dropped existing tables and recreated them, which could result in data loss when the database schema changed.

These limitations provided an opportunity to demonstrate my understanding of relational database design, database security, query optimization, and data management.

### Justification for Artifact Selection and Enhancement

I selected this artifact because database management is a fundamental component of many software applications.

Inventory management systems rely on accurate, secure, and accessible data to support daily operations. Improving the database functionality of this application allowed me to demonstrate skills that are applicable to real-world software development and data management environments.

#### Relational Database Design

One of the most significant improvements was redesigning the database schema to establish a relational structure between the users and inventory tables.

I introduced a `user_id` foreign key within the inventory table that references the primary key of the users table.

This establishes a **one-to-many relationship** in which each user can maintain multiple inventory records while each inventory record belongs to a specific user.

Database operations were also modified to include the authenticated user's ID, preventing users from viewing, modifying, or deleting inventory records belonging to other accounts.

#### Database Integrity and Constraints

I also implemented database constraints to improve data integrity.

These constraints include:

- Unique usernames
- Required database fields
- Valid inventory quantities
- Item name length restrictions
- Composite uniqueness constraints
- Foreign key enforcement
- Cascading deletion

The composite uniqueness constraint prevents individual users from creating duplicate inventory items.

Foreign key enforcement was enabled, and cascading deletion was configured to remove associated inventory records if a user account is deleted.

These improvements allow the database itself to enforce important business rules rather than relying exclusively on application-level validation.

#### Password Security

Another major enhancement involved improving the security of stored user credentials.

The original application stored passwords in plaintext, creating a significant security vulnerability.

I developed a dedicated `PasswordHasher` component that uses **PBKDF2 with HMAC-SHA256**, 600,000 iterations, and a randomly generated 16-byte salt for each password.

The database now stores a 256-bit password hash and its associated salt instead of the original password.

Authentication is performed by hashing the entered password using the stored salt and comparing the resulting hash with the stored value.

This approach reduces the risk associated with unauthorized access to the database.

#### Query Optimization and Database Indexing

To improve database efficiency, I implemented indexing and optimized inventory lookup operations.

The composite uniqueness constraint on the user ID and item name provides an index that supports efficient inventory searches.

I also created an additional composite index on the user ID and quantity to support quantity-based queries.

Previously, the repository retrieved inventory records and performed a linear search to locate a matching item.

The enhanced implementation performs a parameterized database query that can utilize an index.

This changes the expected lookup complexity from **O(n)** for a linear search to approximately **O(log n)** for a B-tree index lookup.

I verified the use of the index through SQLite's `EXPLAIN QUERY PLAN` command.

#### Integration With Previous Enhancements

The database enhancement also builds upon the software engineering and algorithms improvements completed during the previous milestones.

The repository continues to provide an abstraction between the database and the application's business logic, allowing the enhanced database functionality to integrate with the existing layered architecture without requiring a complete redesign of the user interface.

### Database Migration and Data Preservation

An important component of this enhancement was implementing a **non-destructive database migration**.

The original application used database version one, while the enhanced application uses database version two.

Rather than deleting the original database tables during the upgrade, I developed a migration process that preserves existing user accounts and legacy inventory records.

#### User Account Migration

During migration, existing user records are transferred into the enhanced database schema while preserving their original user IDs.

Valid plaintext passwords are converted into salted password hashes before being stored in the new users table.

The original users table is then removed so that plaintext passwords are no longer maintained within the active database schema.

#### Legacy Inventory Preservation

The original inventory records presented an additional challenge because they did not contain information identifying their owners.

Automatically assigning these records to individual users could expose inventory information to unauthorized accounts.

To address this issue, I preserved the original records in a separate legacy inventory table rather than assigning ownership without sufficient information.

This approach prioritizes data preservation and security while providing an opportunity for a future authenticated data recovery feature.

#### Application Backup Security

I also strengthened application security by disabling automatic application backups and explicitly excluding database files and shared preferences from cloud backup and device transfer rules.

These changes reduce the potential for sensitive application data to be unintentionally transferred or exposed through backup mechanisms.

### Database Improvements Comparison

| Feature | Original Application | Enhanced Application |
| --- | --- | --- |
| Password storage | Plaintext passwords | Salted PBKDF2 password hashes |
| Inventory ownership | Shared inventory records | User-specific inventory records |
| Table relationships | No ownership relationship | One-to-many relationship |
| Foreign keys | Not enforced | Enforced |
| Duplicate prevention | Application-level checks | Database uniqueness constraints |
| Inventory lookup | Linear search | Indexed database query |
| Database migration | Destructive upgrade | Non-destructive migration |
| Legacy inventory | Potential data loss | Preserved legacy records |
| Backup security | Default behavior | Restricted backups |

### Course Outcomes

This enhancement demonstrates my progress toward several of the Computer Science program outcomes.

#### Algorithmic Principles and Design Trade-Offs

The first applicable outcome is designing and evaluating computing solutions that solve a given problem using algorithmic principles and computer science practices while managing trade-offs involved in design choices.

I demonstrated this outcome by replacing inefficient inventory lookup operations with indexed database queries and redesigning the database schema to improve data organization.

I also evaluated the trade-offs associated with database indexing, data migration, and the preservation of legacy records.

#### Computing Techniques and Practical Value

The second applicable outcome is demonstrating the ability to use well-founded and innovative techniques, skills, and tools in computing practices to implement computer solutions that deliver value and accomplish industry-specific goals.

I demonstrated this outcome through the implementation of relational database structures, foreign key relationships, database constraints, automated testing, and query execution analysis.

These techniques are commonly used in professional software development to improve application reliability, maintainability, and performance.

#### Security Mindset

The third applicable outcome is developing a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.

This outcome was a significant focus of the enhancement.

Implementing salted password hashing, parameterized queries, user-specific inventory access, database constraints, and backup restrictions helped address vulnerabilities present in the original application.

These improvements demonstrate my ability to incorporate security considerations throughout the software development process rather than treating security as an afterthought.

#### Professional Communication

The enhancement also supports my ability to communicate technical information through documentation, source code comments, testing evidence, and my professional ePortfolio.

Documenting the database architecture and explaining the reasoning behind my design decisions allows technical and nontechnical audiences to better understand the value of the improvements.

### Reflection on the Enhancement Process

Throughout the enhancement process, I gained a greater appreciation for the importance of database design and its relationship to application security, performance, and maintainability.

Before completing this enhancement, I primarily viewed SQLite as a mechanism for storing and retrieving application data.

This project demonstrated that a database can also enforce business rules, protect data integrity, establish relationships between entities, and support efficient application functionality.

#### Challenges Encountered

One of the most significant challenges I encountered involved migrating the original database to the enhanced schema.

During initial testing, the application encountered an error when attempting to execute a SQLite `PRAGMA` statement.

I used Android Studio's Logcat to identify the source of the problem and modified the implementation to execute the statement using the appropriate database query method.

Another challenge occurred when the migration encountered an existing user account with an empty password.

The password hashing algorithm could not process the empty password using the selected implementation, causing the migration to fail.

I resolved this issue by identifying invalid legacy passwords and storing a randomly generated, unusable hash for those accounts.

This allowed the migration to complete without deleting the affected user records or allowing authentication with an invalid password.

These challenges reinforced the importance of considering unexpected historical data when modifying an existing database.

### Testing and Validation

Testing was another important aspect of the enhancement.

I developed 30 automated instrumentation tests covering password hashing, database operations, and database migration.

#### Automated Instrumentation Testing

| Test Category | Tests Passed |
| --- | ---: |
| Password hashing | 6 |
| Database operations | 18 |
| Database migration | 6 |
| **Total** | **30** |

**All 30 automated instrumentation tests passed.**

These tests verified functionality such as:

- Account registration
- User authentication
- Password hashing
- Inventory operations
- Duplicate prevention
- Foreign key enforcement
- User isolation
- Legacy data preservation
- Database migration

#### Database Verification

I also used Android Studio's Database Inspector to execute eight database verification queries.

These queries confirmed:

- Updated database version
- Password hash lengths
- Password salt lengths
- Relational integrity
- Foreign key relationships
- Database indexes
- Query execution plans
- Preservation of legacy inventory records

Manual application testing and regression testing were also completed successfully to verify that the database enhancements did not interfere with previously implemented functionality.

### Design Trade-Offs and Future Improvements

Completing this enhancement helped me recognize the importance of balancing security, performance, usability, and data preservation.

For example, disabling automatic backups improves data protection but introduces limitations for recovering information if a device is lost.

Similarly, preserving legacy inventory without assigning ownership protects user privacy but requires an additional recovery mechanism before those records can be returned to users.

Future improvements could include:

- A secure password reset process
- Authenticated database backup and recovery
- A controlled method for recovering legacy inventory records

### Conclusion

Overall, this enhancement demonstrates my growth as a computer science student and my ability to apply database concepts to an existing software application.

The enhanced Inventory Management Application is more secure, reliable, maintainable, and efficient than the original implementation.

By combining relational database design, secure authentication, query optimization, data migration, and automated testing, I have developed an artifact that demonstrates practical database management skills applicable to professional software development.

---

## Additional Resources

- [View Project Source Code](https://github.com/NJohannesSNHU/CS-499-Capstone)
- [Enhancement One: Software Design and Engineering](/software-design/)
- [Enhancement Two: Algorithms and Data Structures](/algorithms/)

---

[Return to Projects](/projects/)
