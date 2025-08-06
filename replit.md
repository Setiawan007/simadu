# Overview

SIMADU (Sistema Mama Cerdas) is a full-stack community platform designed for Indonesian mothers to share parenting experiences, articles, and media content. The application features a modern React frontend with a Node.js/Express backend, utilizing PostgreSQL with Drizzle ORM for data management. The platform supports user authentication via Replit's OAuth system, article publishing, media gallery, commenting system, and WhatsApp integration for community building.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Radix UI components with shadcn/ui design system
- **Styling**: Tailwind CSS with CSS variables for theming and dark mode support
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation schemas

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Authentication**: Replit OAuth integration with Passport.js strategy
- **Session Management**: Express sessions with PostgreSQL storage using connect-pg-simple
- **File Uploads**: Multer middleware for handling media uploads with file type and size validation
- **API Design**: RESTful endpoints with JSON responses and proper error handling

## Database Design
- **Database**: PostgreSQL with Neon serverless connection
- **ORM**: Drizzle ORM with schema-first approach
- **Tables**: 
  - Users (with admin role support)
  - Articles (with publishing, likes, views tracking)
  - Comments (with moderation support)
  - Media (gallery with categorization)
  - Sessions (for authentication persistence)
- **Relationships**: Proper foreign key relationships between users, articles, comments, and media

## Authentication & Authorization
- **Provider**: Replit OpenID Connect (OIDC) integration
- **Strategy**: Passport.js with custom Replit strategy
- **Session Storage**: PostgreSQL-backed sessions with 7-day TTL
- **Role-based Access**: Admin users have additional privileges for content moderation
- **Security**: HTTPS-only cookies, CSRF protection, and secure session configuration

## Content Management
- **Article System**: Rich text content with image support, categorization, and draft/publish workflow
- **Media Gallery**: Image and video uploads with privacy controls (public/members only)
- **Comment System**: Threaded comments with moderation capabilities
- **Like System**: User engagement tracking for articles and media

# External Dependencies

## Core Infrastructure
- **Neon Database**: Serverless PostgreSQL hosting with WebSocket support
- **Replit Authentication**: OAuth 2.0 / OpenID Connect provider for user authentication
- **File Storage**: Local file system storage for uploaded media (uploads directory)

## Development Tools
- **Vite**: Frontend build tool and development server
- **Replit Plugins**: Cartographer for development navigation and runtime error overlay
- **TypeScript**: Type safety across frontend, backend, and shared schemas

## UI & Styling
- **Radix UI**: Unstyled, accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework with PostCSS processing
- **Lucide Icons**: SVG icon library for consistent iconography

## Form & Data Validation
- **Zod**: Schema validation for both frontend forms and backend API endpoints
- **React Hook Form**: Form state management with resolver integration
- **TanStack Query**: Server state synchronization and caching

## Date & Internationalization
- **date-fns**: Date formatting and manipulation with Indonesian locale support
- **Internationalization**: Indonesian language support throughout the UI

## Session & Storage
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **Memoizee**: Function memoization for performance optimization
- **WebSocket**: Real-time capabilities through Neon's WebSocket support