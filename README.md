# productivity-tracker

A web-based productivity tracker application built with Express.js and Neo4j.

## Features
- Add tasks
- Set daily goals
- Track progress with visual progress bar
- Persistent storage with Neo4j database

## Tech Stack
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: Neo4j

## Setup

### Prerequisites
- Node.js installed
- Neo4j database credentials

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/Dev1905-KD/productivity-tracker.git
   cd productivity-tracker
   ```

2. Install backend dependencies
   ```bash
   cd backend
   npm install
   ```

3. Create `.env` file in the backend directory with your Neo4j credentials:
   ```
   NEO4J_URI=your_neo4j_uri
   NEO4J_USER=your_username
   NEO4J_PASSWORD=your_password
   PORT=5000
   ```

4. Start the backend server
   ```bash
   npm start
   ```

5. Open `VIT-AP/index.html` in your browser

## API Endpoints
- `GET /tasks` - Retrieve all tasks
- `POST /add-task` - Add a new task

## Author
Dev Kaushik - VIT-AP University
