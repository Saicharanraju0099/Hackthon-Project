# 🚀 Hackathon-Friendly Tech Stack

## ⚡ Quick Setup Stack (2-3 Hours)

### **Frontend: React + Vite**
```bash
# Ultra-fast setup
npm create vite@latest mandi-app -- --template react-ts
cd mandi-app && npm install

# Essential packages
npm install @tanstack/react-query axios socket.io-client
npm install lucide-react tailwindcss @headlessui/react
```

**Why This Stack:**
- ⚡ **Vite**: Lightning-fast dev server (< 1 second startup)
- 🎯 **React**: Familiar to most developers
- 📱 **Tailwind**: Rapid UI development
- 🔄 **React Query**: Easy API state management

### **Backend: Express + SQLite**
```bash
# Minimal backend setup
mkdir mandi-api && cd mandi-api
npm init -y
npm install express cors socket.io sqlite3 jsonwebtoken bcryptjs
npm install -D nodemon @types/node typescript ts-node
```

**Why This Stack:**
- 🚀 **Express**: Quick API setup
- 💾 **SQLite**: Zero-config database
- 🔌 **Socket.io**: Real-time features out-of-the-box
- 🔐 **JWT**: Simple authentication

### **AI Services: OpenAI API**
```bash
npm install openai
```

**Why OpenAI:**
- 🤖 **GPT-3.5**: Perfect for negotiation suggestions
- 🌐 **Built-in Translation**: Multi-language support
- 📊 **Market Analysis**: Price prediction capabilities
- 🔑 **Simple API**: Just need API key

---

## 🏗️ Minimal Architecture (MVP)

### **File Structure**
```
mandi-hackathon/
├── frontend/                 # React + Vite
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/           # Main app screens
│   │   ├── hooks/           # Custom React hooks
│   │   └── utils/           # Helper functions
│   └── package.json
├── backend/                 # Express API
│   ├── src/
│   │   ├── routes/          # API endpoints
│   │   ├── models/          # Database models
│   │   ├── middleware/      # Auth, validation
│   │   └── services/        # Business logic
│   ├── database.sqlite      # SQLite database
│   └── package.json
└── README.md
```

### **Database Schema (SQLite)**
```sql
-- Simple 4-table setup
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE,
  role TEXT CHECK(role IN ('buyer', 'vendor')),
  language TEXT DEFAULT 'en'
);

CREATE TABLE products (
  id INTEGER PRIMARY KEY,
  vendor_id INTEGER,
  name TEXT NOT NULL,
  price REAL NOT NULL,
  unit TEXT DEFAULT 'kg',
  FOREIGN KEY(vendor_id) REFERENCES users(id)
);

CREATE TABLE negotiations (
  id INTEGER PRIMARY KEY,
  buyer_id INTEGER,
  product_id INTEGER,
  current_price REAL,
  status TEXT DEFAULT 'active',
  FOREIGN KEY(buyer_id) REFERENCES users(id),
  FOREIGN KEY(product_id) REFERENCES products(id)
);

CREATE TABLE messages (
  id INTEGER PRIMARY KEY,
  negotiation_id INTEGER,
  sender_id INTEGER,
  content TEXT,
  price_offer REAL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(negotiation_id) REFERENCES negotiations(id)
);
```

---

## 🎯 Core Features Implementation

### **1. Voice Input (Web Speech API)**
```javascript
// No external dependencies needed!
const recognition = new webkitSpeechRecognition();
recognition.lang = 'hi-IN'; // Hindi support
recognition.onresult = (event) => {
  const transcript = event.results[0][0].transcript;
  setSearchQuery(transcript);
};
```

### **2. Real-time Chat (Socket.io)**
```javascript
// Frontend
const socket = io('http://localhost:3001');
socket.emit('join-negotiation', negotiationId);
socket.on('new-message', (message) => {
  setMessages(prev => [...prev, message]);
});

// Backend
io.on('connection', (socket) => {
  socket.on('send-message', (data) => {
    io.to(data.negotiationId).emit('new-message', data);
  });
});
```

### **3. AI Suggestions (OpenAI)**
```javascript
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

async function getNegotiationSuggestion(currentPrice, marketPrice, userRole) {
  const prompt = `
    Current offer: ₹${currentPrice}
    Market price: ₹${marketPrice}
    User role: ${userRole}
    
    Provide a brief negotiation suggestion in JSON format:
    {"suggestion": "text", "recommendedPrice": number, "confidence": number}
  `;
  
  const response = await openai.chat.completions.create({
    model: "gpt-3.5-turbo",
    messages: [{ role: "user", content: prompt }],
    max_tokens: 150
  });
  
  return JSON.parse(response.choices[0].message.content);
}
```

