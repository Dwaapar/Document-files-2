# Project Documentation

## Overview
This is a comprehensive full-stack web application migrated from Replit Agent to standard Replit environment. The project features:

- **Backend**: Express.js server with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Frontend**: React with Vite
- **Architecture**: Microservices with federation-style module system
- **Features**: AI/ML integrations, analytics, user management, affiliate systems, A/B testing

## Recent Changes
- **2025-07-28**: Successfully migrated project from Replit Agent to Replit
  - Created PostgreSQL database and configured environment variables
  - Ran database migrations using Drizzle Kit
  - Fixed import paths and dependencies
  - Server now running on port 5000 with some fallback systems active
  - Application operates in emergency/fallback mode for some features while database is being optimized

## Project Architecture
- **Server**: Located in `/server/` directory with modular route system
- **Client**: React application in `/client/` directory
- **Shared**: Database schemas and types in `/shared/` directory
- **Database**: PostgreSQL with comprehensive schema covering 300+ tables for various business modules

## User Preferences
- None recorded yet

## Technical Notes
- Uses tsx for TypeScript execution
- Database migrations handled via Drizzle Kit
- Supports both PostgreSQL and Supabase adapters
- Features enterprise-grade monitoring and health checks
- Application designed for high availability with fallback systems