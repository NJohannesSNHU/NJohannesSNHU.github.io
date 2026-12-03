---
layout: page
title: Algorithms and Data Structures
permalink: /algorithms/
---

# Enhancement Two: Algorithms and Data Structures

## Android Inventory Management Application

**Original Course:** CS 360 – Mobile Architecture and Programming

**Enhancement Course:** CS 499 – Computer Science Capstone

## Overview

This enhancement focuses on improving the efficiency and scalability of inventory management operations through appropriate algorithms and data structures.

## Key Enhancements

- HashMap-based inventory indexing
- Case-insensitive partial-name searching
- Alphabetical and quantity-based sorting
- Improved inventory lookup efficiency
- Algorithmic time complexity analysis
- Index synchronization
- Automated unit testing

## Technical Results

| Metric | Result |
| --- | --- |
| Original list lookup | O(n) worst-case |
| HashMap lookup | O(1) average |
| HashMap memory requirement | O(n) |
| Automated unit tests | 22 passed |

## Source Code

[View Source Code on GitHub](https://github.com/NJohannesSNHU/CS-499-Capstone)

---

## Enhancement Narrative

### Artifact Description

The artifact I selected for this enhancement is an Android Inventory Management Application that I originally developed in CS 360: Mobile Architecture and Programming at Southern New Hampshire University. The application was created using Java, Kotlin, XML, and SQLite. Its original purpose was to provide a way for users to manage inventory records, including adding items, updating quantities, deleting items, and receiving low-inventory notifications.

I selected this application for my CS 499 capstone because it provides a foundation that I can continue improving while demonstrating skills developed throughout my computer science program.

### Justification for Inclusion

I chose to include this artifact in my ePortfolio because it demonstrates how algorithms and data structures can improve an existing application's functionality and efficiency. Before this enhancement, the application relied on retrieving inventory records from the database and searching through them individually. Although this approach worked for a smaller inventory, I wanted to explore a more efficient way to locate records as the amount of data increased.

To accomplish this, I implemented a `HashMap` that indexes inventory items using their unique IDs. This allows the application to retrieve an indexed item in **O(1) average time**, compared to the **O(n) worst-case complexity** of searching through a list.

I also added a case-insensitive partial-name search and sorting options that allow users to organize inventory alphabetically or by quantity. These enhancements make the application easier to use while demonstrating my understanding of data structures, searching algorithms, sorting, and algorithm efficiency.

An important part of this enhancement was evaluating the trade-offs involved. While the `HashMap` improves individual lookups, it also requires additional memory and must remain synchronized with the SQLite database. My implementation rebuilds the index when inventory records change, which adds processing overhead.

This helped me understand that choosing a data structure involves more than selecting the algorithm with the fastest lookup time. It also requires considering memory usage, data consistency, and the overall application design.

### Course Outcomes

This enhancement primarily supports the Computer Science program outcome of designing and evaluating computing solutions using algorithmic principles and appropriate computer science practices while managing design trade-offs. I demonstrated progress toward this outcome by implementing HashMap indexing, searching and sorting algorithms, and evaluating their time complexity.

The enhancement also supports the outcome of using appropriate computing techniques, skills, and tools to develop solutions that provide practical value. By building on the layered architecture introduced during my previous enhancement, I was able to incorporate the new algorithms without placing additional business logic directly in the Android Activity.

The `InventoryViewModel` manages the search and sorting selections, while `InventoryService` handles the algorithms and communicates with the repository.

I also demonstrated progress toward the professional communication outcome by documenting my design decisions, explaining algorithm complexity, and using automated tests to provide evidence that the enhancements work correctly. These improvements support my broader goal of presenting a professional ePortfolio that demonstrates both technical skills and the ability to explain the reasoning behind software development decisions.

### Reflection on the Enhancement Process

Working on this enhancement helped me better understand how data structures and algorithms apply to an actual application rather than just individual programming exercises. One of the biggest lessons was recognizing the difference between an algorithm's theoretical performance and the performance of the application as a whole.

A `HashMap` provides efficient lookups, but I also had to consider how the index would be populated and updated when the underlying inventory changed.

Another challenge was integrating the new searching and sorting functionality into the existing application without interfering with inventory management operations. I had to make sure that adding, deleting, and adjusting quantities continued to work correctly while the user was searching or sorting records. I also made adjustments to the inventory table layout so that the information remained organized and readable.

### Testing and Validation

Automated testing was an important part of this enhancement. I expanded my existing `InventoryServiceTest` class to verify:

- HashMap lookups
- Case-insensitive searching
- Alphabetical sorting
- Quantity-based sorting
- Index synchronization after inventory updates
- Index synchronization after inventory deletions

**All 22 unit tests passed**, demonstrating that the new algorithms work correctly while preserving the application's existing functionality.

Using an in-memory repository allowed me to test the business logic independently of the Android emulator and SQLite database. This reinforced the value of the layered architecture I introduced during Milestone Two and helped me better understand how automated testing can identify potential issues when modifying existing software.

### Conclusion

Overall, this enhancement strengthened my understanding of algorithm selection, data organization, software testing, and the importance of considering trade-offs when improving existing software.

It also showed me how a well-organized application can make future changes easier to implement. With the current architecture, additional features such as inventory reporting, more advanced filtering, or expanded notifications could be incorporated without requiring a complete redesign.

I believe these improvements make the application a stronger representation of the skills I have developed throughout the Computer Science program.

---

## Additional Resources

- [View Project Source Code](https://github.com/NJohannesSNHU/CS-499-Capstone)
- [Enhancement One: Software Design and Engineering](/software-design/)
- [Enhancement Three: Databases](/databases/)

---

[Return to Projects](/projects/)
