# Findawise Empire - Central Config + Dynamic Page Generator

## Overview

The Central Config + Dynamic Page Generator is a framework-independent, modular system that serves as the core of the Findawise Empire. It dynamically generates web pages from a central configuration file, featuring emotion-based theming, interactive modules, and SEO optimization. Built with React and TypeScript, the system is designed to be easily exportable and reusable across different frameworks.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes

### January 18, 2025 - Blog Content Auto-Generation System
✓ Implemented BlogContentRenderer with markdown support and emotion-based styling
✓ Created BlogManager for content editing, generation, and export/import
✓ Built CLI content generation tool with comprehensive templates
✓ Added react-markdown with syntax highlighting and custom styling
✓ Integrated blog content into dynamic page generator
✓ Generated sample content for all pages (2000+ words each)
✓ Enhanced README with complete blog system documentation
✓ Added framework export/import capabilities and migration guides

### January 18, 2025 - README Documentation Enhancement
✓ Added comprehensive examples for adding new pages (3 methods)
✓ Created step-by-step guide for adding new emotions with code examples
✓ Documented complete process for adding new interactive modules
✓ Added system architecture diagram and component explanations
✓ Included troubleshooting section and file structure overview
✓ Added export/import instructions for framework portability
✓ Created tables for available modules and emotions with use cases

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for development and build processes
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management
- **Styling**: Tailwind CSS with custom emotion-based theming system
- **UI Components**: Radix UI primitives with custom shadcn/ui components

### Backend Architecture
- **Server**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Session Management**: Connect-pg-simple for session storage
- **Development**: Hot module replacement with Vite integration

### Key Components

#### 1. Configuration System
- **Central Config**: `pages.json` file containing all page definitions
- **Page Schema**: Structured configuration for each page including slug, title, description, niche, emotion, interactive modules, and content pointers
- **Type Safety**: TypeScript interfaces for configuration validation

#### 2. Dynamic Page Generator
- **Route Handler**: `[slug].tsx` dynamically renders pages based on configuration
- **Content Loading**: Dynamically loads markdown content from specified file paths
- **Meta Tags**: Automatically generates SEO-optimized meta tags and structured data
- **Theme Application**: Applies emotion-based styling based on page configuration

#### 3. Emotion-Based Theming
- **Five Emotions**: Trust (green), Excitement (yellow), Relief (purple), Confidence (red), Calm (blue)
- **CSS Variables**: Dynamic theming using CSS custom properties
- **Theme Mapping**: Centralized emotion-to-color mapping system
- **Responsive Design**: Mobile-first approach with consistent theming

#### 4. Interactive Modules
- **Pluggable Architecture**: Modular components that can be dynamically loaded
- **Module Types**: Quiz, Calculator, Comparison, Timer modules
- **Emotion Integration**: Modules adapt styling based on page emotion
- **Reusable Components**: Each module is self-contained and reusable

#### 5. Content Management
- **Markdown Support**: External markdown files for content injection
- **File Structure**: Organized content directory with topic-based files
- **Dynamic Loading**: Content loaded asynchronously based on configuration
- **SEO Optimization**: Structured content with proper heading hierarchy

## Data Flow

1. **Configuration Loading**: System loads `pages.json` on application start
2. **Route Resolution**: URL slug matches against configuration entries
3. **Page Generation**: Dynamic page component renders based on matched configuration
4. **Content Loading**: Markdown content loaded from specified file path
5. **Module Initialization**: Interactive module loaded and configured
6. **Theme Application**: Emotion-based styling applied to all components
7. **SEO Enhancement**: Meta tags and structured data injected into document head

## External Dependencies

### Production Dependencies
- **UI Framework**: React ecosystem (React, React DOM, React Router alternative)
- **State Management**: TanStack Query for efficient data fetching
- **Styling**: Tailwind CSS with PostCSS processing
- **UI Components**: Radix UI primitives for accessibility
- **Database**: Drizzle ORM with PostgreSQL driver (@neondatabase/serverless)
- **Utilities**: Class variance authority, clsx, date-fns

### Development Dependencies
- **Build Tools**: Vite, ESBuild, TypeScript
- **Development Experience**: Runtime error overlay, hot module replacement
- **Database Tools**: Drizzle Kit for migrations and schema management

## Deployment Strategy

### Build Process
1. **Client Build**: Vite compiles React application to static assets
2. **Server Build**: ESBuild bundles Express server for production
3. **Asset Optimization**: Automatic code splitting and asset optimization
4. **Type Checking**: TypeScript compilation and type checking

### Production Architecture
- **Static Assets**: Client-side assets served from `dist/public`
- **Server Process**: Node.js server handling API routes and SSR
- **Database**: PostgreSQL database with connection pooling
- **Environment**: Production-optimized build with proper error handling

### Configuration Management
- **Environment Variables**: Database URLs and sensitive configuration
- **Static Configuration**: Page configuration in JSON format
- **Content Files**: Markdown files for dynamic content loading
- **Asset Management**: Organized asset structure with proper routing

The system is designed to be easily deployable on platforms like Replit, Vercel, or traditional hosting providers, with automatic database provisioning and migration support through Drizzle ORM.