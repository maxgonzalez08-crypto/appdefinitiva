# Overview

FinanQuest is a gamified financial education web application built with Vite (frontend) and Express.js (backend). The application provides interactive financial learning through quizzes, challenges, expense tracking, and an AI assistant. Users can join classes, compete on leaderboards, earn XP, and receive personalized financial advice. The platform supports multiple languages (English, Spanish, Catalan) and includes comprehensive user management and progress tracking.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: Vite-powered vanilla JavaScript application with hot module reloading
- **Build Tool**: Vite configured to serve frontend on port 3000 with proxy to backend on port 5000
- **Module System**: ES6 modules with separate files for different concerns (supabase.js, translations.js, script.js)
- **UI Components**: Modal-based interface with responsive design, Font Awesome icons, and Chart.js for data visualization
- **Language System**: Multi-language support with dynamic translation system supporting English, Spanish, and Catalan

## Backend Architecture
- **Framework**: Express.js server running on port 5000
- **API Design**: RESTful endpoints with `/api/` prefix for all backend services
- **CORS Configuration**: Configured to accept requests from multiple origins including Replit domains and mobile environments
- **Error Handling**: Centralized error handling with retry mechanisms for external API calls
- **Proxy Setup**: Vite configured to proxy `/api/` requests from port 3000 to backend on port 5000

## Data Storage Solutions
- **Primary Database**: Supabase (PostgreSQL) for user data, classes, challenges, quizzes, and expense tracking
- **Local Storage**: Browser localStorage for user session data, group information, and application state
- **Real-time Updates**: Supabase real-time subscriptions for live class updates and leaderboard changes
- **Data Models**: Users, classes, challenges, quizzes, expenses, and user progress tracking

## Authentication and Authorization
- **Custom Authentication**: Username/password system implemented through Supabase
- **Session Management**: Local storage-based session handling
- **Role-based Access**: Teacher and student roles with different permissions for class management
- **Data Privacy**: User-specific data isolation with secure API endpoints

## AI Integration Architecture
- **AI Provider**: Groq SDK (replacing OpenAI) for language model interactions
- **Backend-only Processing**: All AI requests routed through backend to protect API keys
- **Personal Data Integration**: AI can access user expense data from Supabase for personalized recommendations
- **Request Logic**: Smart routing between general questions and personal data queries
- **Error Handling**: Comprehensive retry logic for rate limiting and service unavailability

# External Dependencies

## AI Services
- **Groq API**: Primary AI service for generating financial advice and answering user questions
- **API Key Management**: Server-side environment variable storage for secure key handling

## Database Services
- **Supabase**: PostgreSQL database with real-time capabilities
- **Supabase Auth**: User authentication and session management
- **Real-time Subscriptions**: Live updates for collaborative features

## Frontend Libraries
- **Chart.js**: Data visualization for expense and income charts
- **Font Awesome**: Icon library for UI elements
- **Vite**: Build tool and development server with hot module reloading

## Backend Dependencies
- **Express.js**: Web application framework
- **CORS**: Cross-origin resource sharing middleware
- **Groq SDK**: AI service integration
- **@supabase/supabase-js**: Database client library

## Development and Deployment
- **Replit**: Primary development and hosting environment
- **Environment Variables**: Secure storage of API keys and database credentials
- **Multi-port Architecture**: Frontend (3000) and backend (5000) separation with proxy configuration