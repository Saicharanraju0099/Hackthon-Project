# 🚀 Execution Plan: Multilingual Mandi

## Phase 1: Immediate Setup (Day 1-2)

### Step 1: Environment Setup
```bash
# Create project structure
mkdir multilingual-mandi
cd multilingual-mandi

# Initialize git
git init
git remote add origin https://github.com/yourusername/multilingual-mandi.git

# Create basic structure
mkdir frontend backend docs
```

### Step 2: Frontend Setup (React + Vite)
```bash
cd frontend
npm create vite@latest . -- --template react-ts
npm install

# Install essential packages
npm install @tanstack/react-query axios socket.io-client
npm install lucide-react tailwindcss @headlessui/react
npm install react-router-dom @types/react-router-dom
npm install react-hook-form @hookform/resolvers zod

# Setup Tailwind
npx tailwindcss init -p
```

### Step 3: Backend Setup (Express + TypeScript)
```bash
cd ../backend
npm init -y

# Install dependencies
npm install express cors socket.io sqlite3 jsonwebtoken bcryptjs
npm install dotenv multer helmet express-rate-limit
npm install openai @google-cloud/translate

# Install dev dependencies
npm install -D nodemon @types/node typescript ts-node
npm install -D @types/express @types/cors @types/jsonwebtoken @types/bcryptjs

# Initialize TypeScript
npx tsc --init
```

### Step 4: Database Setup (SQLite for MVP)
```bash
# Create database directory
mkdir database

# Install database tools
npm install better-sqlite3 @types/better-sqlite3
```

---

## Phase 2: Core Development (Day 3-7)

### Step 1: Backend Foundation
Create these files in `backend/src/`:

**`database/schema.sql`**
```sql
-- Users table
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    phone TEXT,
    password_hash TEXT NOT NULL,
    role TEXT CHECK(role IN ('buyer', 'vendor')) NOT NULL,
    language TEXT DEFAULT 'en',
    location_city TEXT,
    location_state TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE IF NOT EXISTS products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vendor_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL,
    price REAL NOT NULL,
    unit TEXT DEFAULT 'kg',
    stock_quantity REAL,
    image_url TEXT,
    is_active BOOLEAN DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(vendor_id) REFERENCES users(id)
);

-- Negotiations table
CREATE TABLE IF NOT EXISTS negotiations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    buyer_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    initial_price REAL NOT NULL,
    current_price REAL NOT NULL,
    quantity REAL NOT NULL,
    status TEXT DEFAULT 'active' CHECK(status IN ('active', 'accepted', 'rejected', 'expired')),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(buyer_id) REFERENCES users(id),
    FOREIGN KEY(product_id) REFERENCES products(id)
);

-- Messages table
CREATE TABLE IF NOT EXISTS messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    negotiation_id INTEGER NOT NULL,
    sender_id INTEGER NOT NULL,
    content TEXT NOT NULL,
    message_type TEXT DEFAULT 'text' CHECK(message_type IN ('text', 'price_offer', 'acceptance', 'rejection')),
    price_offer REAL,
    original_language TEXT DEFAULT 'en',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(negotiation_id) REFERENCES negotiations(id),
    FOREIGN KEY(sender_id) REFERENCES users(id)
);
```

