<p align="center">
  <img src="https://res.cloudinary.com/drvgczmup/image/upload/v1762892241/tarkeba-logo_ptqtkv.jpg" width="150" alt="tarkeba-logo" />
</p>
<p align="center">Tarkeba is an e-commerce platform for selling perfumes 🛍️🌸</p>

# Tarkeba E-commerce Platform

Welcome to the **Tarkeba E-commerce** monorepo! This repository contains both the client-side frontend and the server-side backend of the Tarkeba E-commerce platform.

## 📂 Project Structure

This is a monorepo containing two main parts:

- `/client`: The Next.js frontend application.
- `/server`: The NestJS backend application.

---

## ✨ Key Features

- **User Authentication**: Secure authentication system supporting Local login, Google OAuth2.0, and Facebook integrations with role-based routing (Admin → Dashboard).
- **Product & Category Management**: E-commerce catalog browsing with dynamic filtering, pagination, and variant support.
- **Arabic Localization & RTL Support**: Complete Arabic RTL layout utilizing the Cairo font, with centralized constants for easy text maintenance and scalability.
- **Complete Checkout & Payments**: Comprehensive checkout flow including shopping cart, shipping address forms, and payment method selection (Paymob Wallet & Cash on Delivery).
- **Admin Dashboard**: Dedicated management portal for overseeing Products, Orders, Categories, and Users.
- **Media Uploads**: Seamless image processing and cloud storage integration using Multer and Cloudinary.
- **Asynchronous Task Processing**: Background job handling for email notifications and heavy tasks using BullMQ and Redis.
- **Modern UI/UX**: Fully responsive interface with dark mode support, built with Next.js App Router, Tailwind CSS v4, and Radix UI.

---

## 🏗️ Architecture

- **Monorepo Strategy**: Both client and server codebases reside in a single repository for easier dependency management, coordinated deployments, and shared context.
- **Client Architecture (Next.js)**: Utilizes Next.js 16 App Router (with Turbopack). It relies on Redux Toolkit and RTK Query for efficient API state management and data fetching.
- **Server Architecture (NestJS)**: Adopts a highly modular, domain-driven design pattern standard in NestJS v11. Features are separated into isolated modules (Controllers, Services) promoting maintainability.
- **Database Architecture**: Employs MongoDB with Mongoose for flexible, schema-driven NoSQL data modeling.
- **Background Job Architecture**: Offloads long-running processes (like sending emails via Resend/Nodemailer) from the main Node.js event loop using a Redis-backed BullMQ message queue.
- **Constants Architecture**: UI text is centralized in the frontend to provide type-safe, maintainable, and localization-ready text management.

---

## 💻 Tech Stack

### Client (Frontend)
The client is a modern React web application built with performance and user experience in mind.
- **Framework**: [Next.js](https://nextjs.org/) 16 (App Router, TypeScript)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) & Cairo Arabic Font
- **UI Components**: Radix UI primitives, shadcn/ui & Lucide Icons
- **State Management**: Redux Toolkit & RTK Query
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
*The backend API will run on http://localhost:5000/api*

### 2. Setup Frontend
```bash
cd client
npm install
# Configure necessary environment variables
npm run dev
```
*The frontend application will run on http://localhost:3000*

## 📜 License
This project is proprietary and unlicensed.
