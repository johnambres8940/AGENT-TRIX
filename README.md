# AGENT-TRIX

**The Era of Autonomous AI** - A modern, high-tech web platform for designing, simulating, and deploying autonomous AI agents.

![Modern AI Agent Platform](https://img.shields.io/badge/AI-Powered-00D4FF?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql)

## Features

### Core Capabilities

**AI Agent Creation**
- Generate intelligent agent ideas from natural language prompts
- Design agents with custom reasoning patterns and execution steps
- AI-powered summary improvements and simulations

**Interactive Agent Deployment**
- Convert agent ideas into functional, interactive chatbots
- Real-time conversations with deployed AI agents
- Persistent chat sessions with conversation history

**Data Visualization**
- AI agents can create interactive charts (bar, line, pie)
- Intelligent data visualization through OpenAI function calling
- Charts integrated seamlessly in chat conversations

**Multi-Agent Collaboration**
- Create teams of AI agents that work together
- Turn-based dialogue system for complex problem solving
- Interactive flowchart visualization of agent interactions

**Professional Reporting**
- Export chat conversations as PDF reports
- Collaboration dialogues saved with agent details and reasoning
- Charts and visualizations included in PDF exports

### Technology Stack

**Frontend**
- React 18 with TypeScript
- Vite for blazing-fast development
- TanStack Query for server state management
- Tailwind CSS with modern design system
- shadcn/ui component library
- Recharts for data visualization
- @react-pdf/renderer for PDF generation

**Backend**
- Node.js with Express
- TypeScript throughout
- Drizzle ORM for type-safe database operations
- JWT authentication with bcrypt password hashing
- RESTful API design

**AI Integration**
- OpenAI GPT-4o-mini for chat, charts, and collaboration
- Google Gemini for agent idea generation
- Function calling for intelligent tool use

**Database**
- PostgreSQL via Neon serverless
- WebSocket connection for serverless compatibility
- Automated schema migrations

## Design System

AGENT-TRIX features a modern, high-tech aesthetic:

- **Deep Blue Primary** (#1E40AF) - Professional and trustworthy
- **Electric Cyan Accent** (#22D3EE) - Innovative and futuristic
- **Soft Gray Backgrounds** - Clean, minimal interface
- **Charcoal Text** - Excellent readability

Special effects include:
- WCAG AA compliant gradient text for headings
- Shadow glows and glass effects
- Professional animations (pulse, shimmer, scan)
- Enhanced focus states for accessibility

## Getting Started

### Prerequisites

- Node.js 18+ installed
- PostgreSQL database (or Neon account)
- OpenAI API key
- Google Gemini API key

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/agent-trix.git
cd agent-trix
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:

Create a `.env` file in the root directory:
```env
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_secure_random_secret
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
NODE_ENV=development
```

4. Run database migrations:
```bash
npm run db:push
```

5. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5000`

### Production Build

```bash
npm run build
npm start
```

## Project Structure

```
agent-trix/
├── client/              # React frontend
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page components
│   │   ├── lib/         # Utilities and helpers
│   │   └── index.css    # Global styles and design system
├── server/              # Express backend
│   ├── routes.ts        # API route handlers
│   ├── index.ts         # Server entry point
│   └── db.ts            # Database configuration
├── shared/              # Shared types and schemas
│   └── schema.ts        # Drizzle database schema
└── migrations/          # Database migrations
```

## Key Features Explained

### Agent Builder
Users can describe what kind of AI agent they want, and the platform generates:
- Detailed agent concepts with reasoning patterns
- Execution steps for task completion
- Simulations of agent behavior

### Chat Interface
Deploy agents as interactive chatbots that can:
- Answer questions in real-time
- Generate visualizations when discussing data
- Maintain conversation context across sessions

### Multi-Agent Collaboration
Create teams of specialized agents:
- Define a complex task or problem
- Agents dialogue with each other to find solutions
- View the entire conversation flow in an interactive timeline

### PDF Reports
Export your work professionally:
- Complete chat transcripts with timestamps
- Agent collaboration dialogues with participant details
- All charts and visualizations included

## Security Features

- JWT-based authentication
- Bcrypt password hashing (10 salt rounds)
- Ownership verification on all resources (BOLA protection)
- Environment-based secret management
- Protected API endpoints with middleware

## API Documentation

### Authentication
- `POST /api/signup` - Create new user account
- `POST /api/login` - Authenticate and receive JWT token

### Agents
- `GET /api/agents` - List all agent ideas
- `POST /api/agents/generate` - Generate new agent idea
- `POST /api/agents/:id/improve` - Improve agent summary
- `POST /api/agents/:id/simulate` - Simulate agent execution

### Agent Instances
- `GET /api/agent-instances` - List deployed agents
- `POST /api/agent-instances` - Deploy a new agent

### Chat
- `GET /api/chat-sessions` - List chat sessions
- `POST /api/chat-sessions` - Create new chat session
- `POST /api/chat-sessions/:id/messages` - Send message to agent

### Collaborations
- `GET /api/collaborations` - List collaborations
- `POST /api/collaborations` - Create new collaboration
- `POST /api/collaborations/:id/turn` - Execute next collaboration turn

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License.

## Acknowledgments

Built with modern web technologies and powered by:
- OpenAI GPT-4o-mini
- Google Gemini AI
- Neon Database
- shadcn/ui component library

---

**AGENT-TRIX** - Empowering the future of autonomous AI development.
