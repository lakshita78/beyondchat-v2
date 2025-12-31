# BeyondChats

**BeyondChats** is a full-stack MERN project that allows users to fetch, update, and display articles. The backend provides CRUD APIs for articles, while the frontend fetches and displays both the original and AI-updated versions in a responsive UI.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Setup & Installation](#setup--installation)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [API Endpoints](#api-endpoints)
- [Frontend Live Link](#frontend-live-link)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- Fetch articles from the database
- Update articles using AI-based content enhancement
- Display articles in a responsive React frontend
- Cite reference articles automatically
- Full CRUD operations for articles

---

## Tech Stack

- **Frontend:** React.js, Axios, Bootstrap  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB (Atlas)  
- **AI API:** OpenAI for article enhancement

---

## Architecture / Data Flow

```text
+----------------+         +------------------+         +-----------------+
|                |         |                  |         |                 |
|  React Frontend| <-----> | Node.js/Express  | <-----> | MongoDB Atlas   |
|                |   HTTP  | Backend APIs     |  CRUD   | Database        |
+----------------+         +------------------+         +-----------------+
       |                           |
       | Fetch articles            | Calls AI API for
       | Display original & AI     | article updates
       | updated articles          |
       v                           v
+----------------+
| OpenAI API     |
| (Content Update)|
+----------------+
 Backend Setup
cd backend
npm install
Frontend Setup
cd ../frontend
npm install
Environment Variables
Create a .env file in /backend folder:
MONGO_URI=your_mongodb_connection_string
PORT=5000
OPENAI_API_KEY=your_openai_api_key_here
Running the Project
Backend
cd backend
nodemon server.js
Server runs at http://localhost:5000
Frontend
cd frontend
npm start
React app runs at http://localhost:3000