**`server.ts`**
```typescript
import express from 'express';
import cors from 'cors';
import { createServer } from 'http';
import { Server } from 'socket.io';
import Database from 'better-sqlite3';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import dotenv from 'dotenv';

dotenv.config();

const app = express();
const server = createServer(app);
const io = new Server(server, {
  cors: { origin: "http://localhost:5173" }
});

// Database setup
const db = new Database('./database/mandi.db');

// Middleware
app.use(cors());
app.use(express.json());

// Auth middleware
const authenticateToken = (req: any, res: any, next: any) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.sendStatus(401);
  }

  jwt.verify(token, process.env.JWT_SECRET || 'secret', (err: any, user: any) => {
    if (err) return res.sendStatus(403);
    req.user = user;
    next();
  });
};

// Routes
app.post('/api/auth/register', async (req, res) => {
  try {
    const { name, email, password, role, language, phone } = req.body;
    const hashedPassword = await bcrypt.hash(password, 10);
    
    const stmt = db.prepare(`
      INSERT INTO users (name, email, password_hash, role, language, phone)
      VALUES (?, ?, ?, ?, ?, ?)
    `);
    
    const result = stmt.run(name, email, hashedPassword, role, language, phone);
    const token = jwt.sign({ userId: result.lastInsertRowid, role }, process.env.JWT_SECRET || 'secret');
    
    res.json({ token, user: { id: result.lastInsertRowid, name, email, role } });
  } catch (error) {
    res.status(400).json({ error: 'Registration failed' });
  }
});

app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = db.prepare('SELECT * FROM users WHERE email = ?').get(email);
    
    if (!user || !await bcrypt.compare(password, user.password_hash)) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = jwt.sign({ userId: user.id, role: user.role }, process.env.JWT_SECRET || 'secret');
    res.json({ token, user: { id: user.id, name: user.name, email: user.email, role: user.role } });
  } catch (error) {
    res.status(400).json({ error: 'Login failed' });
  }
});

// Products routes
app.get('/api/products', (req, res) => {
  const products = db.prepare(`
    SELECT p.*, u.name as vendor_name 
    FROM products p 
    JOIN users u ON p.vendor_id = u.id 
    WHERE p.is_active = 1
  `).all();
  res.json(products);
});

app.post('/api/products', authenticateToken, (req, res) => {
  try {
    const { name, description, category, price, unit, stock_quantity } = req.body;
    const stmt = db.prepare(`
      INSERT INTO products (vendor_id, name, description, category, price, unit, stock_quantity)
      VALUES (?, ?, ?, ?, ?, ?, ?)
    `);
    
    const result = stmt.run(req.user.userId, name, description, category, price, unit, stock_quantity);
    res.json({ id: result.lastInsertRowid, message: 'Product created successfully' });
  } catch (error) {
    res.status(400).json({ error: 'Failed to create product' });
  }
});

// Socket.io for real-time features
io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  socket.on('join-negotiation', (negotiationId) => {
    socket.join(`negotiation-${negotiationId}`);
  });
  
  socket.on('send-message', (data) => {
    // Save message to database
    const stmt = db.prepare(`
      INSERT INTO messages (negotiation_id, sender_id, content, message_type, price_offer)
      VALUES (?, ?, ?, ?, ?)
    `);
    
    const result = stmt.run(
      data.negotiationId,
      data.senderId,
      data.content,
      data.messageType || 'text',
      data.priceOffer || null
    );
    
    // Broadcast to negotiation room
    io.to(`negotiation-${data.negotiationId}`).emit('new-message', {
      id: result.lastInsertRowid,
      ...data,
      timestamp: new Date()
    });
  });
});

const PORT = process.env.PORT || 3001;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Step 2: Frontend Core Components

**`frontend/src/components/VoiceSearch.tsx`**
```typescript
import React, { useState } from 'react';
import { Mic, MicOff } from 'lucide-react';

interface VoiceSearchProps {
  onResult: (text: string) => void;
  language?: string;
}

export const VoiceSearch: React.FC<VoiceSearchProps> = ({ onResult, language = 'en-US' }) => {
  const [isListening, setIsListening] = useState(false);

  const startListening = () => {
    if (!('webkitSpeechRecognition' in window)) {
      alert('Speech recognition not supported');
      return;
    }

    const recognition = new (window as any).webkitSpeechRecognition();
    recognition.continuous = false;
    recognition.interimResults = false;
    recognition.lang = language === 'hi' ? 'hi-IN' : language === 'te' ? 'te-IN' : 'en-US';

    recognition.onstart = () => setIsListening(true);
    recognition.onend = () => setIsListening(false);
    
    recognition.onresult = (event: any) => {
      const transcript = event.results[0][0].transcript;
      onResult(transcript);
    };

    recognition.onerror = () => {
      setIsListening(false);
      alert('Speech recognition error');
    };

    recognition.start();
  };

  return (
    <button
      onClick={startListening}
      disabled={isListening}
      className={`p-3 rounded-full ${
        isListening 
          ? 'bg-red-500 text-white animate-pulse' 
          : 'bg-blue-500 text-white hover:bg-blue-600'
      }`}
    >
      {isListening ? <MicOff size={20} /> : <Mic size={20} />}
    </button>
  );
};
```

**`frontend/src/pages/BuyerDashboard.tsx`**
```typescript
import React, { useState, useEffect } from 'react';
import { VoiceSearch } from '../components/VoiceSearch';
import { ProductCard } from '../components/ProductCard';

