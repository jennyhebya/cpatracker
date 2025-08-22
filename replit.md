# Overview

This is a real-time affiliate marketing conversion tracking dashboard built with React frontend and Node.js/Express backend. The application tracks affiliate marketing conversions through postback URLs and displays analytics in a clean, modern dashboard with live updates via WebSocket connections.

The system processes conversion data from various affiliate networks (ClickBank, MaxBounty, PeerFly, etc.) and provides detailed metrics including total conversions, payouts, average earnings, and geographic/device breakdowns.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for development/bundling
- **UI Library**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design system variables
- **State Management**: TanStack Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Real-time Updates**: Native WebSocket connection for live conversion updates

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful endpoints with WebSocket support for real-time features
- **Data Storage**: In-memory storage implementation with interface for future database integration
- **Validation**: Zod schemas for request/response validation
- **Development**: Hot module replacement via Vite integration

## Database Design
- **ORM**: Drizzle ORM configured for PostgreSQL
- **Schema**: Two main tables:
  - `users`: Basic user authentication (id, username, password)
  - `conversions`: Conversion tracking (id, userId, country, network, device, payout, timestamp)
- **Migration**: Drizzle Kit for schema migrations and database management

## Authentication & Security
- **Storage**: Session-based authentication using connect-pg-simple for PostgreSQL session store
- **Validation**: Server-side input validation with Zod schemas
- **API Security**: CORS configuration and request sanitization

## Real-time Features
- **WebSocket Server**: Native WebSocket implementation for live conversion updates
- **Event Broadcasting**: New conversions automatically pushed to all connected clients
- **Fallback Polling**: 30-second API polling as backup for WebSocket failures
- **Automatic Reconnection**: Client-side WebSocket reconnection with 5-second intervals

## Data Processing
- **Postback Handling**: Dedicated endpoint `/api/postback` for affiliate network callbacks
- **Analytics Engine**: Real-time calculation of conversion metrics and statistics
- **Filtering System**: Multi-dimensional filtering by country, device, network
- **Performance Tracking**: Hourly, daily, and weekly conversion aggregations

# External Dependencies

## Core Dependencies
- **@neondatabase/serverless**: Neon PostgreSQL serverless driver for database connectivity
- **drizzle-orm**: TypeScript ORM for database operations and schema management
- **drizzle-kit**: Database migration and introspection tools

## UI Framework
- **@radix-ui/***: Comprehensive set of accessible UI primitives
- **@tanstack/react-query**: Server state management and caching
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Modern icon library

## Development Tools
- **vite**: Fast development server and build tool
- **typescript**: Type safety and development experience
- **wouter**: Minimalist routing library
- **@replit/vite-plugin-runtime-error-modal**: Development error handling

## Database Integration
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **ws**: WebSocket server implementation
- **zod**: Runtime type validation and schema definition

The application uses a monorepo structure with shared schemas and types, making it easy to maintain consistency between frontend and backend while supporting real-time features essential for conversion tracking.