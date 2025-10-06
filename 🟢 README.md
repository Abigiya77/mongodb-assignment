🟢 README.md (Full Content to Paste)
# MongoDB Fundamentals - Week 1 Assignment

This project demonstrates basic MongoDB operations using Node.js, including connecting to a MongoDB database, inserting documents, and verifying data insertion. The goal is to apply CRUD concepts in a real-world context by simulating a small bookstore database.

---

## 🧠 Learning Objectives
- Understand how to connect to MongoDB using the **MongoDB Node.js Driver**.
- Learn to create and interact with databases and collections.
- Insert multiple documents into a collection.
- Verify successful data insertion.
- Document the process and challenges encountered.

---

## ⚙️ Technologies Used
- **MongoDB** – Database
- **Node.js** – Runtime environment
- **JavaScript (ES6)** – Programming language
- **VS Code** – Code editor
- **GitHub** – For version control and submission

---

## 📁 Project Structure



mongodb-data-layer-fundamentals-and-advanced-techniques-Abigiya77-main/
│
├── insert_books.js # Main JavaScript file for MongoDB connection & insertion
├── package.json # Node.js dependencies and project metadata
├── package-lock.json # Auto-generated lock file
├── node_modules/ # Installed packages (created after running npm install)
└── README.md # Documentation file (this file)


---

## 🧩 Code Explanation

The main script file `insert_books.js` connects to a MongoDB database named **plp_bookstore** and inserts multiple sample book records into a collection named **books**.

### Key Steps:
1. Import the MongoDB driver:
   ```js
   const { MongoClient } = require("mongodb");


Create a new connection using MongoClient.

Insert an array of book objects using insertMany().

Confirm that documents were successfully inserted.

🧾 Sample Data

Example of one inserted document:

{
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "genre": "Fiction",
  "published_year": 1960,
  "price": 9.99,
  "in_stock": true,
  "pages": 281,
  "publisher": "J.B. Lippincott & Co."
}

🚀 How to Run the Project
Step 1: Install Dependencies

Run this command in your project folder:

npm install

Step 2: Run the Script

To execute your MongoDB code:

node insert_books.js

Step 3: Check in MongoDB Compass

Open MongoDB Compass and confirm that:

The database plp_bookstore exists.

The collection books has all your inserted documents.

🧠 Challenges Faced

While completing this project, I encountered:

Connection setup issues (resolved by checking MongoDB server status).

Syntax errors when inserting multiple documents (fixed by validating array structure).

Understanding how to properly close the MongoDB connection.

These challenges helped me deepen my understanding of Node.js and database connections.

💡 Reflections

This project helped me understand how data is structured, inserted, and managed in a NoSQL environment.
It gave me hands-on experience in writing clean and functional JavaScript for database operations — an essential skill for backend development.

👩🏽‍💻 Author

Name: Abigiya Diribsa
Course: MongoDB Data Layer Fundamentals and Advanced Techniques
Institution: PLP Academy
Date: October 2025