export const BuyerDashboard: React.FC = () => {
  const [products, setProducts] = useState([]);
  const [searchQuery, setSearchQuery] = useState('');
  const [language, setLanguage] = useState('en');

  useEffect(() => {
    fetchProducts();
  }, []);

  const fetchProducts = async () => {
    try {
      const response = await fetch('http://localhost:3001/api/products');
      const data = await response.json();
      setProducts(data);
    } catch (error) {
      console.error('Failed to fetch products:', error);
    }
  };

  const handleVoiceResult = (text: string) => {
    setSearchQuery(text);
  };

  const filteredProducts = products.filter((product: any) =>
    product.name.toLowerCase().includes(searchQuery.toLowerCase())
  );

  return (
    <div className="min-h-screen bg-gray-50 p-4">
      <div className="max-w-md mx-auto">
        <h1 className="text-2xl font-bold text-center mb-6">मंडी Mandi</h1>
        
        {/* Search Section */}
        <div className="bg-white rounded-lg p-4 mb-6 shadow">
          <div className="flex items-center space-x-3">
            <input
              type="text"
              value={searchQuery}
              onChange={(e) => setSearchQuery(e.target.value)}
              placeholder="Search products..."
              className="flex-1 p-2 border rounded-lg"
            />
            <VoiceSearch onResult={handleVoiceResult} language={language} />
          </div>
        </div>

        {/* Products Grid */}
        <div className="grid grid-cols-1 gap-4">
          {filteredProducts.map((product: any) => (
            <ProductCard key={product.id} product={product} />
          ))}
        </div>
      </div>
    </div>
  );
};
```

---

## Phase 3: AI Integration (Day 8-10)

### Step 1: OpenAI Integration
```bash
cd backend
npm install openai
```

**`backend/src/services/aiService.ts`**
```typescript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export class AIService {
  static async getNegotiationSuggestion(
    currentPrice: number,
    marketPrice: number,
    userRole: 'buyer' | 'vendor'
  ) {
    try {
      const prompt = `
        You are a negotiation assistant for a local marketplace in India.
        Current offer: ₹${currentPrice}
        Market price: ₹${marketPrice}
        User role: ${userRole}
        
        Provide a brief negotiation suggestion in JSON format:
        {
          "suggestion": "brief advice in simple English",
          "recommendedPrice": number,
          "confidence": number (0-100),
          "reasoning": "why this suggestion"
        }
      `;

      const response = await openai.chat.completions.create({
        model: "gpt-3.5-turbo",
        messages: [{ role: "user", content: prompt }],
        max_tokens: 200,
        temperature: 0.7,
      });

      return JSON.parse(response.choices[0].message.content || '{}');
    } catch (error) {
      console.error('AI service error:', error);
      return {
        suggestion: "Consider the market price when making your offer",
        recommendedPrice: marketPrice,
        confidence: 50,
        reasoning: "Based on current market conditions"
      };
    }
  }

  static async translateText(text: string, targetLanguage: string) {
    try {
      const response = await openai.chat.completions.create({
        model: "gpt-3.5-turbo",
        messages: [{
          role: "user",
          content: `Translate this text to ${targetLanguage}: "${text}". Return only the translation.`
        }],
        max_tokens: 100,
      });

      return response.choices[0].message.content?.trim() || text;
    } catch (error) {
      console.error('Translation error:', error);
      return text;
    }
  }
}
```

### Step 2: Add AI Routes
```typescript
// Add to server.ts
app.post('/api/ai/negotiate', authenticateToken, async (req, res) => {
  try {
    const { currentPrice, marketPrice, userRole } = req.body;
    const suggestion = await AIService.getNegotiationSuggestion(currentPrice, marketPrice, userRole);
    res.json(suggestion);
  } catch (error) {
    res.status(500).json({ error: 'AI service unavailable' });
  }
});

