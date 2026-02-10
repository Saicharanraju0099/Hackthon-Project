# 🚀 Get Started - Multilingual Mandi

## One-Command Setup

```bash
# Run the quick setup script
./scripts/quick-setup.sh
```

This will create the entire project structure, install all dependencies, and set up the development environment.

## Manual Setup (if you prefer step-by-step)

### 1. Clone or Download
```bash
# If using git
git clone <your-repo-url>
cd multilingual-mandi

# Or create from scratch
mkdir multilingual-mandi && cd multilingual-mandi
```

### 2. Run Setup
```bash
# Make scripts executable
chmod +x scripts/*.sh

# Run the complete setup
./scripts/quick-setup.sh
```

### 3. Configure Environment
```bash
# Add your OpenAI API key to backend/.env
echo "OPENAI_API_KEY=your-actual-api-key-here" >> backend/.env
```

### 4. Start Development
```bash
# Start both frontend and backend
npm run dev
```

## 🎯 What You Get

After running the setup, you'll have:

### ✅ **Complete Project Structure**
```
multilingual-mandi/
├── frontend/          # React + Vite + TypeScript
├── backend/           # Express + TypeScript + SQLite
├── docs/             # Complete documentation
├── scripts/          # Automation scripts
└── package.json      # Root package manager
```

### ✅ **Working Features**
- **Authentication**: Login/Register system
- **Product Listing**: Vendors can add products
- **Real-time Chat**: Socket.io integration
- **Database**: SQLite with proper schema
- **API Endpoints**: RESTful API structure
- **Mobile UI**: Responsive Tailwind design

### ✅ **Development Tools**
- **Hot Reload**: Both frontend and backend
- **TypeScript**: Full type safety
- **Database Tools**: Easy reset and seeding
- **Deployment Scripts**: One-click deploy

## 🔧 Development Commands

```bash
# Start development (both servers)
npm run dev

# Install all dependencies
npm run install:all

# Reset database
./scripts/reset-db.sh

# Deploy to production
./scripts/deploy.sh

# Setup development environment
./scripts/dev-setup.sh
```

## 🌐 Access Your App

Once running:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3001
- **Health Check**: http://localhost:3001/health

## 🎨 Key Features to Implement

### Phase 1 (Week 1) - MVP
- [x] Project setup
- [x] Basic authentication
- [x] Product CRUD
- [x] Real-time chat foundation
- [ ] Voice input integration
- [ ] Basic AI suggestions
- [ ] Mobile-responsive UI

### Phase 2 (Week 2) - Enhanced Features
- [ ] OpenAI integration
- [ ] Translation services
- [ ] Advanced negotiation logic
- [ ] Price history tracking
- [ ] User profiles
- [ ] Order management

### Phase 3 (Week 3+) - Production Ready
- [ ] Payment integration
- [ ] Advanced AI features
- [ ] Performance optimization
- [ ] Security hardening
- [ ] Monitoring & analytics

## 🚀 Quick Demo Setup

Want to see it working immediately? Run this:

```bash
# 1. Setup project
./scripts/quick-setup.sh

# 2. Add demo OpenAI key (optional)
echo "OPENAI_API_KEY=demo-key" >> backend/.env

# 3. Start development
npm run dev

# 4. Open browser to http://localhost:5173
```

## 🛠️ Troubleshooting

### Common Issues:

**"Command not found: npm"**
- Install Node.js 18+ from https://nodejs.org

**"Permission denied"**
```bash
chmod +x scripts/*.sh
```

**"Database error"**
```bash
./scripts/reset-db.sh
```

**"Port already in use"**
```bash
# Kill processes on ports 3001 and 5173
lsof -ti:3001 | xargs kill -9
lsof -ti:5173 | xargs kill -9
```

## 📱 Mobile Testing

Test on your phone:
```bash
# Install ngrok for mobile testing
npm install -g ngrok

# Expose your local server
ngrok http 5173

# Use the ngrok URL on your phone
```

## 🎯 Next Steps

1. **Add OpenAI API Key**: Get one from https://platform.openai.com
2. **Customize UI**: Edit components in `frontend/src/components/`
3. **Add Features**: Follow the execution plan in `EXECUTION_PLAN.md`
4. **Deploy**: Use `./scripts/deploy.sh` when ready

## 📚 Documentation

- [Complete User Flow](docs/USER_FLOW.md)
- [System Architecture](docs/ARCHITECTURE_DIAGRAM.md)
- [Detailed Execution Plan](EXECUTION_PLAN.md)
- [Hackathon Tech Stack](docs/HACKATHON_STACK.md)

## 🤝 Need Help?

- Check the documentation in `docs/` folder
- Review the execution plan for detailed steps
- Look at example code in the generated files
- Test with the health check endpoint

## 🎉 You're Ready!

Your Multilingual Mandi platform is now set up and ready for development. The foundation is solid, and you can start building the amazing features that will make local trade more inclusive and efficient.

**Happy coding!** 🚀