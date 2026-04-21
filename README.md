



# ATM Simulation System

## Overview
The **ATM Simulation System** is a console-based Java application that simulates real-world ATM operations. It allows users to securely manage bank accounts, perform transactions, and maintain a basic banking workflow using file-based data storage.

## Features
**User Authentication**
- Login using Customer Number and PIN
- Forgot PIN recovery system
- Create new bank account

**Account Management**
- Checking and Savings account support
- View balance for both accounts

**Transactions**
- Deposit money
- Withdraw money (with validation limits)
- Transfer funds between accounts

**Transaction History**
- Stores last 5 transactions using LinkedList
- Receipt Generation
- Displays transaction type, amount, and remaining balance

**File Handling**
- Stores user credentials in accounts.txt
- Persistent account data across sessions

**Safety Features**
- ATM usage safety tips for users

## Technologies Used
- Java (Core Java)
- OOP Concepts (Encapsulation, Classes, Methods)
- File Handling (BufferedReader, BufferedWriter)
- Collections Framework (LinkedList, HashMap)
- Scanner (User Input Handling)

## Project Structure
- **Account.java** → Handles banking operations (deposit, withdraw, transfer, balance)
- **OptionMenu.java** → Manages login system and ATM menus
- **ATM.java** → Main class to start the application

## Software Requirements
- Java Development Kit (JDK 8 or above)
- Any IDE (VS Code / IntelliJ IDEA / Eclipse) or Java IDLE-like environment
- Terminal / Command Prompt

## Libraries Used (Built-in Java Libraries)
- java.util.Scanner (User input handling)
- java.util.LinkedList (Transaction history storage)
- java.util.HashMap (Account storage)
- java.io.* (File handling for account data)
- java.text.DecimalFormat (Currency formatting)

## How to Run the Project
- Compile the Java Files: **javac Account.java OptionMenu.java ATM.java**
- Run the program: **java ATM**
