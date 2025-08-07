# Overview

This is a professional barber shop website for Andrey Masterov, built as a modern full-stack web application. The site showcases a premium men's barbershop with services including haircuts, massages, facial treatments, beard care, and manicures. The application features a responsive single-page layout with smooth scrolling navigation, service booking functionality, and a professional gallery showcasing the barber's work and salon atmosphere.

# User Preferences

Preferred communication style: Simple, everyday language.
Color scheme: Navy blue instead of gold/yellow accents (updated January 2025).

# System Architecture

## Frontend Architecture
- **React with TypeScript**: Modern component-based architecture using React 18 with TypeScript for type safety
- **Vite Build System**: Fast development and build tooling with hot module replacement
- **Wouter Routing**: Lightweight client-side routing library for navigation
- **Tailwind CSS**: Utility-first CSS framework for styling with custom design tokens
- **shadcn/ui Components**: Pre-built accessible UI components with Radix UI primitives
- **TanStack React Query**: Server state management for API calls and caching
- **Single Page Application**: Landing page design with smooth scrolling sections (hero, about, services, gallery, booking, contact)

## Backend Architecture  
- **Express.js Server**: RESTful API server handling booking requests
- **TypeScript**: Full-stack type safety with shared schema definitions
- **Memory Storage**: In-memory data storage for bookings and users (development/demo setup)
- **Middleware Stack**: Request logging, JSON parsing, CORS handling, and error management
- **API Routes**: RESTful endpoints for booking creation and retrieval

## Database Schema
The application uses Drizzle ORM with PostgreSQL schema definitions:
- **Users Table**: Authentication system with username/password (prepared for future use)
- **Bookings Table**: Customer booking information including name, phone, service type, date, and optional comments
- **Schema Validation**: Zod integration for runtime type validation and API request/response validation

## Component Architecture
- **Atomic Design**: Reusable UI components in `/components/ui/` directory
- **Feature Components**: Business logic components for each section (hero, about, services, gallery, etc.)
- **Custom Hooks**: Scroll animations, mobile detection, toast notifications, and form handling
- **Responsive Design**: Mobile-first approach with adaptive layouts

## Animation and UX Features
- **Scroll Reveal Animations**: Custom intersection observer hook for progressive content reveal
- **Parallax Effects**: Subtle background image parallax on hero section
- **Smooth Navigation**: Programmatic smooth scrolling between sections
- **Loading States**: Proper loading and error handling for form submissions

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Router (Wouter)
- **Build Tools**: Vite, TypeScript, ESBuild for production builds
- **Styling**: Tailwind CSS, PostCSS, Autoprefixer

## UI and Component Libraries
- **Radix UI**: Comprehensive set of accessible, unstyled UI primitives
- **Lucide React**: Modern icon library for consistent iconography
- **Class Variance Authority**: Type-safe variant styling system
- **Embla Carousel**: Touch-friendly carousel component

## Backend and Database
- **Express.js**: Web application framework for Node.js
- **Drizzle ORM**: Type-safe SQL ORM with PostgreSQL dialect
- **Neon Database**: Serverless PostgreSQL database provider (@neondatabase/serverless)
- **Connect PG Simple**: PostgreSQL session store for Express sessions

## Development and Tooling
- **Replit Integration**: Development environment plugins and runtime error handling
- **Font Awesome**: Icon library via CDN
- **Google Fonts**: Inter font family for typography
- **Zod**: Schema validation library for runtime type checking

## State Management and Data Fetching
- **TanStack React Query**: Server state management, caching, and synchronization
- **React Hook Form**: Form state management with validation
- **Hookform Resolvers**: Integration between React Hook Form and Zod validation

The application is designed to be deployment-ready on Replit with environment variables for database connection and can be easily scaled to include authentication, payment processing, and advanced booking management features.