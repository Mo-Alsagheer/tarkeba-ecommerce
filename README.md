# Tarkeba E-commerce Platform

Welcome to the **Tarkeba E-commerce** monorepo! This repository contains both the client-side frontend and the server-side backend of the Tarkeba E-commerce platform.

## 📂 Project Structure

This is a monorepo containing two main parts:

- `/client`: The Next.js frontend application.
- `/server`: The NestJS backend application.

---

## ✨ Key Features

- **User Authentication**: Secure authentication system supporting Local login, Google OAuth2.0, and Facebook integrations.
- **Product Management**: E-commerce catalog browsing with dynamic filtering and categorization.
- **Media Uploads**: Seamless image processing and cloud storage integration using Multer and Cloudinary.
- **Asynchronous Task Processing**: Background job handling for email notifications and heavy tasks using BullMQ and Redis.
- **Modern UI/UX**: Fully responsive and accessible interface with dark mode support, built with Next.js App Router and Tailwind CSS v4.
- **Interactive Elements**: Dynamic animations and interactions using Radix UI and custom animations.
- **Form Handling**: Robust client-side validation using React Hook Form and Zod.

---

## 🏗️ Architecture

- **Monorepo Strategy**: Both client and server codebases reside in a single repository for easier dependency management, coordinated deployments, and shared context.
- **Client Architecture (Next.js)**: Utilizes the Next.js App Router paradigm, blending React Server Components for optimal performance and SEO with Client Components for rich interactivity. Global state is managed predictably via Redux Toolkit.
- **Server Architecture (NestJS)**: Adopts a highly modular, domain-driven design pattern standard in NestJS. Features are separated into isolated modules (Controllers, Services) promoting maintainability and testability.
- **Database Architecture**: Employs MongoDB with Mongoose for flexible, schema-driven NoSQL data modeling.
- **Background Job Architecture**: Offloads long-running processes (like sending emails via Resend/Nodemailer) from the main Node.js event loop using a Redis-backed BullMQ message queue.---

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
