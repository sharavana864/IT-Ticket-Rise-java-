# Ticket Manager App
### Overview

The Ticket Manager App is a Java-based console application designed to help users create, track, update, and delete support tickets. It uses plain text file storage, making it extremely lightweight and easy to run on any system without requiring databases or external dependencies.

This project demonstrates clean object-oriented design, multi-layer architecture, and basic CRUD operations in Java.

## Problem

In many small teams, colleges, and workplaces, ticket or issue management is still done manually:

Issues are lost or forgotten

No consistent format for recording tickets

Difficult to update or track the status

No centralized storage

Searching old tickets becomes slow and inefficient

Manual systems eventually become unreliable, especially as the number of tickets increases.

## Solution

The Ticket Manager App solves this by offering a structured ticket management system with:

A simple console-based user interface

Persistent storage using a .txt file

Auto-generated Ticket IDs

The ability to add, view, update, and delete tickets

Separation of concerns using 3-layer architecture

This ensures better organization, easy tracking, and long-term maintainability.

## How It Works
### 1. Ticket Creation

The user enters:

Title

Description

Status (Open, In-Progress, Closed)

The system assigns:

A unique Ticket ID

Timestamp of creation

The ticket is saved in a text file.

### 2. Viewing Tickets

The app loads all stored data from the file and displays:

Ticket ID

Title

Description

Status

Date created

The viewing logic is cleanly separated in the manager layer.

### 3. Updating a Ticket

The user enters the Ticket ID and new status.
The system:

Loads the stored tickets

Searches for the matching ID

Updates its status

Saves everything back into the file

### 4. Deleting a Ticket

The user enters the Ticket ID.
The system:

Reads all tickets

Removes the matching ticket

Saves the updated list back to the file

## Architecture (3-Layer Design)
### 1. UI Layer — TicketManagerApp.java

Handles everything the user sees.
Responsibilities:

Display menu

Accept input

Call corresponding manager methods

Show outputs and confirmations

### 2. Manager Layer — TicketActions.class

Acts as the “brain” of the app.
Responsibilities:

Format ticket data

Perform validation

Call database manager methods

Provide CRUD logic

Convert objects to saveable formats

### 3. Storage Layer — TicketDatabaseManager.class

Handles all file interactions.
Responsibilities:

Read from file

Write to file

Generate ticket IDs

Convert file data into Java objects

This layered architecture makes the project easy to maintain and extend.

## Features
✔ Create Tickets

Enter title, description, and status → saved permanently.

✔ View All Tickets

Displays all tickets neatly in the console.

✔ Update Ticket Status

Change ticket state easily by entering the Ticket ID.

✔ Delete a Ticket

Removes unwanted or resolved tickets from storage.

✔ Stores Data Automatically

Everything is stored in tickets.txt.

✔ Structured OOP Implementation

Uses classes, objects, encapsulation, and separation of logic.
## How to Run the Project
Step 1: Compile the Java Files
javac TicketManagerApp.java

Step 2: Run the Application
java TicketManagerApp

Step 3: Use Menu Options

You will see something like:

1. Create Ticket
2. View Tickets
3. Update Ticket
4. Delete Ticket
5. Exit


## Choose a number and follow the prompts.

Example Ticket Format (Stored in file)
ID: 101
Title: Login Issue
Description: User unable to login with correct credentials
Status: Open
CreatedOn: 2025-01-10

## Future Enhancements

-GUI interface using JavaFX or Swing

-Ticket priority levels (High, Medium, Low)

-Search filters (by date, status)

-CSV or JSON export

-Move from text file → SQLite or MySQL

-User authentication

-Role-based access (Admin, User)

## Why This Project is Useful
-Demonstrates real-world file-handling

-Perfect for Java beginners learning OOP

-Helpful foundation for future advanced systems
