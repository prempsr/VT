# Overview

Vidhyarthi Tantra is an AI-powered smart classroom management system built as a full-stack web application. The system provides role-based dashboards for students, teachers, parents, and administrators, featuring attendance tracking, marks management, assignments, real-time chat, and analytics. The application emphasizes a futuristic dark theme with glassmorphism design elements and neon accent colors.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side is built with React 18 using Vite as the build tool. The application uses TypeScript for type safety and follows a component-based architecture with the following key decisions:

- **Routing**: Wouter for lightweight client-side routing with role-based route protection
- **State Management**: TanStack Query for server state management and React Hook Form for form state
- **UI Framework**: Radix UI primitives with shadcn/ui components for accessibility and consistency
- **Styling**: Tailwind CSS with custom CSS variables for the dark futuristic theme
- **Animations**: Framer Motion for smooth transitions and glassmorphism effects
- **Authentication**: JWT token-based authentication with localStorage persistence

The frontend follows a modular structure with separate directories for components, pages, hooks, and utilities. Custom UI components like GlassCard and NeonButton implement the application's distinctive visual design.

## Backend Architecture
The server is built with Express.js and follows a RESTful API pattern:

- **Framework**: Express.js with TypeScript for type safety
- **Development**: Uses tsx for hot reloading during development
- **File Uploads**: Multer middleware for handling file attachments
- **Authentication**: JWT tokens with bcrypt for password hashing
- **API Structure**: Modular route handlers with middleware for authentication
- **Error Handling**: Centralized error handling with proper HTTP status codes

The backend implements role-based access control and provides endpoints for user management, attendance tracking, marks management, assignments, and real-time chat functionality.

## Data Layer
The application uses Drizzle ORM for database operations with PostgreSQL:

- **ORM**: Drizzle ORM for type-safe database queries and schema management
- **Database**: PostgreSQL with connection via environment variables
- **Schema**: Centralized schema definitions in the shared directory for type consistency
- **Migrations**: Drizzle Kit for database migrations and schema synchronization
- **Storage Layer**: Abstracted storage interface for data operations across different entities

The database schema includes tables for users, attendance, marks, assignments, chat messages, and timetables with proper relationships and constraints.

# External Dependencies

## Database
- **PostgreSQL**: Primary database for persistent data storage
- **Neon Database**: Serverless PostgreSQL provider via @neondatabase/serverless
- **Drizzle ORM**: Type-safe database toolkit for schema management and queries

## Authentication & Security
- **bcryptjs**: Password hashing and verification
- **jsonwebtoken**: JWT token generation and verification for session management

## UI & Styling
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Radix UI**: Comprehensive component primitives for accessibility
- **Framer Motion**: Animation library for smooth transitions and effects
- **Lucide React**: Icon library for consistent iconography

## Development Tools
- **Vite**: Fast build tool and development server
- **TypeScript**: Type safety across the entire application
- **ESBuild**: Fast JavaScript bundler for production builds
- **Replit Integration**: Development environment plugins for Replit platform

## Forms & Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: Schema validation for type-safe form handling and API validation
- **@hookform/resolvers**: Integration between React Hook Form and Zod

## Data Fetching & State
- **TanStack Query**: Server state management with caching and synchronization
- **Axios**: HTTP client for API requests (implied from project description)

The application is designed to be deployed on Replit with environment-based configuration for database connections and JWT secrets.