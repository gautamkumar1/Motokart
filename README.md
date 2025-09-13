# 🚗 Car Marketplace Web Application

A modern, full-featured car marketplace web application built with React, where users can buy, sell, and discover vehicles with ease. This platform provides a comprehensive solution for car trading with advanced search capabilities, detailed listings, and user management features.

## 🎯 Project Overview

**Car Marketplace** is a sophisticated web application designed to connect car buyers and sellers in a seamless digital environment. The platform offers an intuitive interface for listing vehicles, searching through inventory, and managing transactions with integrated messaging capabilities.

### 🌟 Key Features

- **🏠 Home Dashboard**: Beautiful landing page with hero section, category browsing, and featured listings
- **🔍 Advanced Search**: Multi-parameter search functionality (category, price, make, model, year, etc.)
- **📝 Listing Management**: Complete CRUD operations for car listings with image uploads
- **👤 User Profiles**: Personal dashboard with listing management and inbox system
- **💬 Messaging System**: Built-in chat functionality using SendBird for buyer-seller communication
- **🔐 Authentication**: Secure user authentication powered by Clerk
- **📱 Responsive Design**: Mobile-first approach with Tailwind CSS
- **💰 Financial Calculator**: Built-in loan calculator for financing options
- **📊 Detailed Specifications**: Comprehensive car details with features checklist
- **🖼️ Image Gallery**: Multiple image support with carousel functionality

## 🛠️ Tech Stack

### Frontend
- **React 18.3.1** - Modern React with hooks and functional components
- **Vite 5.4.0** - Fast build tool and development server
- **React Router DOM 6.26.0** - Client-side routing
- **Tailwind CSS 3.4.9** - Utility-first CSS framework
- **Radix UI** - Accessible UI components library

### Backend & Database
- **Drizzle ORM 0.33.0** - TypeScript ORM for database operations
- **Neon Database** - Serverless PostgreSQL database
- **Drizzle Kit 0.24.0** - Database migration and management tools

### Authentication & Services
- **Clerk 5.4.0** - Complete authentication solution
- **SendBird UIKit React 3.14.14** - Real-time messaging platform
- **Firebase 10.12.5** - File storage and additional services

### UI/UX Libraries
- **Embla Carousel React 8.1.8** - Touch-friendly carousel component
- **React Icons 5.2.1** - Popular icon library
- **Sonner 1.5.0** - Toast notifications
- **Next Themes 0.3.0** - Theme management
- **Class Variance Authority** - Component styling utility

### Development Tools
- **ESLint** - Code linting and formatting
- **PostCSS & Autoprefixer** - CSS processing
- **Faker.js** - Test data generation

## 🚀 Getting Started

### Prerequisites

Before running this project, make sure you have the following installed:
- **Node.js** (version 16.0 or higher)
- **npm** or **yarn** package manager
- **Git** for version control

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/gautamkumar1/Motokart.git
   cd Motokart
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   
   Create a `.env` file in the root directory and add the following environment variables:
   ```env
   # Clerk Authentication
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   
   # Database Configuration (already configured in drizzle.config.js)
   # The database URL is pre-configured for Neon PostgreSQL
   
   # Firebase Configuration (if using Firebase features)
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_firebase_app_id
   
   # SendBird Configuration
   VITE_SENDBIRD_APP_ID=your_sendbird_app_id
   ```

4. **Database Setup**
   ```bash
   # Push database schema to Neon
   npm run db:push
   
   # Open Drizzle Studio (optional - for database management)
   npm run db:studio
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:5173`

### Building for Production

```bash
# Build the project
npm run build

# Preview the production build
npm run preview
```

## 📁 Project Structure