### **4. Translation (OpenAI)**
```javascript
async function translateText(text, targetLanguage) {
  const response = await openai.chat.completions.create({
    model: "gpt-3.5-turbo",
    messages: [{
      role: "user",
      content: `Translate "${text}" to ${targetLanguage}. Return only the translation.`
    }],
    max_tokens: 100
  });
  
  return response.choices[0].message.content.trim();
}
```

---

## 📱 Mobile-First UI Components

### **Quick Tailwind Setup**
```bash
# Install Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Add to tailwind.config.js
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {
      colors: {
        primary: '#f97316', // Orange theme
        secondary: '#22c55e' // Green theme
      }
    }
  }
}
```

### **Essential Components**
```jsx
// VoiceSearch.jsx - 20 lines
function VoiceSearch({ onResult }) {
  const [isListening, setIsListening] = useState(false);
  
  const startListening = () => {
    const recognition = new webkitSpeechRecognition();
    recognition.lang = 'hi-IN';
    recognition.onresult = (e) => onResult(e.results[0][0].transcript);
    recognition.start();
    setIsListening(true);
  };

  return (
    <button onClick={startListening} className="btn-primary">
      {isListening ? '🎤 Listening...' : '🎤 Voice Search'}
    </button>
  );
}

// ProductCard.jsx - 30 lines
function ProductCard({ product, onNegotiate }) {
  return (
    <div className="bg-white rounded-lg shadow p-4 m-2">
      <img src={product.image} className="w-full h-32 object-cover rounded" />
      <h3 className="font-bold mt-2">{product.name}</h3>
      <p className="text-2xl text-primary">₹{product.price}/{product.unit}</p>
      <button 
        onClick={() => onNegotiate(product)}
        className="w-full bg-primary text-white py-2 rounded mt-2"
      >
        💬 Negotiate
      </button>
    </div>
  );
}
```

---

## 🚀 Deployment (5 Minutes)

### **Frontend: Vercel**
```bash
# Deploy frontend
npm run build
npx vercel --prod
```

### **Backend: Railway/Render**
```bash
# Add to package.json
"scripts": {
  "start": "node dist/index.js",
  "build": "tsc"
}

# Deploy to Railway
railway login
railway init
railway up
```

### **Database: Railway PostgreSQL**
```bash
# Switch from SQLite to PostgreSQL for production
railway add postgresql
# Update connection string in .env
```

---

## 🎯 Hackathon Timeline (24 Hours)

### **Hour 0-2: Setup**
- [ ] Initialize React + Vite frontend
- [ ] Setup Express backend with SQLite
- [ ] Basic authentication (JWT)
- [ ] Socket.io connection

### **Hour 2-6: Core Features**
- [ ] Product listing (vendor)
- [ ] Product search (buyer)
- [ ] Basic negotiation chat
- [ ] Price display

### **Hour 6-12: AI Integration**
- [ ] OpenAI API integration
- [ ] Negotiation suggestions
- [ ] Basic translation
- [ ] Voice input (Web Speech API)

### **Hour 12-18: Mobile UI**
- [ ] Responsive design
- [ ] Touch-friendly interface
- [ ] Bottom navigation
- [ ] Voice search

### **Hour 18-22: Polish**
- [ ] Error handling
- [ ] Loading states
- [ ] Notifications
- [ ] Demo data

### **Hour 22-24: Demo Prep**
- [ ] Deploy to production
- [ ] Create demo accounts
- [ ] Prepare presentation
- [ ] Test user flow

---

## 💡 Hackathon Tips

### **Quick Wins:**
1. **Use Mock Data**: Don't waste time on complex data entry
2. **Focus on Core Flow**: Vendor lists → Buyer negotiates → Deal done
3. **Fake AI Initially**: Hard-code smart responses, add real AI later
4. **Mobile-First**: Design for phone screens only

### **Demo-Ready Features:**
- 🎤 **Voice search** (impressive but simple)
- 💬 **Real-time chat** (shows technical skill)
- 🤖 **AI suggestions** (wow factor)
- 🌐 **Language switching** (addresses problem statement)

### **Fallback Plans:**
- If OpenAI fails → Use pre-written responses
- If voice fails → Show text input
- If real-time fails → Use polling
- If translation fails → Show original text

### **Presentation Points:**
1. **Problem**: Language barriers in local markets
2. **Solution**: Voice + AI + Real-time negotiation
3. **Demo**: Complete user flow in 3 minutes
4. **Impact**: Inclusive trade for low-literacy users
5. **Tech**: Modern stack with AI integration

This stack gets you from zero to demo in under 24 hours while hitting all the key requirements! 🚀