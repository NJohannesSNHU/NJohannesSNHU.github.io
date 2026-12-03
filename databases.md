---
layout: page
title: Databases
permalink: /databases/
---

# Enhancement Three: Databases

## Android Inventory Management Application

**Original Course:** CS 360 - Mobile Architecture and Programming

**Enhancement Course:** CS 499 - Computer Science Capstone

## Overview

This enhancement focuses on improving the database
implementation of the Android Inventory Management
Application.

## Key Enhancement Areas

- SQLite database design
- Data integrity
- Database security
- Database operation efficiency
- Persistent data management

## Source Code

[View Source Code on GitHub](https://github.com/NJohannesSNHU/CS-499-Capstone)

## Enhancement Narrative

Artifact Description
The artifact I selected for my database enhancement is an Android Inventory Management Application originally developed in CS 360: Mobile Architecture and Programming. The application was developed using Java and Kotlin in Android Studio and utilizes SQLite for persistent data storage. The original application allowed users to create accounts, log in, add inventory items, adjust item quantities, delete items, and configure SMS notifications.
Although the original application met its functional requirements, its database implementation had several limitations. User passwords were stored in plaintext, inventory records were not associated with individual user accounts, and the database lacked sufficient constraints to enforce data integrity. Additionally, the original database upgrade process dropped existing tables and recreated them, which could result in data loss when the database schema changed. These limitations provided an opportunity to demonstrate my understanding of relational database design, database security, query optimization, and data management.

Justification for Artifact Selection and Enhancement
I selected this artifact because database management is a fundamental component of many software applications. Inventory management systems rely on accurate, secure, and accessible data to support daily operations. Improving the database functionality of this application allowed me to demonstrate skills that are applicable to real-world software development and data management environments.
One of the most significant improvements was redesigning the database schema to establish a relational structure between the users and inventory tables. I introduced a user_id foreign key within the inventory table that references the primary key of the users table. This establishes a one-to-many relationship in which each user can maintain multiple inventory records while each inventory record belongs to a specific user. Database operations were also modified to include the authenticated user's ID, preventing users from viewing, modifying, or deleting inventory records belonging to other accounts.
I also implemented database constraints to improve data integrity. These constraints include unique usernames, required fields, valid inventory quantities, item name length restrictions, and a composite uniqueness constraint that prevents individual users from creating duplicate inventory items. Foreign key enforcement was enabled, and cascading deletion was configured to remove associated inventory records if a user account is deleted. These improvements allow the database itself to enforce important business rules rather than relying exclusively on application-level validation.
Another major enhancement involved improving the security of stored user credentials. The original application stored passwords in plaintext, creating a significant security vulnerability. I developed a dedicated PasswordHasher component that uses PBKDF2 with HMAC-SHA256, 600,000 iterations, and a randomly generated 16-byte salt for each password. The database now stores a 256-bit password hash and its associated salt instead of the original password. Authentication is performed by hashing the entered password using the stored salt and comparing the resulting hash with the stored value. This approach reduces the risk associated with unauthorized access to the database.
To improve database efficiency, I implemented indexing and optimized inventory lookup operations. The composite uniqueness constraint on the user ID and item name provides an index that supports efficient inventory searches. I also created an additional composite index on the user ID and quantity to support quantity-based queries. Previously, the repository retrieved inventory records and performed a linear search to locate a matching item. The enhanced implementation performs a parameterized database query that can utilize an index. This changes the expected lookup complexity from O(n) for a linear search to approximately O(log n) for a B-tree index lookup. I verified the use of the index through SQLite's EXPLAIN QUERY PLAN command.
The database enhancement also builds upon the software engineering and algorithms improvements completed during the previous milestones. The repository continues to provide an abstraction between the database and the application's business logic, allowing the enhanced database functionality to integrate with the existing layered architecture without requiring a complete redesign of the user interface.

Database Migration and Data Preservation
An important component of this enhancement was implementing a non-destructive database migration. The original application used database version one, while the enhanced application uses database version two. Rather than deleting the original database tables during the upgrade, I developed a migration process that preserves existing user accounts and legacy inventory records.
During migration, existing user records are transferred into the enhanced database schema while preserving their original user IDs. Valid plaintext passwords are converted into salted password hashes before being stored in the new users table. The original users table is then removed so that plaintext passwords are no longer maintained within the active database schema.
The original inventory records presented an additional challenge because they did not contain information identifying their owners. Automatically assigning these records to individual users could expose inventory information to unauthorized accounts. To address this issue, I preserved the original records in a separate legacy inventory table rather than assigning ownership without sufficient information. This approach prioritizes data preservation and security while providing an opportunity for a future authenticated data recovery feature.
I also strengthened application security by disabling automatic application backups and explicitly excluding database files and shared preferences from cloud backup and device transfer rules. These changes reduce the potential for sensitive application data to be unintentionally transferred or exposed through backup mechanisms.

Course Outcomes
This enhancement demonstrates my progress toward several of the Computer Science program outcomes.
The first applicable outcome is designing and evaluating computing solutions that solve a given problem using algorithmic principles and computer science practices while managing trade-offs involved in design choices. I demonstrated this outcome by replacing inefficient inventory lookup operations with indexed database queries and redesigning the database schema to improve data organization. I also evaluated the trade-offs associated with database indexing, data migration, and the preservation of legacy records.
The second applicable outcome is demonstrating the ability to use well-founded and innovative techniques, skills, and tools in computing practices to implement computer solutions that deliver value and accomplish industry-specific goals. I demonstrated this outcome through the implementation of relational database structures, foreign key relationships, database constraints, automated testing, and query execution analysis. These techniques are commonly used in professional software development to improve application reliability, maintainability, and performance.
The third applicable outcome is developing a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources. This outcome was a significant focus of the enhancement. Implementing salted password hashing, parameterized queries, user-specific inventory access, database constraints, and backup restrictions helped address vulnerabilities present in the original application. These improvements demonstrate my ability to incorporate security considerations throughout the software development process rather than treating security as an afterthought.
The enhancement also supports my ability to communicate technical information through documentation, source code comments, testing evidence, and my professional ePortfolio. Documenting the database architecture and explaining the reasoning behind my design decisions allows technical and nontechnical audiences to better understand the value of the improvements.

Reflection on the Enhancement Process
Throughout the enhancement process, I gained a greater appreciation for the importance of database design and its relationship to application security, performance, and maintainability. Before completing this enhancement, I primarily viewed SQLite as a mechanism for storing and retrieving application data. This project demonstrated that a database can also enforce business rules, protect data integrity, establish relationships between entities, and support efficient application functionality.
One of the most significant challenges I encountered involved migrating the original database to the enhanced schema. During initial testing, the application encountered an error when attempting to execute a SQLite PRAGMA statement. I used Android Studio's Logcat to identify the source of the problem and modified the implementation to execute the statement using the appropriate database query method.
Another challenge occurred when the migration encountered an existing user account with an empty password. The password hashing algorithm could not process the empty password using the selected implementation, causing the migration to fail. I resolved this issue by identifying invalid legacy passwords and storing a randomly generated, unusable hash for those accounts. This allowed the migration to complete without deleting the affected user records or allowing authentication with an invalid password. These challenges reinforced the importance of considering unexpected historical data when modifying an existing database.
Testing was another important aspect of the enhancement. I developed 30 automated instrumentation tests covering password hashing, database operations, and database migration. All six password hashing tests, 18 database operation tests, and six database migration tests passed. These tests verified functionality such as account registration, authentication, inventory operations, duplicate prevention, foreign key enforcement, user isolation, and legacy data preservation.
I also used Android Studio's Database Inspector to execute eight database verification queries. These queries confirmed the updated database version, password hash and salt lengths, relational integrity, foreign key relationships, database indexes, query execution plans, and preservation of legacy inventory records. Manual application testing and regression testing were also completed successfully to verify that the database enhancements did not interfere with previously implemented functionality.
Completing this enhancement helped me recognize the importance of balancing security, performance, usability, and data preservation. For example, disabling automatic backups improves data protection but introduces limitations for recovering information if a device is lost. Similarly, preserving legacy inventory without assigning ownership protects user privacy but requires an additional recovery mechanism before those records can be returned to users. Future improvements could include a secure password reset process, authenticated database backup and recovery, and a controlled method for recovering legacy inventory records.
Overall, this enhancement demonstrates my growth as a computer science student and my ability to apply database concepts to an existing software application. The enhanced Inventory Management Application is more secure, reliable, maintainable, and efficient than the original implementation. By combining relational database design, secure authentication, query optimization, data migration, and automated testing, I have developed an artifact that demonstrates practical database management skills applicable to professional software development.


---

[Return to Projects](/projects/)