```
car-marketplace-web-app/
├── src/
│   ├── components/           # Reusable UI components
│   │   ├── ui/              # Radix UI components
│   │   ├── Header.jsx       # Navigation header
│   │   ├── Hero.jsx         # Landing page hero section
│   │   ├── Category.jsx     # Car category browser
│   │   ├── Search.jsx       # Search functionality
│   │   └── ...
│   ├── add-listing/         # Car listing creation
│   │   ├── components/      # Form components
│   │   └── index.jsx        # Main listing form
│   ├── profile/             # User dashboard
│   │   ├── components/      # Profile components
│   │   │   ├── MyListing.jsx    # User's car listings
│   │   │   └── Inbox.jsx        # Messaging inbox
│   │   └── index.jsx        # Profile main page
│   ├── search/              # Search functionality
│   │   ├── [category]/      # Category-based search
│   │   └── index.jsx        # General search
│   ├── listing-details/     # Car detail pages
│   │   ├── [id]/           # Dynamic car detail page
│   │   └── components/      # Detail page components
│   ├── Shared/             # Shared utilities and data
│   │   ├── carDetails.json  # Car form configuration
│   │   ├── features.json    # Car features list
│   │   └── Service.js       # Utility functions
│   ├── lib/                # Library configurations
│   ├── assets/             # Static assets
│   └── main.jsx            # Application entry point
├── configs/
│   └── schema.js           # Database schema definition
├── public/                 # Public assets
├── package.json           # Dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
├── vite.config.js         # Vite configuration
└── drizzle.config.js      # Database configuration
```

## 🎨 Key Components

### Car Listing Schema
The application uses a comprehensive car listing schema with the following fields:
- **Basic Info**: Title, tagline, pricing, category, condition
- **Vehicle Details**: Make, model, year, mileage, VIN
- **Technical Specs**: Engine size, transmission, fuel type, drive type
- **Features**: 25+ selectable features (AC, leather seats, safety features, etc.)
- **Images**: Multiple image support with Firebase storage

### User Authentication
- Powered by **Clerk** for secure authentication
- Profile management with user listings
- Protected routes for authenticated users

### Messaging System
- Real-time messaging between buyers and sellers
- Integrated **SendBird** chat interface
- Inbox management in user profiles

## 🎯 Challenges Addressed

1. **Complex Form Management**: Dynamic form generation based on JSON configuration
2. **Image Upload & Storage**: Multiple image handling with Firebase integration
3. **Advanced Search**: Multi-parameter search with filtering capabilities
4. **Real-time Communication**: Integrated messaging system for user interaction
5. **Responsive Design**: Mobile-first approach ensuring cross-device compatibility
6. **Database Relations**: Proper relational database design with Drizzle ORM
7. **State Management**: Efficient state handling across complex forms and user interactions

## 🎯 Goals & Vision

- **Marketplace Efficiency**: Streamline the car buying/selling process
- **User Experience**: Provide intuitive, modern interface for all users
- **Trust & Safety**: Secure authentication and verified user profiles
- **Scalability**: Built with modern technologies for future growth
- **Mobile-First**: Ensure accessibility across all devices
- **Community Building**: Foster connections between buyers and sellers

## 📦 Available Scripts

```bash
# Development
npm run dev          # Start development server

# Build
npm run build        # Build for production
npm run preview      # Preview production build

# Database
npm run db:push      # Push schema changes to database
npm run db:studio    # Open Drizzle Studio

# Code Quality
npm run lint         # Run ESLint
```

## 🔧 Configuration Files

- **`tailwind.config.js`**: Tailwind CSS customization with design system colors
- **`vite.config.js`**: Vite configuration with path aliases
- **`drizzle.config.js`**: Database connection and schema configuration
- **`eslint.config.js`**: Code linting rules and standards

## 🌐 Deployment

The application is configured for deployment on **Vercel** with the included `vercel.json` configuration file. The build process is optimized for production with proper asset handling and routing.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Clerk** for authentication services
- **SendBird** for messaging capabilities
- **Neon** for database hosting
- **Radix UI** for accessible components
- **Tailwind CSS** for styling framework

---

**Built with ❤️ for the car enthusiast community**
