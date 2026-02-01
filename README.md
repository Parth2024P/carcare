# AutoLuxe - Premium Car Service Booking

A dark luxury automotive service booking application built with React, Tailwind CSS, Framer Motion, and Lucide Icons.

## Tech Stack

- **React** (Vite)
- **Tailwind CSS** (v4)
- **Framer Motion** - Animations
- **Lucide React** - Icons
- **React Context API** - Auth, Booking state
- **LocalStorage** - Persistence (demo mode)

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Features

- **Floating Glass Navbar** - Home, Services, Login/Profile
- **Hero Section** - Dark luxury aesthetic with electric blue gradients
- **Service Cards** - Ceramic Coating, Oil Change, Full Detailing, Engine Tune-up, Tire Rotation, Brake Service
- **Login Modal** - Popup auth (any email/password works for demo)
- **Booking Wizard** - Step 1: Car type + Date/Time → Step 2: Mock payment
- **Auth Interruption** - If not logged in when clicking Next on booking, login modal appears; after login, flow continues to payment
- **Admin Dashboard** - Login with `admin@autoluxe.com` / `admin123` to view all bookings and total revenue

## Admin Access

- **Email:** `admin@autoluxe.com`
- **Password:** `admin123`

After logging in as admin, the "Admin" link appears in the navbar. Navigate to view all bookings and revenue.
