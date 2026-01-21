A modern service booking platform built for learning and real-world scalability.

# Here are your Instructions
# 📘 BookTrack – Full Stack Service Booking Platform

BookTrack is a **full-stack service booking application** that allows users to discover services, make bookings, track real-time booking status, and leave reviews. Service providers can list and manage services, while admins oversee the entire platform.

This repository contains **both frontend and backend** code, built with modern, production-ready technologies.

---

## ✨ Features

### 👤 User
- User registration & login (JWT-based authentication)
- Browse and filter services
- Book services
- Real-time booking status updates (Socket.IO)
- Make mock payments
- Leave reviews after service completion

### 🧑‍🔧 Service Provider
- Create, update, and delete services
- Accept and update booking status
- View service ratings & reviews

### 🛠️ Admin
- View platform statistics
- Manage users (block/delete)
- View all bookings

---

## 🧱 Tech Stack

### Frontend
- React (Create React App)
- CRACO
- Tailwind CSS
- shadcn/ui + Radix UI
- Axios
- Socket.IO Client

### Backend
- FastAPI (Python)
- MongoDB (Motor async client)
- JWT Authentication
- Socket.IO (real-time updates)

---

## 📁 Project Structure

```bash
booktrack/
├── backend/
│   ├── server.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── craco.config.js
│   ├── tailwind.config.js
│   ├── package.json
│   └── .env
│
└── README.md
```

## 🚀 Getting Started

1. Clone the repository
2. Set up and run the backend (FastAPI + MongoDB)
3. Set up and run the frontend (React)

Detailed setup instructions are provided in the backend and frontend folders.

## 📌 Project Status

✅ Full-stack application working  
✅ Authentication & role-based authorization implemented  
✅ Real-time updates enabled  
✅ Demo-ready project
