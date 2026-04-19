# Anthropic Managed Agents - AI Business Helper

[![Next.js](https://img.shields.io/badge/Next.js-14-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38b2ac)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black)](https://vercel.com)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A modern SaaS platform that enables businesses to create and manage AI agents powered by Anthropic's Claude API. Users can commission AI agents to perform complex business tasks with a simple, intuitive interface - no technical expertise required.

## 🚀 Problem Solved

**The Challenge**: Businesses struggle with complex AI integration and managing domain-specific tasks across multiple tools and platforms. Technical barriers prevent non-technical users from leveraging powerful AI capabilities.

**Our Solution**: A unified platform where business users can simply describe tasks in natural language and have AI agents execute them automatically. From bookkeeping to data analysis, create custom agents for any business need - all through an intuitive web interface.

## 🏗️ Architecture Overview

```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="800" height="500" fill="#f8fafc"/>
  
  <!-- User Layer -->
  <circle cx="400" cy="40" r="20" fill="#10b981"/>
  <text x="400" y="45" text-anchor="middle" fill="white" font-size="12" font-weight="bold">User</text>
  
  <!-- Frontend (Vercel) -->
  <rect x="100" y="80" width="600" height="80" rx="10" fill="#3b82f6"/>
  <text x="400" y="125" text-anchor="middle" fill="white" font-size="16" font-weight="bold">Next.js Frontend (Vercel)</text>
  <text x="400" y="140" text-anchor="middle" fill="white" font-size="12">React + TypeScript + Tailwind</text>
  
  <!-- API Layer (Railway) -->
  <rect x="150" y="200" width="500" height="80" rx="10" fill="#8b5cf6"/>
  <text x="400" y="245" text-anchor="middle" fill="white" font-size="16" font-weight="bold">FastAPI Backend (Railway)</text>
  <text x="400" y="260" text-anchor="middle" fill="white" font-size="12">Python + Pydantic + SQLAlchemy</text>
  
  <!-- Database -->
  <rect x="250" y="320" width="300" height="60" rx="10" fill="#f59e0b"/>
  <text x="400" y="355" text-anchor="middle" fill="white" font-size="14" font-weight="bold">PostgreSQL Database</text>
  
  <!-- Anthropic API -->
  <rect x="600" y="290" width="150" height="60" rx="10" fill="#ef4444"/>
  <text x="675" y="325" text-anchor="middle" fill="white" font-size="12" font-weight="bold">Anthropic Claude API</text>
  
  <!-- Credit System -->
  <rect x="50" y="290" width="150" height="60" rx="10" fill="#06b6d4"/>
  <text x="125" y="325" text-anchor="middle" fill="white" font-size="12" font-weight="bold">Credit System</text>
  
  <!-- Connection Lines -->
  <line x1="400" y1="60" x2="400" y2="80" stroke="#6b7280" stroke-width="2"/>
  <line x1="400" y1="160" x2="400" y2="200" stroke="#6b7280" stroke-width="2"/>
  <line x1="400" y1="280" x2="400" y2="320" stroke="#6b7280" stroke-width="2"/>
  <line x1="500" y1="240" x2="600" y2="290" stroke="#6b7280" stroke-width="2"/>
  <line x1="200" y1="240" x2="125" y2="290" stroke="#6b7280" stroke-width="2"/>
  
  <!-- Labels -->
  <text x="400" y="180" text-anchor="middle" fill="#64748b" font-size="12">HTTPS API</text>
  <text x="550" y="270" text-anchor="middle" fill="#64748b" font-size="12">Claude API</text>
  <text x="175" y="270" text-anchor="middle" fill="#64748b" font-size="12">Credits: 2/agent</text>
</svg>
```

## 🛠️ Technology Stack

### Frontend
- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS + Radix UI Components
- **Animation**: Framer Motion
- **Icons**: Lucide React
- **Testing**: Cypress (E2E) + Jest (Unit)
- **Deployment**: Vercel

### Backend
- **Framework**: FastAPI
- **Language**: Python 3.9+
- **Database**: PostgreSQL with SQLAlchemy ORM
- **Authentication**: JWT tokens
- **Validation**: Pydantic models
- **Testing**: pytest
- **Deployment**: Railway (Docker)

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm/yarn
- Python 3.9+ and pip
- PostgreSQL 13+
- Anthropic API key

### Installation

#### Frontend Setup
```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your values

# Start development server
npm run dev
# Visit http://localhost:3000
```

#### Backend Setup
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your database and API keys

# Run database migrations
alembic upgrade head

# Start development server
uvicorn app.main:app --reload --port 8000
# API available at http://localhost:8000
# Documentation at http://localhost:8000/docs
```

## 📖 API Documentation

### Authentication
```javascript
// Login endpoint
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "password"
}
```

### Agent Creation
```javascript
// Create new AI agent
POST /api/agents
{
  "name": "Bookkeeping Assistant",
  "description": "Automated bookkeeping for small businesses",
  "type": "accounting",
  "prompt": "Process all financial transactions...",
  "longDescription": "Detailed requirements..."
}
// Cost: 2 credits
// Response includes task_id for tracking
```

### Tasks API
```javascript
// Get task status
GET /api/tasks/{task_id}
// Returns: { status, result, cost, created_at, completed_at }

// Get user's task history
GET /api/tasks/me
// Returns: array of task objects with pagination
```

## 💰 Credit System

- **Creating an agent**: 2 credits
- **Running tasks**: Variable cost based on agent complexity
- **Initial signup**: 10 free credits
- **Credit purchase**: Available via Stripe integration

## 🔐 Security Features

- JWT token authentication with refresh tokens
- API rate limiting per user
- Input validation and sanitization
- SOC-2 compliant logging (activity logs exported monthly)
- HTTPS-only deployment with SSL certificates

## 🧪 Testing

### Frontend Testing
```bash
# Run component tests
npm test

# Run E2E tests
npm run cypress:run

# Run specific test suite
npm test -- AgentCreate.test.js
```

### Backend Testing
```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=app

# Run specific test module
pytest tests/test_agents.py -v
```

## 📱 Features Overview

### User Dashboard
- **Create Agents**: Step-by-step wizard for building AI agents
- **Manage Tasks**: Track task progress and view results
- **Credit Balance**: Real-time credit monitoring
- **Activity History**: Complete audit trail of all actions

### Agent Management
- **15+ Agent Types**: Including accounting, legal, data analysis, and more
- **Custom Prompts**: Tailor agent behavior with detailed instructions
- **Task Templates**: Pre-built templates for common business tasks
- **Result Export**: Download results as PDF, CSV, or JSON

## 🏗️ Development

### Project Structure
```
├── src/
│   ├── app/                 # Next.js app directory
│   ├── components/          # Reusable UI components
│   └── lib/                 # Utility functions
├── api/                     # FastAPI backend
├── backend/tests/           # Backend tests
└── frontend/__tests__/      # Frontend tests
```

### Adding New Agent Types
1. Add agent type to `constants/agentTypes.ts`
2. Update validation schemas in backend
3. Add specific prompt templates
4. Create test cases for new functionality

## 🚀 Deployment

### Deploy to Vercel (Frontend)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-app/anthropic-managed-agents)

### Deploy to Railway (Backend)
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/123456)

### Environment Variables
```bash
# Required for all environments
DATABASE_URL=postgresql://...
ANTHROPIC_API_KEY=sk-ant-...
JWT_SECRET=your-jwt-secret
NEXTAUTH_SECRET=your-next-auth-secret

# Optional
NEXT_PUBLIC_API_URL=https://your-api.railway.app
```

## 📸 Screenshots

### Dashboard Overview
![Dashboard](https://via.placeholder.com/800x400?text=Dashboard+Screenshot)

### Agent Creation Wizard
![Create Agent](https://via.placeholder.com/800x600?text=Agent+Creation+Wizard)

### Task History
![History](https://via.placeholder.com/800x600?text=Task+History+Screenshot)

## 🔗 Useful Links

- [Live Demo](https://your-app.vercel.app)
- [API Documentation](https://your-api.railway.app/docs)
- [Issue Tracker](https://github.com/your-app/anthropic-managed-agents/issues)
- [Roadmap](https://trello.com/b/xyz123)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 👥 Support

- 📧 Email: support@anthropic-agents.com
- 💬 Discord: [Join our community](https://discord.gg/anthropic-agents)
- 📖 Documentation: [docs.anthropic-agents.com](https://docs.anthropic-agents.com)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with ❤️ using Next.js, FastAPI, and Claude AI
</p>