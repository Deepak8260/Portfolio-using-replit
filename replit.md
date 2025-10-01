# Data Science Portfolio Website

## Overview

This is a personal portfolio website built with Flask, designed to showcase a data scientist's work, skills, and projects. The application serves as a multi-page website with five main sections (Home, About, Skills, Projects, Contact) featuring smooth animations and interactive elements. It uses server-side rendering with Jinja2 templates and includes modern frontend animations powered by CSS keyframes and JavaScript Intersection Observer API.

**Last Updated**: October 1, 2025
**Status**: Fully functional development version with all core features implemented

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: HTML5, CSS3, JavaScript (Vanilla)
- **Template Engine**: Jinja2 for server-side rendering
- **Styling Approach**: Custom CSS with CSS variables for theming
- **UI Framework**: Custom-built responsive components without external UI libraries
- **Icons**: Font Awesome CDN for iconography

**Design Pattern**: Multi-page application with template inheritance
- Base template (`base.html`) provides consistent navigation, footer, and layout structure
- Individual page templates extend the base template for specific content sections
- Pages include: Home, About, Skills, Projects, and Contact

**Animation Strategy**: Intersection Observer API for scroll-triggered animations
- Elements are observed and animated when they enter the viewport
- Configurable delays via data attributes for staggered animations
- Improves performance by only animating visible elements

**Responsive Design**: Mobile-first approach with hamburger menu toggle for small screens

### Backend Architecture

**Framework**: Flask (Python micro-framework)
- **Routing Pattern**: Function-based views with route decorators
- **Template Rendering**: Server-side rendering using `render_template()`
- **Configuration**: Environment variable-based secret key management

**API Endpoints**:
- GET routes for serving HTML pages: `/`, `/about`, `/skills`, `/projects`, `/contact`
- POST endpoint for form submission: `/submit_contact`

**Response Headers**: Custom after_request handler to prevent caching
- Ensures fresh content delivery on every request
- Important for development and dynamic content updates

**Form Processing**:
- Server-side validation for contact form (name, email, message fields)
- Email format validation using regex pattern
- JSON response format for AJAX submissions
- Error handling with appropriate HTTP status codes (400 for validation errors)

**Security Considerations**:
- Secret key configuration for session management
- Input sanitization via `.strip()` on form fields
- Email validation to prevent malformed submissions

### Data Storage

**Current State**: No database implementation
- Contact form data is validated but not persisted (implementation incomplete in provided code)
- All content is static and template-based

**Potential Enhancement**: Contact form submissions could be stored in a database or sent via email service integration

### Authentication & Authorization

**Current State**: No authentication system implemented
- Public-facing portfolio site with no protected routes
- No user accounts or login functionality required

### Static Asset Management

**Structure**:
- `/static/css/` - Stylesheets with CSS custom properties for theming
- `/static/js/` - Client-side JavaScript for interactions and animations
- Flask's `url_for()` helper ensures correct static file paths

**CSS Architecture**:
- Root-level CSS variables for consistent theming (colors, shadows, gradients)
- Component-based class naming convention
- Responsive breakpoints for mobile adaptation

**JavaScript Architecture**:
- Event-driven interactions (scroll effects, mobile menu)
- Intersection Observer for performance-optimized animations
- DOM manipulation without jQuery dependency

## External Dependencies

### Python Libraries
- **Flask**: Web framework for routing and template rendering
- **Werkzeug**: WSGI utility library (Flask dependency)
- **Jinja2**: Template engine (Flask dependency)

### Frontend CDN Resources
- **Font Awesome 6.0.0**: Icon library loaded via CDN for UI icons
  - Used throughout for social media, skill categories, and decorative elements

### Environment Variables
- `SESSION_SECRET`: Flask secret key for session management (defaults to 'dev-secret-key' for development)

### Potential Future Integrations
- **Email Service**: SendGrid, Mailgun, or SMTP for contact form submissions
- **Analytics**: Google Analytics for visitor tracking
- **Hosting**: Replit, Heroku, or similar PaaS for deployment