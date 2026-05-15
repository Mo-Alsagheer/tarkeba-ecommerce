# Tarkeba E-commerce Platform

Welcome to the **Tarkeba E-commerce** monorepo! This repository contains both the client-side frontend and the server-side backend of the Tarkeba E-commerce platform.

## 📂 Project Structure

This is a monorepo containing two main parts:

- `/client`: The Next.js frontend application.
- `/server`: The NestJS backend application.

---

## 💻 Tech Stack

### Client (Frontend)
The client is a modern React web application built with performance and user experience in mind.
- **Framework**: [Next.js](https://nextjs.org/) (App Router, React 19)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **UI Components**: Radix UI primitives & Lucide Icons
- **State Management**: Redux Toolkit (`@reduxjs/toolkit`)
- **Forms & Validation**: React Hook Form with Zod schema validation
- **Other utilities**: `sonner` for toasts, `next-themes` for dark mode

### Server (Backend)
The server is a robust, scalable backend providing RESTful APIs for the application.
- **Framework**: [NestJS](https://nestjs.com/) v11
- **Database**: MongoDB via [Mongoose](https://mongoosejs.com/)
- **Authentication**: JWT, Passport (Local, Google OAuth20, Facebook)
- **Queue System**: BullMQ with Redis (`ioredis`) for asynchronous tasks
- **File Uploads**: Multer & Cloudinary integration
- **Emails**: Nodemailer & Resend
- **API Documentation**: Swagger UI (`@nestjs/swagger`)
- **Security**: Helmet, Express-rate-limit (`@nestjs/throttler`), HPP, CORS

---

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/en/) (v20 or higher recommended)
- [MongoDB](https://www.mongodb.com/) (or a MongoDB URI)
- [Redis](https://redis.io/) (for BullMQ queues)

### 1. Setup Backend
```bash
cd server
npm install
# Create a .env file based on the environment variables needed
npm run start:dev
```

### 2. Setup Frontend
```bash
cd client
npm install
# Configure necessary environment variables
npm run dev
```

## 📜 License
This project is proprietary and unlicensed.
