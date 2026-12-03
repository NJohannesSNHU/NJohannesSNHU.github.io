---
layout: page
title: Software Design and Engineering
permalink: /software-design/
---

# Enhancement One: Software Design and Engineering

## Android Inventory Management Application

**Original Course:** CS 360 - Mobile Architecture and Programming

**Enhancement Course:** CS 499 - Computer Science Capstone

## Overview

This enhancement focuses on improving the architecture,
maintainability, and organization of the Android Inventory
Management Application.

## Key Enhancements

- Model-View-ViewModel (MVVM) architecture
- Separation of application responsibilities
- Inventory service layer
- Repository design pattern
- Centralized input validation
- Improved UI state management

## Source Code

[View Source Code on GitHub](https://github.com/NJohannesSNHU/CS-499-Capstone)

## Enhancement Narrative

Artifact Description
The artifact I selected for my Software Engineering and Design enhancement is an Android Inventory Management Application that I originally developed in CS 360: Mobile Architecture and Programming at Southern New Hampshire University. The application was created using Java, Kotlin, XML, and SQLite to provide users with a way to manage inventory through a mobile interface. The original application included user account creation and login, adding inventory items, updating quantities, deleting items, and an SMS notification feature for low inventory alerts.
I selected this artifact because it provided a good foundation for demonstrating how an existing application can be improved through better software engineering practices. Although the original application was functional, its design had several limitations. Much of the inventory functionality was handled directly within the Inventory activity, including processing user input, communicating with the database, updating quantities, and generating the inventory table. While this approach worked for the original course requirements, it made the application more difficult to maintain, test, and expand.
Justification for Enhancement
The main reason I selected this artifact was to improve its overall architecture and demonstrate a stronger understanding of software engineering principles. One of the biggest limitations of the original application was that the Inventory activity handled several different responsibilities. This went against the single-responsibility principle because the same class was responsible for managing the user interface, processing inventory operations, and accessing stored data.
Another limitation was the lack of automated testing for inventory operations. The original application relied primarily on manually testing features through the Android emulator. Although this helped verify that the application worked, it did not provide an efficient way to check whether changes to the code introduced problems.
I wanted to address these limitations by separating the application's responsibilities into individual components and creating automated tests for the business logic. My goal was to make the application easier to maintain and expand while improving its reliability.
Enhancements Completed
The most significant enhancement was restructuring the application into a layered architecture. Instead of having the Inventory activity directly manage most of the application logic, I introduced several classes that each handle a specific responsibility.
The Inventory activity now focuses primarily on displaying inventory information, collecting user input, and responding to button interactions. I added an InventoryViewModel to manage inventory data and communicate with the business logic. This allows the user interface to observe changes in inventory data without directly handling database operations.
I also created an InventoryService class to handle the application's inventory rules. This class manages adding items, adjusting quantities, preventing negative inventory, and determining whether an operation should be accepted or rejected. Moving this logic out of the Activity made it easier to understand and test independently.
For database operations, I created an InventoryRepository class that communicates with the existing SQLite database through DatabaseHelper. I also introduced an InventoryDataSource interface, which defines the operations required by the service. This allows the service to work with different repository implementations without depending directly on SQLite. The interface was particularly useful when creating automated tests because I could substitute an in-memory repository for the actual database.
Another improvement was creating an InputValidator class to handle input validation separately from the user interface. This class checks that inventory names are valid and that quantities contain acceptable whole-number values. By centralizing validation, the application can apply consistent rules when processing inventory changes.
I also introduced an InventoryResult class to provide more structured feedback about inventory operations. Previously, the service returned only a text message. The new class includes both a success indicator and a message explaining the result. This allows the application to distinguish successful operations from rejected ones. For example, if a user attempts to subtract more inventory than is available, the application displays an error message and preserves the entered information instead of clearing the fields.
In addition to the architectural improvements, I expanded the inventory management functionality. The application now checks whether an item already exists before adding a new record. If the item is found, the application updates its quantity instead of creating a duplicate. Item names are compared without considering capitalization, so entries such as "Apples" and "apples" are treated as the same item.
I also added support for bulk inventory adjustments. Users can enter a positive quantity to add inventory or a negative quantity to subtract inventory. The application prevents quantities from dropping below zero and checks for integer overflow. Individual plus and minus buttons were also added to each inventory row so users can make smaller adjustments without manually entering a quantity. Finally, I improved the button layout so the quantity controls and Delete button remain accessible.
Testing and Validation
Automated testing was another major part of this enhancement. To improve the application's reliability, I created two JUnit test classes: InputValidatorTest and InventoryServiceTest.
InputValidatorTest contains 10 tests that verify how the application handles different types of input. These tests include valid item names, empty names, names exceeding the maximum character limit, positive and negative quantities, zero quantities, nonnumeric values, and quantities outside the supported integer range.
InventoryServiceTest contains 11 tests covering the application's inventory operations. These include adding new items, detecting duplicate items, increasing existing quantities, performing bulk subtraction, preventing negative inventory, handling quantity overflow, adjusting quantities through the plus and minus controls, and deleting items.
To test the service independently of Android and SQLite, I created a fake repository implementation that stores inventory records in memory. This allowed the tests to exercise the application's business logic without launching an emulator or modifying the actual inventory database.
All 21 automated unit tests passed. I also tested the application manually through the Android emulator to verify that the interface continued working correctly after the architectural changes. These tests included adding inventory, adjusting quantities, deleting items, logging out and back in, and attempting invalid operations. The application correctly rejected attempts to subtract more inventory than was available while preserving the user's input.
Together, the automated tests and manual testing helped confirm that the new functionality worked as intended and that the refactoring did not interfere with the application's existing inventory features.
Connection to Computer Science Course Outcomes
This enhancement demonstrates my ability to apply software engineering principles to improve an existing application. One of the most important skills I demonstrated was designing software with clearly defined responsibilities. By separating the user interface, business logic, and database access, I created a structure that is easier to understand, maintain, and expand.
The enhancement also demonstrates my ability to evaluate an existing software design, identify weaknesses, and implement improvements based on those findings. Rather than simply adding more functionality to the original Activity, I focused on changing how the application was organized.
Another important outcome was applying testing practices to evaluate software quality. Creating automated unit tests required me to think about expected behavior, invalid inputs, and boundary conditions. Introducing the InventoryDataSource interface also showed how architectural decisions can improve testability by reducing dependencies between components.
Finally, the improvements demonstrate my ability to develop software that considers both functionality and user experience. Adding bulk inventory adjustments, preventing invalid quantities, and preserving input after unsuccessful operations made the application more practical and easier to use.
Reflection on the Enhancement Process
Working on this enhancement helped me better understand the importance of software architecture and how design decisions affect future development. When I originally created the application in CS 360, my primary focus was getting the required features working. During this enhancement, I approached the project differently by considering how the code could be organized to support maintenance, testing, and additional functionality.
One of the challenges I encountered was making changes across multiple classes while keeping the application functional. For example, changing InventoryService to return InventoryResult objects required updates to the ViewModel and automated tests. I also encountered a runtime error when an inventory table row was accidentally added twice. Troubleshooting these issues reinforced the importance of making incremental changes, reviewing error messages, and testing after modifications.
Another valuable part of the process was learning how to test business logic without relying on the Android emulator. Using a repository interface and an in-memory implementation allowed me to test inventory operations independently. This helped me see how separation of concerns can make an application easier to verify and maintain.
Overall, I believe this enhancement represents a substantial improvement over the original application. The inventory system now has a more organized architecture, expanded functionality, improved error handling, and automated tests. More importantly, the project demonstrates how I have developed as a computer science student by moving beyond simply creating functional software and focusing on building applications that are maintainable, testable, and designed with future improvements in mind.


---

[Return to Projects](/projects/)
