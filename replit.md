# AGENT-TRIX - AI Agent Development Platform

## Overview

AGENT-TRIX is a modern web application for designing, simulating, and evolving autonomous AI agents. The platform provides an intuitive interface for users to create intelligent agents that can plan, reason, and execute real tasks. Built with a futuristic aesthetic featuring gentle multi-color gradients, the application combines a React-based frontend with an Express backend, PostgreSQL database, and OpenAI integration for AI-powered features.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes

**Latest Updates (November 2025):**

**Modern High-Tech Design System (Current):**
- ✅ **Color scheme finalized:** Deep Blue (#1E40AF), Electric Cyan (#22D3EE), Soft Gray backgrounds, Charcoal text
- ✅ **Comprehensive design guidelines:** 850+ line design system covering colors, typography, layouts, components, animations
- ✅ **HSL color system:** All colors converted to HSL format for proper light/dark mode support
- ✅ **New utility classes:** Text gradients, shadow glows, glass effects, pulse animations, shimmer loading, scan effects
- ✅ **Enhanced gradients:** Primary (Blue→Cyan), Multi-color (Blue→Cyan→Lime), subtle glows for highlights
- ✅ **Professional aesthetic:** Clean, minimal, high-contrast interface for AI development platform
- ✅ **Accessibility-first:** WCAG AA compliance, keyboard navigation, semantic markup guidelines
- ✅ **Responsive design:** Mobile-first approach with detailed breakpoint specifications

**PDF & Report Generator Feature (Current):**
- ✅ **One-click PDF export:** Users can export chat conversations and multi-agent collaborations as professionally formatted PDF reports
- ✅ **Client-side generation:** Uses @react-pdf/renderer for browser-based PDF creation and download
- ✅ **Complete conversation history:** PDFs include all messages, user/agent names, timestamps, and conversation metadata
- ✅ **Chart visualization support:** Exported PDFs render all charts (bar, line, pie) created during conversations
- ✅ **Multi-agent dialogue reports:** Collaboration PDFs show task description, participating agents, turn-by-turn dialogue, and completion summary
- ✅ **Professional formatting:** Clean layout with headers, sections, participant lists, page numbers, and metadata
- ✅ **Error handling:** User-friendly toast notifications for successful exports and failures
- ✅ **Data contract documented:** Agent name resolution uses participant.agent.id matching message.fromAgentId
- ✅ **End-to-end tested:** Verified PDF exports for both chat sessions with charts and multi-agent collaborations

**Multi-Agent Collaboration Feature:**
- ✅ **Agent-to-agent dialogue system:** Multiple AI agents can now work together to solve complex problems through structured conversations
- ✅ **Collaboration schema:** Created collaborations, collaboration_participants, and collaboration_messages tables with proper foreign keys
- ✅ **Turn-based orchestration:** Agents take turns speaking, building on previous messages in the conversation
- ✅ **Flowchart visualization:** Interactive timeline shows agent dialogue progress with turn indicators
- ✅ **Full UI implementation:** Collaboration list, creation dialog, detail view with real-time updates
- ✅ **Security & ownership:** BOLA protection ensures users can only access their own collaborations
- ✅ **Cache management:** Proper query invalidation keeps list and detail views in sync
- ✅ **Error handling:** User-friendly feedback when AI responses fail
- ✅ **End-to-end tested:** Verified Planner + Executor agent collaboration with successful multi-turn dialogue

**Chart Visualization Feature:**
- ✅ **Switched to OpenAI GPT-4o-mini:** Migrated from Gemini to OpenAI for more reliable AI responses
- ✅ **Interactive chart generation:** Agents can now create bar, line, and pie charts to visualize data
- ✅ **OpenAI function calling:** Implemented create_chart tool for intelligent data visualization
- ✅ **ChartRenderer component:** Built with recharts library, supports multiple chart types
- ✅ **Seamless UI integration:** Charts display alongside text messages in chat interface
- ✅ **Schema update:** Added chartData JSONB field to chatMessages table for persistent storage
- ✅ **End-to-end tested:** Verified bar and pie chart generation with real data queries

**Dynamic Agent Creation System:**
- ✅ Implemented dynamic agent deployment: Users can convert AI-generated agent ideas into functional, interactive agents
- ✅ Built complete chat infrastructure: Agent instances, chat sessions, and message history
- ✅ Created ChatInterface component: Real-time messaging UI with conversation history
- ✅ Added agent-chat page: Full chat experience with session management and agent selection
- ✅ Fixed critical security vulnerability: Added ownership verification to prevent broken object-level authorization (BOLA) on chat sessions
- ✅ Fixed usability bug: New chat sessions now auto-activate after creation

**Previous Updates:**
- ✅ Fixed critical security issue: JWT_SECRET now required via environment variable (no hardcoded fallback)
- ✅ Fixed authentication bug: Frontend now sends Authorization Bearer token with all API requests
- ✅ Protected all AI endpoints with authentication middleware
- ✅ Added builder page authentication guard (redirects to /auth when not logged in)
- ✅ Implemented 401 error handling (clears invalid tokens and redirects to /auth)
- ✅ Configured dotenv to load environment variables before server initialization
- ✅ Generated secure random JWT secret in .env file
- ✅ Verified end-to-end authentication flow with comprehensive testing

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for client-side routing
- TanStack Query (React Query) for server state management and data fetching
- Tailwind CSS for styling with custom design system

**Design System:**
- shadcn/ui component library (New York style variant) with Radix UI primitives
- Custom gradient theme: soft teals, violets, corals, and blues
- Responsive, accessibility-first design approach
- CSS custom properties for theming with light/dark mode support
- Component path aliases configured via TypeScript for clean imports (@/, @/components, @/lib, etc.)

**Key Features:**
- Landing page showcasing AI agent concepts, features, and testimonials
- Interactive builder interface for creating and simulating AI agents
- **Dynamic agent deployment:** Convert agent ideas into functional, interactive agents
- **Agent chat interface:** Real-time messaging with deployed agents
- **Interactive chart visualization:** Agents can generate bar, line, and pie charts to explain data
- **Multi-agent collaborations:** Create teams of agents that work together to solve complex problems
- **PDF report generator:** Export chat conversations and collaboration dialogues as formatted PDF documents with charts and agent details
- **Session management:** Multiple conversations per agent with persistent history
- Authentication forms for user signup and login
- Theme toggle for light/dark mode switching
- Reusable UI components following a futuristic, calm aesthetic

### Backend Architecture

**Technology Stack:**
- Node.js with Express framework
- TypeScript for type safety across the entire backend
- ESM (ES Modules) throughout the codebase
- Drizzle ORM for database operations
- dotenv for environment variable management

**API Design:**
- RESTful API endpoints organized in `/api/*` routes
- JWT-based authentication with bcrypt password hashing
- Middleware for authentication (required and optional)
- Structured route handlers in `server/routes.ts`

**Authentication Flow:**
- JWT tokens stored in localStorage on client side
- Bearer token authentication via Authorization headers
- 7-day token expiration
- Password hashing with bcrypt (10 salt rounds)
- Separate signup and login endpoints

**AI Integration:**
- **OpenAI GPT-4o-mini** as primary AI provider for chat responses with function calling support
- **Google Gemini AI** (gemini-pro model) for agent generation (idea creation, summary improvement, simulation)
- Main AI operations (all protected with authentication):
  1. Generate agent ideas from prompts (reasoning + execution steps)
  2. Improve agent summaries
  3. Simulate agent steps
  4. **Interactive chat responses:** Context-aware conversations with deployed agents
  5. **Chart generation via function calling:** AI can create bar, line, and pie charts when users ask about data, trends, or statistics
  6. **Multi-agent orchestration:** Agents dialogue with each other to solve complex tasks collaboratively
- OpenAI function calling with create_chart tool for intelligent data visualization
- Turn-based conversation system where agents build on each other's responses
- All AI endpoints require valid JWT authentication token
- Graceful fallback to mock/error responses when AI APIs unavailable
- Returns 401 Unauthorized for unauthenticated requests

### Data Storage

**Database:**
- PostgreSQL via Neon serverless driver
- WebSocket connection for serverless compatibility
- Drizzle ORM for type-safe database queries
- Schema-first approach with migrations in `/migrations`

**Schema Design:**

1. **Users Table:**
   - Auto-incrementing integer ID
   - Name, email (unique), hashed password
   - Created timestamp

2. **Agent Ideas Table:**
   - Auto-incrementing integer ID
   - Title, summary, tags (array)
   - Reasoning and steps (JSONB for flexible structure)
   - AI-generated flag
   - Optional author reference to users
   - Created timestamp

3. **Projects Table:**
   - Auto-incrementing integer ID
   - User reference
   - Title, description
   - Agent configuration (JSONB)
   - Created timestamp

4. **Agent Instances Table (NEW):**
   - Auto-incrementing integer ID
   - User reference (owner)
   - Optional agent idea reference
   - Name, type, system prompt
   - Configuration (JSONB)
   - Active status flag
   - Created timestamp

5. **Chat Sessions Table (NEW):**
   - Auto-incrementing integer ID
   - Agent instance reference (with ownership verification)
   - User reference
   - Session title
   - Created and updated timestamps

6. **Chat Messages Table:**
   - Auto-incrementing integer ID
   - Session reference
   - Role (user or assistant)
   - Message content
   - Chart data (JSONB for visualization data: chartType, title, data points, axis labels)
   - Created timestamp

7. **Collaborations Table:**
   - Auto-incrementing integer ID
   - User reference (owner)
   - Title (optional, defaults to truncated task)
   - Task description (problem for agents to solve)
   - Status (active or completed)
   - Maximum turns (default 10)
   - Current turn counter
   - Created and updated timestamps

8. **Collaboration Participants Table:**
   - Auto-incrementing integer ID
   - Collaboration reference
   - Agent instance reference
   - Role (from agent type)
   - Turn order (determines speaking order)

9. **Collaboration Messages Table:**
   - Auto-incrementing integer ID
   - Collaboration reference
   - From agent ID (which agent sent the message)
   - Message content
   - Turn number (which turn this message was sent on)
   - Created timestamp

10. **Testimonials Table:**
   - Auto-incrementing integer ID
   - Name, role, message
   - Created timestamp

**Database Seeding:**
- Automated seeding on startup with example testimonials and agent ideas
- Idempotent seed logic (checks for existing data)

### External Dependencies

**Third-Party Services:**
- **Google Gemini API:** Primary AI provider for agent generation and interactive chat (gemini-pro model)
- **OpenAI API:** Alternative AI provider (GPT-4) for agent generation, summary improvement, and simulation
- **Neon Database:** Serverless PostgreSQL hosting with WebSocket support

**Key NPM Packages:**
- **UI Components:** @radix-ui/* (18+ primitives for accessible components)
- **Forms:** react-hook-form with @hookform/resolvers and zod validation
- **Styling:** tailwindcss, class-variance-authority, clsx, tailwind-merge
- **State Management:** @tanstack/react-query
- **Authentication:** jsonwebtoken, bcrypt
- **Database:** drizzle-orm, @neondatabase/serverless
- **AI Integration:** @google/generative-ai, openai
- **PDF Generation:** @react-pdf/renderer (client-side PDF creation)
- **Data Visualization:** recharts (charts in both UI and PDF exports)
- **Development:** tsx (TypeScript execution), esbuild (production builds)

**Environment Variables Required:**
- `DATABASE_URL` - PostgreSQL connection string (required, auto-configured)
- `JWT_SECRET` - Secret key for JWT signing (required, auto-generated in .env)
- `GEMINI_API_KEY` - Google Gemini API key (optional, falls back to error messages)
- `OPENAI_API_KEY` - OpenAI API key (optional, falls back to mocks)
- `NODE_ENV` - Environment mode (development/production)

**Security Configuration:**
- JWT authentication enforced - server fails at startup if JWT_SECRET not set
- Environment variables loaded via dotenv from .env file
- Authorization tokens sent with all API requests via Bearer header
- Passwords hashed using bcrypt (10 salt rounds)
- 7-day token expiration
- **Broken object-level authorization (BOLA) protection:** Chat session creation verifies agent instance ownership
- All agent and chat endpoints protected with authentication middleware

**Build and Deployment:**
- Vite builds client to `dist/public`
- esbuild bundles server to `dist/index.js`
- Separate development and production scripts
- Static file serving in production mode