# ✈️ Airline Flight Management System

## Overview
A comprehensive, terminal-based airline reservation and routing system built entirely in Java. This project focuses heavily on fundamental computer science principles, memory management, and Object-Oriented Programming (OOP). 

Instead of relying on standard Java Collections frameworks, this system utilizes **custom-built data structures**—including dynamic arrays and multi-node linked lists—to manage complex flight routes, cities, and passenger records from scratch.

## 🛠️ Technical Stack & Architecture
* **Language:** Java
* **Core Concepts:** Object-Oriented Programming (OOP), Algorithmic Routing, Data Integrity
* **Custom Data Structures:**
  * `CityDynamicArray`: A custom dynamic array implementation that automatically resizes capacity to manage expanding city networks.
  * `FlightRoutesList` & `FlightList`: Custom Singly Linked Lists that handle multi-stop route generation and seat availability.
  * `PassengerList`: A linked list managing passenger objects with built-in deduplication.

## 🚀 Key Features

### 1. Robust Booking & Routing Logic
* **Multi-Node Route Calculation:** Connects source and destination cities across multiple connecting flights.
* **Dynamic Seat Tracking:** Automatically updates vacant seat counts and tracks passenger placement across entire multi-city routes.
* **Route Verification:** Validates the existence of valid paths between source and destination before processing bookings.

### 2. Data Integrity & Validation
* **Regex Formatting:** Enforces strict regular expression (Regex) validation for date formatting (DD/MM/YYYY) and alphabet-only city names to prevent dirty data entry.
* **Passenger Deduplication:** Scans and prevents duplicate passenger entries based on unique 8-character passport numbers.

### 3. Administrative Control Panel
* **Admin Login:** Protected terminal interface requiring username and password authentication before granting system access.
* **City & Route Management:** Allows administrators to register new cities and construct multi-city flight paths with specific seat capacities.

## 💻 How to Run
1. Clone the repository to your local machine.
2. Compile the Java files using `javac *.java`.
3. Run the main application class using `java Main`.
4. Log in using the default administrator credentials (see source code for demo credentials).
