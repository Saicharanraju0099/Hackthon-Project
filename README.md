# The Multilingual Mandi

A web platform for local vendors and buyers that enables multilingual communication, real-time price discovery, and AI-assisted negotiation to make local trade in India more inclusive, transparent, and efficient.

## Features

- **Multilingual Support**: Communicate in Hindi, English, and regional Indian languages
- **Real-time Price Discovery**: Live market prices and trends
- **AI-Assisted Negotiation**: Smart suggestions for fair pricing
- **Vendor Profiles**: Detailed seller information and ratings
- **Buyer Dashboard**: Track orders, favorites, and negotiations
- **Mobile Responsive**: Works seamlessly on all devices

## Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **Real-time**: Socket.io
- **Authentication**: JWT-based auth

## Quick Start

1. Install dependencies:
   ```bash
   npm run install:all
   ```

2. Set up environment variables:
   ```bash
   cp server/.env.example server/.env
   # Edit server/.env with your database and API keys
   ```

3. Set up database:
   ```bash
   npm run db:migrate
   npm run db:generate
   ```

4. Start development servers:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
multilingual-mandi/
├── client/          # Next.js frontend
├── server/          # Express backend
├── shared/          # Shared types and utilities
└── docs/           # Documentation
```

## Environment Setup

### Server (.env)
```
DATABASE_URL="postgresql://username:password@localhost:5432/mandi_db"
JWT_SECRET="your-jwt-secret"
GOOGLE_TRANSLATE_API_KEY="your-google-translate-key"
PORT=5000
```

### Client (.env.local)
```
NEXT_PUBLIC_API_URL="http://localhost:5000"
NEXT_PUBLIC_SOCKET_URL="http://localhost:5000"
```