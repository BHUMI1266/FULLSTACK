# Practical 8 – Node.js & Express.js Server

## Overview
This practical focuses on building a basic web server using **Node.js** and **Express.js**. It demonstrates how to initialize a server, handle HTTP requests, and implement different GET routes to return responses for specific endpoints.

## Aim
To develop a basic server using Node.js and Express.js and implement multiple GET routes to handle client requests.

## Technologies Used
- **Node.js** – JavaScript runtime environment.
- **Express.js** – Web framework for building server-side applications.
- **JavaScript** – Programming language used for server-side logic.

## Objectives
- Understand the fundamentals of Node.js.
- Learn how to create an Express server.
- Implement routing using Express.js.
- Handle HTTP GET requests.
- Return responses for different endpoints.

## Project Structure

```text
Practical-8/
│
├── server.js
├── package.json
└── README.md
```

## Routes

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns the home route response. |
| GET | `/about` | Returns the about route response. |
| GET | `/contact` | Returns the contact route response. |

## Installation & Execution

### Step 1: Initialize the Project

```bash
npm init -y
```

### Step 2: Install Express

```bash
npm install express
```

### Step 3: Run the Server

```bash
node server.js
```

### Step 4: Access the Application

Open your browser and visit:

- `http://localhost:3000/`
- `http://localhost:3000/about`
- `http://localhost:3000/contact`

## Expected Output
The server successfully starts and responds to client requests through the defined GET routes. Each endpoint returns its respective response when accessed through a browser.

## Key Concepts Learned
- Node.js server-side development.
- Express.js framework.
-
