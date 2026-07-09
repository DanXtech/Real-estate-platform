# Real Estate Production Platform - Frontend

This frontend was built as a modern, multi-role real estate web application for buyers, sellers, and administrators. It provides a smooth experience for browsing properties, creating inquiries, managing wishlists, chatting with sellers, and handling admin operations through a clean and responsive interface.

## Overview

The frontend was developed using React with Vite for fast development and efficient bundling. The application is organized into role-based pages and layouts so each user type sees the right dashboard and actions:

- Buyers can browse listings, search by location and type, view property details, send inquiries, save favorites, and start conversations with sellers.
- Sellers can manage their properties, add or edit listings, track approvals, and monitor their dashboard.
- Admins can oversee users, seller requests, property approvals, inquiries, and contact messages from one central control area.

## How this frontend was achieved

### 1. Component-based React architecture
The interface was built with reusable components such as navigation bars, property cards, protected routes, sidebars, and layout wrappers. This makes the app easier to maintain and extend.

### 2. Role-based routing and protected access
The app uses React Router with protected and public route handling. Different layouts are displayed depending on user role, ensuring that buyers, sellers, and admins only access the pages meant for them.

### 3. State management with React Context
Authentication and chat state are managed using React Context. This keeps the app responsive while allowing the user session and chat data to be shared across multiple pages without repetitive prop passing.

### 4. Modern UI and styling
The design combines Tailwind CSS and Material UI styling patterns for a polished, responsive user experience. The application includes hero sections, cards, filters, dashboards, and modal-style interactions that feel modern and professional.

### 5. API-driven experience
The frontend communicates with the backend through Axios and environment-based API configuration. Property listings, user authentication, wishlist operations, chat messages, and inquiries are all handled dynamically from the server.

### 6. User experience enhancements
Features such as toast notifications, smooth scrolling, search filters, image galleries, wishlist toggles, and responsive layouts were added to make the application feel interactive and intuitive.

## Main features

- Landing page with search and property categories
- Advanced property listing and filtering
- Property detail pages with image gallery and inquiry form
- Wishlist management
- Buyer inquiry and seller chat experience
- Seller dashboard for property management
- Admin dashboard for platform management
- Responsive layout for desktop and mobile screens

## Tech stack

- React
- Vite
- React Router DOM
- Axios
- Tailwind CSS
- Material UI
- React Hot Toast
- Recharts
- Swiper
- React Icons

## Project structure

- src/pages/auth: login, register, verify email, reset password, and forgot password pages
- src/pages/shared: landing page, property listings, property details, contact, and profile views
- src/pages/seller: seller dashboard and property management pages
- src/pages/admin: admin dashboard and management pages
- src/context: authentication and chat state providers
- src/components: reusable UI layouts and shared navigation elements

## Screenshots

### Home page
![Home page view](public/HomePage-veiw.png)

### Seller view
![Seller view](public/seller-view.png)

### Admin view
![Admin view](public/Admin-veiw.png)

## How to run locally

1. Install dependencies
   npm install

2. Start the development server
   npm run dev

3. Open the application in your browser
   http://localhost:5173

## Summary

This frontend was created to deliver a complete real estate platform experience with a strong focus on usability, multi-role access, and modern design. It brings together search, interaction, management, and admin control into one polished web application.
