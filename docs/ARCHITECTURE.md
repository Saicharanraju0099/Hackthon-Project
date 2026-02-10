# Multilingual Mandi - Architecture Documentation

## Overview

The Multilingual Mandi is a mobile-first web platform designed to connect local vendors and buyers in India with multilingual support, real-time price discovery, and AI-assisted negotiation features.

## System Architecture

### Frontend (Next.js 14)
- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React hooks and context
- **Real-time**: Socket.io client
- **Mobile-first**: Responsive design optimized for mobile devices

### Backend (Node.js + Express)
- **Runtime**: Node.js
- **Framework**: Express.js with TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT-based authentication
- **Real-time**: Socket.io server
- **API**: RESTful APIs with proper error handling

### Database Schema (PostgreSQL)
- **Users**: User accounts with role-based access (Buyer/Vendor)
- **Products**: Product catalog with pricing and inventory
- **Negotiations**: Real-time negotiation sessions
- **Messages**: Multilingual messaging system
- **Orders**: Order management and tracking
- **Price History**: Historical pricing data for market insights

## Key Features

### 1. Multilingual Support
- **Languages**: Hindi, Telugu, English
- **Voice Input**: Speech-to-text in multiple languages
- **Text Translation**: Real-time message translation
- **UI Localization**: Complete interface translation

### 2. Real-time Price Discovery
- **Live Pricing**: WebSocket-based price updates
- **Market Trends**: Historical price analysis
- **Price Alerts**: Notifications for price changes
- **Competitive Pricing**: Market comparison tools

### 3. AI-Assisted Negotiation
- **Smart Suggestions**: AI-powered negotiation recommendations
- **Market Analysis**: Price trend analysis
- **Fair Pricing**: Market-based pricing suggestions
- **Strategy Tips**: Negotiation strategy recommendations

### 4. Mobile-First Design
- **Responsive UI**: Optimized for mobile devices
- **Touch-friendly**: Large buttons and easy navigation
- **Offline Support**: Basic functionality without internet
- **Low Bandwidth**: Optimized for slow connections

### 5. Low-Literacy Support
- **Visual Interface**: Icon-based navigation
- **Voice Commands**: Voice-controlled interactions
- **Simple Workflows**: Streamlined user journeys
- **Audio Feedback**: Voice prompts and confirmations

## Technical Stack

### Frontend Dependencies
```json
{
  "next": "14.0.4",
  "react": "^18.2.0",
  "typescript": "^5.3.3",
  "tailwindcss": "^3.3.6",
  "socket.io-client": "^4.7.4",
  "axios": "^1.6.2",
  "react-hook-form": "^7.48.2",
  "lucide-react": "^0.294.0"
}
```

### Backend Dependencies
```json
{
  "express": "^4.18.2",
  "prisma": "^5.7.1",
  "@prisma/client": "^5.7.1",
  "socket.io": "^4.7.4",
  "jsonwebtoken": "^9.0.2",
  "bcryptjs": "^2.4.3",
  "zod": "^3.22.4"
}
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Products
- `GET /api/products` - List products with filters
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (vendor only)
- `PUT /api/products/:id` - Update product (vendor only)

### Negotiations
- `GET /api/negotiations` - List user negotiations
- `POST /api/negotiations` - Start new negotiation
- `GET /api/negotiations/:id` - Get negotiation details
- `PUT /api/negotiations/:id` - Update negotiation

### AI Services
- `POST /api/ai/negotiation-suggestions` - Get AI suggestions
- `POST /api/ai/translate` - Translate text
- `GET /api/ai/market-insights/:category` - Market analysis

### Messages
- `GET /api/messages/conversations` - List conversations
- `GET /api/messages/conversation/:userId` - Get messages
- `POST /api/messages` - Send message

## Real-time Features (WebSocket)

### Socket Events
- `join_negotiation` - Join negotiation room
- `send_message` - Send message in negotiation
- `price_update` - Real-time price updates
- `typing_start/stop` - Typing indicators
- `user_online/offline` - User presence

## Security Features

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- API rate limiting
- Input validation with Zod

### Data Protection
- Password hashing with bcrypt
- SQL injection prevention with Prisma
- XSS protection with helmet
- CORS configuration

## Performance Optimizations

### Frontend
- Code splitting with Next.js
- Image optimization
- Lazy loading components
- Service worker for offline support

### Backend
- Database query optimization
- Connection pooling
- Response caching
- Compression middleware

### Mobile Optimizations
- Reduced bundle size
- Touch-optimized UI
- Gesture support
- Fast loading times

## Deployment Architecture

### Development
```
Client (localhost:3000) ↔ Server (localhost:5000) ↔ PostgreSQL
```

### Production
```
CDN → Load Balancer → App Servers → Database Cluster
                   ↓
              WebSocket Servers
```

## Monitoring & Analytics

### Application Monitoring
- Error tracking and logging
- Performance monitoring
- User analytics
- API usage metrics

### Business Metrics
- User engagement
- Transaction volume
- Negotiation success rates
- Market price trends

## Future Enhancements

### Phase 2 Features
- Payment integration
- Delivery tracking
- Vendor verification
- Advanced AI features

### Scalability Improvements
- Microservices architecture
- Redis for caching
- CDN for static assets
- Database sharding

## Development Guidelines

### Code Standards
- TypeScript for type safety
- ESLint for code quality
- Prettier for formatting
- Conventional commits

### Testing Strategy
- Unit tests with Jest
- Integration tests
- E2E tests with Playwright
- API testing with Postman

### Deployment Process
- CI/CD with GitHub Actions
- Docker containerization
- Blue-green deployment
- Database migrations