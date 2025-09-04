# Real Estate Management Platform

## Overview
This is a modern full-stack web application built with React, Express, and PostgreSQL. The application uses a clean architecture with TypeScript throughout, shadcn/ui components for the frontend, and Drizzle ORM for database operations. The codebase appears to be set up for a real estate or property management system based on the Japanese UI content visible in the home page.

## User Preferences
Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Build Tool**: Vite for development and production builds
- **UI Components**: Radix UI primitives with shadcn/ui styling system

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Runtime**: Node.js with ESM modules
- **Database**: PostgreSQL with Drizzle ORM
- **Session Management**: Built-in session handling with connect-pg-simple
- **Development**: tsx for TypeScript execution in development

### Data Storage
- **Primary Database**: PostgreSQL (configured for Neon Database)
- **ORM**: Drizzle ORM with Zod schema validation
- **Migrations**: Drizzle Kit for database migrations
- **Connection**: @neondatabase/serverless for database connectivity

## Key Components

### Database Schema
- **Users Table**: Basic user authentication with username/password
- **Schema Location**: `shared/schema.ts` - centralized schema definitions
- **Validation**: Zod schemas for runtime type checking and validation

### Frontend Structure
- **Component Library**: Complete shadcn/ui implementation with 30+ components
- **Pages**: Home page and 404 error handling
- **Hooks**: Custom hooks for mobile detection and toast notifications
- **Utils**: Tailwind class merging utilities

### Backend Structure
- **Route Registration**: Centralized route management in `server/routes.ts`
- **Storage Interface**: Abstracted storage layer with memory and database implementations
- **Error Handling**: Global error middleware for API routes
- **Logging**: Custom request logging for API endpoints

## Data Flow

### Client-Server Communication
1. **API Requests**: Custom fetch wrapper with error handling and credentials
2. **Query Management**: TanStack Query for caching and synchronization
3. **Error Handling**: Centralized error responses with proper HTTP status codes
4. **Session Management**: Cookie-based sessions with PostgreSQL storage

### Database Operations
1. **Schema Definition**: Shared TypeScript types between client and server
2. **Query Building**: Drizzle ORM for type-safe database queries
3. **Migrations**: Automated schema migrations with Drizzle Kit
4. **Validation**: Runtime validation using Zod schemas

## External Dependencies

### Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Hook Form
- **Routing**: Wouter for lightweight routing
- **State Management**: TanStack Query for server state
- **Styling**: Tailwind CSS, Radix UI components

### Backend Dependencies
- **Database**: Drizzle ORM, Neon Database serverless driver
- **Validation**: Zod for schema validation
- **Development Tools**: tsx, esbuild for TypeScript compilation

### UI/UX Dependencies
- **Component System**: Radix UI primitives, Lucide React icons
- **Form Handling**: React Hook Form with Zod resolvers
- **Utility Libraries**: class-variance-authority, clsx, date-fns

## Deployment Strategy

### Build Process
1. **Frontend Build**: Vite builds React app to `dist/public`
2. **Backend Build**: esbuild compiles TypeScript server to `dist`
3. **Production**: Single Node.js process serving both static files and API

### Environment Configuration
- **Database**: PostgreSQL connection via DATABASE_URL environment variable
- **Sessions**: PostgreSQL-backed session store for scalability
- **Development**: Hot reload with Vite dev server and tsx

### Deployment Options
- **Development**: `npm run dev` - concurrent frontend and backend development
- **Production**: `npm run build && npm start` - optimized production build
- **Database**: `npm run db:push` - schema deployment to PostgreSQL

The application follows modern full-stack patterns with strong typing, component reusability, and scalable architecture suitable for real estate management or similar business applications.