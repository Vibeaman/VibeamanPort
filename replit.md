# Vibeaman Portfolio Website

## Overview

This is a personal portfolio website for Vibeaman, a Full Stack Developer and Community Manager. The project is a static website built with vanilla HTML, CSS, and JavaScript, featuring a modern, responsive design with a blue-themed color scheme. The site includes sections for showcasing personal information, skills, projects, and contact details with smooth scrolling navigation and interactive elements.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Static Website Structure**: Built with vanilla HTML5, CSS3, and JavaScript without any frameworks
- **Single Page Application (SPA) Design**: All content sections are contained within a single HTML file with smooth scrolling navigation
- **Responsive Design**: Mobile-first approach using CSS media queries and flexible layouts
- **Component-Based Styling**: Modular CSS with CSS custom properties (variables) for consistent theming

### Design System
- **Color Scheme**: Blue-themed design system with predefined CSS custom properties for primary, accent, and background colors
- **Typography**: Google Fonts integration using Poppins font family with multiple font weights
- **Icons**: Font Awesome 6.4.0 for iconography
- **Layout**: CSS Grid and Flexbox for responsive layouts

### Interactive Features
- **Navigation System**: Fixed navigation bar with hamburger menu for mobile devices
- **Smooth Scrolling**: JavaScript-powered smooth scrolling between sections
- **Animated Elements**: CSS transitions and JavaScript animations for skill bars, statistics counters, and navigation states
- **Form Handling**: Contact form with basic client-side interaction (form submission logic appears to be incomplete)

### Performance Considerations
- **CDN Resources**: External resources loaded from CDNs (Font Awesome, Google Fonts)
- **Optimized Images**: Base64 encoded profile image for faster loading
- **Minimal Dependencies**: No heavy frameworks or libraries, keeping the bundle size small

## External Dependencies

### CDN Services
- **Font Awesome 6.4.0**: Icon library loaded from cdnjs.cloudflare.com
- **Google Fonts**: Poppins font family loaded from fonts.googleapis.com

### Asset Management
- **Images**: Profile image embedded as base64 data URI
- **Styling**: Local CSS file with custom properties and responsive design
- **Scripting**: Local JavaScript file handling navigation, animations, and user interactions

### Browser Compatibility
- **Modern Web Standards**: Uses CSS custom properties, CSS Grid, and ES6+ JavaScript features
- **Responsive Design**: Viewport meta tag and CSS media queries for cross-device compatibility