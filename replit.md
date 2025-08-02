# Saleti E-commerce Platform

## Overview

Saleti is a full-stack e-commerce platform that allows users to create and manage their own online stores. The application is built using a modern stack with React TypeScript frontend, Express.js backend, and PostgreSQL database. The platform supports Arabic and English languages with RTL (right-to-left) text support for Arabic.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized builds
- **UI Library**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom brand colors and Arabic font support
- **State Management**: TanStack Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with JSON responses
- **Middleware**: Express middleware for logging, JSON parsing, and error handling
- **Development**: Hot reloading with Vite middleware integration

### Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Schema Management**: Drizzle Kit for migrations
- **In-Memory Storage**: Temporary MemStorage class for development/testing
- **Session Storage**: PostgreSQL-based sessions with connect-pg-simple

## Key Components

### Authentication & Authorization
- Store registration with email verification workflow
- Password-based authentication
- Form validation using Zod schemas
- Terms and conditions acceptance required

### User Interface Components
- Responsive design with mobile-first approach
- Internationalization (i18n) with Arabic and English support
- RTL layout support for Arabic language
- Component library based on shadcn/ui with custom Saleti branding
- Toast notifications for user feedback
- Form components with validation states

### Database Schema
- **Stores Table**: Core entity storing store information
  - ID (UUID primary key)
  - Store name, email, password
  - Phone number and category (optional)
  - Email verification status
  - Created timestamp

### API Endpoints
- `POST /api/stores/register` - Store registration
- `POST /api/stores/login` - Store authentication (partial implementation)
- Error handling with proper HTTP status codes
- Request/response logging middleware

## Data Flow

1. **Registration Flow**:
   - User fills registration form with store details
   - Client-side validation using Zod schemas
   - API request to create store account
   - Email verification workflow (planned)
   - Success feedback and redirect to dashboard

2. **Authentication Flow**:
   - Login form with email/password
   - Server-side validation and authentication
   - Session management (planned)
   - Dashboard access upon successful login

3. **Frontend State Management**:
   - TanStack Query for API data fetching and caching
   - React Hook Form for form state management
   - Context API for language/theme preferences
   - Local storage for language preference persistence

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL driver
- **drizzle-orm**: Type-safe ORM for PostgreSQL
- **@tanstack/react-query**: Server state management
- **@hookform/resolvers**: Form validation integration
- **zod**: Schema validation library

### UI Dependencies
- **@radix-ui/***: Unstyled, accessible UI primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant handling
- **lucide-react**: Icon library
- **wouter**: Lightweight routing library

### Development Dependencies
- **tsx**: TypeScript execution for Node.js
- **vite**: Build tool and development server
- **@replit/vite-plugin-***: Replit-specific development plugins

## Deployment Strategy

### Build Process
- **Frontend**: Vite builds React app to `dist/public`
- **Backend**: esbuild bundles Express server to `dist/index.js`
- **Database**: Drizzle generates migrations to `migrations/` directory

### Environment Configuration
- `NODE_ENV` for environment detection
- `DATABASE_URL` for PostgreSQL connection
- Development vs production builds with different optimizations

### Development Workflow
- Hot reloading for both frontend and backend
- Automatic TypeScript compilation
- Integrated development server with API proxy
- Database schema synchronization with `db:push` command

### Production Deployment
- Static file serving from Express server
- Bundled server application with external dependencies
- PostgreSQL database with proper connection pooling
- Environment variable configuration for database and other services

## Technical Decisions

### Database Choice
**Problem**: Need reliable, scalable data storage for store information
**Solution**: PostgreSQL with Drizzle ORM
**Rationale**: PostgreSQL provides ACID compliance and robust querying capabilities. Drizzle offers type safety and excellent developer experience.

### Frontend Framework
**Problem**: Need modern, performant UI with TypeScript support
**Solution**: React with Vite and shadcn/ui
**Rationale**: React ecosystem maturity, Vite's fast development experience, and shadcn/ui's accessibility-first approach.

### Internationalization Approach
**Problem**: Support Arabic and English with RTL layouts
**Solution**: Custom translation system with React Context
**Rationale**: Lightweight solution avoiding external i18n libraries while providing full RTL support and persistent language preferences.

### Form Validation Strategy
**Problem**: Need consistent validation across client and server
**Solution**: Zod schemas shared between frontend and backend
**Rationale**: Single source of truth for validation rules, type safety, and excellent error messaging.

## Recent Changes (July 26, 2025)

### Major Feature Implementations
✓ **Product Management System**: Created complete product management functionality with add, edit, delete capabilities
✓ **Order Management System**: Implemented comprehensive order tracking with status updates and filtering
✓ **Store Appearance Management**: Built full store customization interface with live preview
✓ **Store Preview Page**: Created customer-facing store preview with dynamic theming
✓ **Enhanced Dashboard**: Added quick action cards for easy navigation to new features
✓ **Updated Logo**: Replaced site logo with custom Saleti branding from provided image
✓ **Database Schema**: Extended to support products, orders, store customization, and appearance settings
✓ **API Endpoints**: Added full REST API support for products, orders, and store management
✓ **Sample Data**: Integrated realistic Arabic sample data for demonstration

### New Pages and Features
- `/add-product` - Product creation with image preview and category selection
- `/orders` - Order management with filtering, status updates, and customer details
- `/store-preview` - Customer-facing store view with custom theming
- `/store-management` - Store appearance customization with live preview
- Enhanced `/dashboard` with quick action navigation

### Technical Enhancements
- Multi-table in-memory storage system with relationships
- Form validation using Zod schemas for all new entities
- Responsive design optimized for Arabic RTL layouts
- Color theming system with preset options
- Image preview functionality for logos and covers
- Real-time preview updates during customization

### User Experience Improvements
- Bilingual interface support throughout all new features
- Intuitive navigation flow between management pages
- Quick action cards for immediate access to key functions
- Live preview system for store appearance changes
- Status-based filtering and search for order management
- Professional Arabic typography and layout optimization