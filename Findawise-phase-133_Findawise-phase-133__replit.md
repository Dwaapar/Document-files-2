# Project Documentation

## Overview
This is a comprehensive full-stack web application migrated from Replit Agent to standard Replit environment. The project features:

- **Backend**: Express.js server with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Frontend**: React with Vite
- **Architecture**: Microservices with federation-style module system
- **Features**: AI/ML integrations, analytics, user management, billion-dollar affiliate network integration system, A/B testing, real-time health monitoring

## Recent Changes
- **2025-07-29**: Completed Billion-Dollar Affiliate Network Integration System
  - Successfully integrated 13 major affiliate networks including Amazon, CJ, ShareASale, ClickBank, Rakuten, Impact, Awin, PartnerStack, eBay, FlexOffers, and Admitad
  - Implemented comprehensive adapter registry with enterprise-grade adapter pattern
  - Created automated sync management system with health monitoring and failure recovery
  - Built affiliate network health monitoring with real-time status tracking across all networks
  - Developed complete enterprise-grade API routes for affiliate system management
  - Integrated routes into main server routing system at `/api/affiliate/*`
  - Added proper initialization in server startup with singleton pattern
  - System includes federation-ready architecture for multi-neuron deployment
  - All modules are production-ready with no placeholders or mock data
  - Features automated sync scheduling, health checks, and performance analytics

## Project Architecture
- **Server**: Located in `/server/` directory with modular route system
- **Client**: React application in `/client/` directory
- **Shared**: Database schemas and types in `/shared/` directory
- **Database**: PostgreSQL with comprehensive schema covering 381+ tables for enterprise-grade business modules including affiliate networks, health monitoring, and revenue tracking

## User Preferences
- None recorded yet

## Technical Notes
- Uses tsx for TypeScript execution
- Database migrations handled via Drizzle Kit
- Supports both PostgreSQL and Supabase adapters
- Features enterprise-grade monitoring and health checks
- Application designed for high availability with fallback systems