app.post('/api/ai/translate', async (req, res) => {
  try {
    const { text, targetLanguage } = req.body;
    const translation = await AIService.translateText(text, targetLanguage);
    res.json({ translation });
  } catch (error) {
    res.status(500).json({ error: 'Translation service unavailable' });
  }
});
```

---

## Phase 4: Deployment (Day 11-12)

### Step 1: Environment Configuration
**`backend/.env`**
```env
NODE_ENV=production
PORT=3001
JWT_SECRET=your-super-secret-jwt-key-here
OPENAI_API_KEY=your-openai-api-key-here
DATABASE_URL=./database/mandi.db
```

**`frontend/.env`**
```env
VITE_API_URL=http://localhost:3001
VITE_SOCKET_URL=http://localhost:3001
```

### Step 2: Build Scripts
**`backend/package.json`**
```json
{
  "scripts": {
    "dev": "nodemon src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "init-db": "node -e \"require('./src/database/init.js')\""
  }
}
```

**`frontend/package.json`**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

### Step 3: Deploy to Railway/Render
```bash
# Backend deployment
cd backend
npm run build

# Deploy to Railway
railway login
railway init
railway add postgresql  # For production database
railway up

# Frontend deployment to Vercel
cd ../frontend
npm run build
npx vercel --prod
```

---

## Phase 5: Testing & Launch (Day 13-14)

### Step 1: Create Test Data
**`backend/src/database/seed.ts`**
```typescript
import Database from 'better-sqlite3';
import bcrypt from 'bcryptjs';

const db = new Database('./database/mandi.db');

async function seedDatabase() {
  // Create test users
  const hashedPassword = await bcrypt.hash('password123', 10);
  
  // Vendor user
  const vendorStmt = db.prepare(`
    INSERT INTO users (name, email, password_hash, role, language, phone)
    VALUES (?, ?, ?, ?, ?, ?)
  `);
  
  const vendorId = vendorStmt.run(
    'राम किसान', 'vendor@demo.com', hashedPassword, 'vendor', 'hi', '+91 9876543210'
  ).lastInsertRowid;

  // Buyer user
  const buyerId = vendorStmt.run(
    'सुनीता शर्मा', 'buyer@demo.com', hashedPassword, 'buyer', 'hi', '+91 9876543211'
  ).lastInsertRowid;

  // Sample products
  const productStmt = db.prepare(`
    INSERT INTO products (vendor_id, name, description, category, price, unit, stock_quantity)
    VALUES (?, ?, ?, ?, ?, ?, ?)
  `);

  productStmt.run(vendorId, 'ताजा टमाटर', 'स्थानीय खेत से ताजा टमाटर', 'vegetables', 50, 'kg', 100);
  productStmt.run(vendorId, 'प्याज', 'अच्छी गुणवत्ता का प्याज', 'vegetables', 30, 'kg', 50);
  productStmt.run(vendorId, 'आलू', 'ताजा आलू', 'vegetables', 25, 'kg', 200);

  console.log('Database seeded successfully!');
}

seedDatabase().catch(console.error);
```

### Step 2: Mobile Testing
```bash
# Test on mobile devices
npm install -g ngrok

# Expose local server
ngrok http 3001

# Update frontend .env with ngrok URL
VITE_API_URL=https://your-ngrok-url.ngrok.io
```

---

## Phase 6: Production Optimization (Day 15+)

### Step 1: Performance Optimization
- Add Redis for caching
- Implement image compression
- Add service worker for offline support
- Optimize bundle size

### Step 2: Security Hardening
- Add rate limiting
- Implement HTTPS
- Add input validation
- Set up monitoring

### Step 3: Scale Preparation
- Database optimization
- Load balancing setup
- CDN integration
- Error tracking

---

## 🚀 Quick Start Commands

```bash
# Clone and setup
git clone https://github.com/yourusername/multilingual-mandi.git
cd multilingual-mandi

# Install dependencies
cd backend && npm install
cd ../frontend && npm install

# Setup environment
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Initialize database
cd backend && npm run init-db && npm run seed

# Start development
# Terminal 1
cd backend && npm run dev

# Terminal 2
cd frontend && npm run dev

# Open http://localhost:5173
```

This execution plan takes you from concept to working application in 2 weeks, with a deployable MVP ready in the first week! 🎯