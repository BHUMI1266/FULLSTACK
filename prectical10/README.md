
# Practical 10: MongoDB Integration

## Aim
To save data permanently in a MongoDB database by connecting an Express application with MongoDB.

## What I Did
- Connected the Express application to MongoDB.
- Used Mongoose to connect Node.js with MongoDB.
- Created a Task model using a Mongoose Schema.
- Stored task data in MongoDB.
- Implemented CRUD operations using MongoDB.
- Used async/await for asynchronous database operations.
- Used a `.env` file to store the MongoDB connection string.
- Verified stored data using MongoDB Compass.

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- dotenv

## Features
- Create tasks
- Retrieve all tasks
- Retrieve a task by ID
- Update tasks
- Delete tasks
- Store data permanently in MongoDB

## CRUD Operations

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Get All Tasks | GET | `/tasks` |
| Get Single Task | GET | `/tasks/:id` |
| Create Task | POST | `/tasks` |
| Update Task | PUT | `/tasks/:id` |
| Delete Task | DELETE | `/tasks/:id` |

## MongoDB Connection
MongoDB connection string is stored in the `.env` file.

## How to Run

1. Install dependencies:

   ```bash
   npm install
