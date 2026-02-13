# Clothing Management System (Java Swing)

This is a desktop application developed in Java for managing a clothing inventory. It features a Graphical User Interface (GUI) and demonstrates advanced Object-Oriented Programming (OOP) principles.

## Technical Highlights

* **Architecture**: Utilizes an abstract `Clothing` class and a `Discount` interface for modular calculation.
* **Data Management**: Uses a `HashMap` for fast barcode lookup and `TreeSet` with a custom `Comparator` for sorting by name or price.
* **Inheritance**: Includes specialized classes for `MenClothing` and `WomenClothing`, managing unique attributes like accessories and suit sizes.
* **GUI**: Built with Java Swing, including a main dashboard (`MainFrame`) and data entry frames (`AddFrame`).

## Design

The system architecture is detailed in the provided **UML Class Diagram.pdf**, showing the relationships between classes, interfaces, and comparators.

---
*Developed as part of the CTIS curriculum at Bilkent University.*
