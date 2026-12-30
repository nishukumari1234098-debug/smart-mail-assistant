# Project Overview

This repository contains a full-stack web application with a Node.js/Express backend and a React (Vite) frontend.

## Project Structure

```text
├── backend/
└── frontend/
```

## Prerequisites

- Node.js (v18+ recommended)
- MongoDB instance (local or Atlas)

## Getting Started

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on `.env.example` and configure your environment variables:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   CLIENT_URL=http://localhost:5173
   EMAIL_USER=your_email@example.com
   EMAIL_APP_PASSWORD=your_email_app_password
   JWT_SECRET=your_jwt_secret
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend development server:
   ```bash
   npm run dev
   ```
