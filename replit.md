# NX-MD BOT - WhatsApp Automation Platform

## Overview
Full-stack WhatsApp automation platform built with Node.js/Express backend, React/Tailwind frontend, and MongoDB for storage. By Nutterx Technologies.

## Architecture
- **Frontend**: React + Tailwind CSS + shadcn/ui + wouter routing + TanStack Query
- **Backend**: Express.js with JWT authentication
- **Database**: MongoDB via Mongoose (hosted on MongoDB Atlas)
- **WhatsApp**: Baileys WhatsApp Web API for device linking
- **Session Storage**: WhatsApp credentials stored in MongoDB (Session model) for persistence across server restarts
- **Auth**: JWT tokens + bcrypt password hashing

## Key Features
- Landing page with feature showcase and contact section
- User registration/login with JWT
- WhatsApp device linking via QR code (Baileys generates QR, rendered as data URL) or pairing code (Baileys `requestPairingCode`)
- Confirmation DM sent to linked WhatsApp number with payment instructions and contact info
- M-Pesa style payment simulation (KSh 70/month, admin-configurable price)
- 30-day subscription timer with auto-expiry
- Bot feature controls (auto-reply, anti-spam, media downloader, etc.)
- Admin dashboard with user management, payment tracking, settings
- Automatic WhatsApp session reconnection from MongoDB on server restart
- Contact details throughout app: Nutterx Technologies, phone 0758891491

## Project Structure
```
client/src/
  pages/         - landing, login, register, dashboard, admin
  lib/auth.ts    - JWT token management + authenticated fetch helpers
  hooks/use-auth.ts - Auth hook
server/
  models/        - Mongoose models (User, Payment, Settings, Session)
  middleware/    - Auth & admin middleware (restricted user checks)
  routes.ts      - All API endpoints
  db.ts          - MongoDB connection
  whatsapp.ts    - Baileys WhatsApp session management (QR + pairing code)
  mongoAuthState.ts - MongoDB-backed Baileys auth state adapter
shared/
  schema.ts      - Zod schemas + TypeScript types
```

## Environment Variables
- MONGODB_URI - MongoDB Atlas connection string
- JWT_SECRET - Secret for JWT token signing
- ADMIN_KEY - Admin dashboard access key (42819408bot)
- SESSION_SECRET - Express session secret

## Admin Access
Navigate to `/admin?admin=true` and enter admin key to access the admin panel.

## API Routes
- POST /api/auth/register - User registration
- POST /api/auth/login - User login
- GET /api/auth/me - Current user
- POST /api/whatsapp/connect - Start WhatsApp session (body: { method: "qr"|"pairing", phoneNumber? })
- POST /api/whatsapp/disconnect - End WhatsApp session
- GET /api/whatsapp/status - Connection status + QR data URL / pairing code
- POST /api/payment/initiate - Start payment
- GET /api/payment/status/:txnId - Check payment
- GET /api/payment/history - User's payments
- PATCH /api/bot/settings - Update bot settings
- PATCH /api/bot/toggle - Toggle bot on/off
- GET /api/settings - Platform settings
- Admin routes (require x-admin-key header):
  - GET /api/admin/users, /api/admin/stats, /api/admin/payments
  - PATCH /api/admin/user/:id, /api/admin/settings
