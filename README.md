PROG5121 Part 3 – Messaging Application

About This Project

This project is the final extension of the messaging application developed throughout the PROG5121 module. The aim was to build on the functionality completed in previous parts and add features that allow messages to be stored, searched, displayed, and managed more effectively.

The application was developed in Java using Maven and tested with JUnit. GitHub was used for version control, and GitHub Actions was configured to automatically run the test suite whenever changes were pushed to the repository.

---

What I Added in Part 3

One of the main requirements of this part of the assignment was to work with arrays to manage message data. The application now keeps track of:

- Sent messages
- Disregarded messages
- Stored messages
- Message hashes
- Message IDs

These collections are updated as messages are processed by the system.

A new menu option called Stored Messages was also added. This section provides several tools for managing and viewing messages.

---

Stored Messages Features

View Stored Messages

Users can view the sender and recipient information for all stored messages.

Find the Longest Message

The application checks all stored messages and displays the one with the greatest number of characters.

Search by Message ID

A user can enter a message ID and retrieve the corresponding message details.

Search by Recipient

Messages can be searched using a recipient's number. If matching records exist, they are displayed to the user.

Delete a Message

Messages can be removed using their hash value. When a message is deleted, the related information is also removed from the associated arrays to keep the data consistent.

Message Report

The application can generate a report showing the message hash, recipient information, and message content for all stored messages.

---

Reading Data from a JSON File

Another requirement was loading stored messages from a JSON file. The application reads the file and transfers the information into the relevant arrays so that the stored messages can be searched and reported on.

---

Testing

I created unit tests to verify that the major features work as expected. The tests cover:

- Populating message arrays
- Finding the longest message
- Searching by message ID
- Searching by recipient
- Deleting messages using a hash value
- Generating message reports

Running these tests helped confirm that the application behaves correctly under different conditions.

---

Tools and Technologies Used

- Java
- Maven
- JUnit 5
- GitHub
- GitHub Actions

---

Running the Program

1. Clone or download the project.
2. Open the project in NetBeans or another Java IDE.
3. Build the project using Maven.
4. Run the Main class.
5. Follow the menu options displayed in the console.

---

Reflection

This project gave me practical experience working with arrays, searching techniques, file handling, testing, and version control. It also helped me understand how different parts of a Java application work together to manage and process data effectively.

