# 🚀 Predusk Project Setup Guide

This guide will help you set up and run the complete Predusk full-stack application.

## 📋 Prerequisites

- **Node.js** (v16 or higher)
- **MongoDB** (local installation or MongoDB Atlas account)
- **Git** (for version control)
- **npm** or **yarn** package manager

## 🏗️ Project Structure

```
Predusk/
├── backend/                 # Backend API server
│   ├── src/
│   │   ├── config/         # Configuration files
│   │   ├── controllers/    # Route controllers
│   │   ├── middleware/     # Custom middleware
│   │   ├── models/         # Database models
│   │   ├── routes/         # API routes
│   │   ├── services/       # Business logic
│   │   ├── utils/          # Utility functions
│   │   └── app.js          # Main application file
│   ├── package.json
│   └── env.example
├── frontend/                # React frontend application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── hooks/          # Custom React hooks
│   │   ├── services/       # API service functions
│   │   ├── types/          # TypeScript type definitions
│   │   ├── utils/          # Utility functions
│   │   ├── styles/         # Global styles
│   │   └── App.tsx         # Main App component
│   ├── package.json
│   └── tailwind.config.js
└── README.md
```

## 🚀 Quick Start

### 1. Clone and Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd Predusk

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Environment Configuration

#### Backend (.env)
```bash
cd backend
cp env.example .env
```

Edit `.env` file:
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/predusk

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_here_change_in_production
JWT_EXPIRES_IN=7d

# CORS Configuration
CORS_ORIGIN=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### 3. Database Setup

#### Option A: Local MongoDB
```bash
# Install MongoDB locally (Ubuntu/Debian)
sudo apt update
sudo apt install mongodb

# Start MongoDB service
sudo systemctl start mongodb
sudo systemctl enable mongodb

# Verify installation
mongo --version
```

#### Option B: MongoDB Atlas (Cloud)
1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a free account
3. Create a new cluster
4. Get your connection string
5. Update `MONGODB_URI` in `.env`

### 4. Seed Database

```bash
cd backend
npm run seed
```

This will create sample users:
- **John Doe** (john.doe@example.com / password123)
- **Sarah Smith** (sarah.smith@example.com / password123)
- **Mike Chen** (mike.chen@example.com / password123)

### 5. Start the Application

#### Terminal 1: Backend
```bash
cd backend
npm run dev
```

Backend will start at: http://localhost:5000

#### Terminal 2: Frontend
```bash
cd frontend
npm run dev
```

Frontend will start at: http://localhost:3000

## 🧪 Testing the API

### Health Check
```bash
curl http://localhost:5000/health
```

### User Registration
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "password123"
  }'
```

### User Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "password123"
  }'
```

### Get Projects
```bash
curl http://localhost:5000/api/projects
```

### Search Profiles
```bash
curl "http://localhost:5000/api/search?q=react&type=profiles"
```

## 🔧 Development Commands

### Backend
```bash
cd backend

# Development mode with auto-reload
npm run dev

# Production mode
npm start

# Run tests
npm test

# Seed database
npm run seed

# Clear database
npm run seed:clear
```

### Frontend
```bash
cd frontend

# Development mode
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint

# Fix linting issues
npm run lint:fix
```

## 📱 Available Features

### 🔐 Authentication
- User registration and login
- JWT token-based authentication
- Protected routes
- Password hashing with bcrypt

### 👤 Profile Management
- Create and edit profiles
- Add/remove skills
- Manage projects
- Work experience tracking
- Social media links

### 🔍 Search & Discovery
- Search across profiles, projects, and skills
- Filter projects by technology
- Advanced search with multiple criteria
- Search suggestions

### 📊 Skills & Projects
- Skills categorization
- Top skills ranking
- Project showcase
- Technology filtering

### 🎨 Modern UI/UX
- Responsive design
- Dark/light theme support
- Smooth animations
- Accessible components
- Mobile-first approach

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **Joi** - Validation
- **bcryptjs** - Password hashing

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **React Hook Form** - Form handling
- **Zod** - Schema validation
- **Axios** - HTTP client
- **Framer Motion** - Animations

## 🚀 Deployment

### Backend Deployment
1. Set `NODE_ENV=production`
2. Update `MONGODB_URI` to production database
3. Set strong `JWT_SECRET`
4. Configure CORS for production domain
5. Set up environment variables on hosting platform

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy `dist` folder to hosting service
3. Update API base URL in production
4. Configure environment variables

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Input validation and sanitization
- CORS configuration
- Rate limiting
- Helmet security headers
- Environment variable protection

## 📚 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Endpoints
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/logout` - User logout
- `GET /auth/profile` - Get user profile
- `POST /auth/refresh` - Refresh token

### Profile Endpoints
- `GET /profile` - Get current profile
- `POST /profile` - Create/update profile
- `PUT /profile` - Update profile
- `GET /profile/:userId` - Get public profile

### Project Endpoints
- `GET /projects` - Get all projects
- `GET /projects?skill=react` - Filter by skill
- `GET /projects/:id` - Get specific project
- `GET /projects/skill/:skill` - Get projects by skill

### Skills Endpoints
- `GET /skills` - Get all skills
- `GET /skills/top` - Get top skills
- `GET /skills/:skillName` - Get skill details
- `GET /skills/categories` - Get skill categories

### Search Endpoints
- `GET /search?q=query` - Search everything
- `GET /search/suggestions?q=query` - Get search suggestions
- `GET /search/advanced` - Advanced search

### Health Endpoints
- `GET /health` - Basic health check
- `GET /health/detailed` - Detailed health info
- `GET /health/ready` - Readiness probe
- `GET /health/live` - Liveness probe

## 🐛 Troubleshooting

### Common Issues

#### Backend won't start
- Check if MongoDB is running
- Verify `.env` file exists and is configured
- Check if port 5000 is available
- Ensure all dependencies are installed

#### Frontend won't start
- Check if Node.js version is compatible
- Clear `node_modules` and reinstall
- Verify Vite configuration
- Check for TypeScript errors

#### Database connection issues
- Verify MongoDB URI format
- Check network connectivity
- Ensure database exists and is accessible
- Check authentication credentials

#### CORS errors
- Verify CORS_ORIGIN in backend `.env`
- Check if frontend URL matches CORS configuration
- Ensure backend is running before frontend

### Debug Mode
```bash
# Backend debug
cd backend
DEBUG=* npm run dev

# Frontend debug
cd frontend
npm run dev -- --debug
```

## 📞 Support

If you encounter any issues:

1. Check the console for error messages
2. Verify all environment variables are set
3. Ensure MongoDB is running and accessible
4. Check network connectivity
5. Review the API documentation
6. Check browser developer tools for frontend issues

## 🎯 Next Steps

After successful setup:

1. **Explore the API** - Test all endpoints
2. **Customize the UI** - Modify components and styles
3. **Add new features** - Extend functionality
4. **Deploy to production** - Set up hosting
5. **Add monitoring** - Implement logging and metrics
6. **Write tests** - Add unit and integration tests

## 🚀 Performance Tips

- Use database indexes for frequently queried fields
- Implement pagination for large datasets
- Use React.memo for expensive components
- Implement lazy loading for routes
- Use CDN for static assets
- Enable compression middleware
- Implement caching strategies

---

**Happy Coding! 🎉**

Your Predusk portfolio platform is now ready to showcase developers and their amazing projects!
