# 🚀 Predusk - Developer Portfolio & Connection Platform

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Setup & Installation](#setup--installation)
- [API Documentation](#api-documentation)
- [Complete API Endpoints](#complete-api-endpoints)
- [Database Schema](#database-schema)
- [Frontend Components](#frontend-components)
- [Backend Routes](#backend-routes)
- [Features](#features)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Project Overview

**Predusk** is a comprehensive developer portfolio and connection platform that allows developers to showcase their projects, skills, and experience while connecting with other professionals in the tech community.

### Key Features
- **User Authentication** - Secure login/registration system
- **Profile Management** - Comprehensive user profiles with projects, skills, and experience
- **Project Showcase** - Upload and display projects with images
- **Search & Discovery** - Find developers by skills, projects, or names
- **Social Links** - Connect via GitHub, LinkedIn, Portfolio, and Website
- **Responsive Design** - Modern UI with dark/light theme support

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern React with hooks and functional components
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Fast build tool and dev server
- **React Router** - Client-side routing
- **Lucide React** - Beautiful icon library
- **Axios** - HTTP client for API calls

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database with Mongoose ODM
- **JWT** - JSON Web Token authentication
- **Multer** - File upload middleware
- **Joi** - Data validation library
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Nodemon** - Auto-restart on file changes
- **Morgan** - HTTP request logger

---

## 🏗️ Architecture

### System Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   (React)       │◄──►│   (Express)     │◄──►│   (MongoDB)     │
│   Port: 3000    │    │   Port: 7000    │    │   Atlas/Local   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Frontend Architecture
```
src/
├── components/          # Reusable UI components
│   ├── auth/           # Authentication components
│   └── layout/         # Layout components
├── contexts/            # React contexts (Auth, Theme)
├── pages/               # Page components
├── services/            # API service functions
├── types/               # TypeScript interfaces
└── styles/              # Global styles and Tailwind config
```

### Backend Architecture
```
src/
├── middleware/          # Custom middleware
├── models/              # MongoDB schemas
├── routes/              # API route handlers
├── utils/               # Utility functions
└── app.js               # Main application file
```

---

## 🚀 Setup & Installation

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- Git

### Backend Setup

1. **Clone Repository**
```bash
git clone <repository-url>
cd Predusk/backend
```

2. **Install Dependencies**
```bash
npm install
```

3. **Environment Configuration**
Create `.env` file in backend directory:
```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/predusk

# Authentication
JWT_SECRET=your-super-secret-jwt-key-here

# Server
PORT=7000
NODE_ENV=development

# CORS
CORS_ORIGIN=http://localhost:3000,http://localhost:5173

# Rate Limiting (Optional)
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

4. **Create Upload Directories**
```bash
mkdir -p uploads/projects
```

5. **Start Backend Server**
```bash
npm start
```

### Frontend Setup

1. **Navigate to Frontend Directory**
```bash
cd ../frontend
```

2. **Install Dependencies**
```bash
npm install
```

3. **Start Development Server**
```bash
npm run dev
```

4. **Build for Production**
```bash
npm run build
```

---

## 📚 API Documentation

### Base URL
```
http://localhost:7000/api
```

### Authentication Endpoints

#### POST `/api/auth/register`
Register a new user
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

#### POST `/api/auth/login`
User login
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

### Profile Endpoints

#### GET `/api/profile`
Get current user's profile (requires authentication)

#### POST `/api/profile`
Create or update profile
```json
{
  "name": "John Doe",
  "bio": "Full-stack developer",
  "education": "B.Tech Computer Science",
  "location": "New York",
  "isPublic": true
}
```

#### PUT `/api/profile`
Update existing profile

#### GET `/api/profile/:userId`
Get public profile by user ID

### Project Endpoints

#### GET `/api/projects`
Get all public projects with optional filtering
```
Query Parameters:
- skill: Filter by skill
- search: Search in titles/descriptions
- limit: Number of results (default: 20)
- page: Page number (default: 1)
```

#### POST `/api/profile/projects`
Add project without image
```json
{
  "title": "E-commerce Platform",
  "description": "Full-stack e-commerce solution",
  "technologies": ["React", "Node.js", "MongoDB"],
  "links": ["https://github.com/project", "https://demo.com"],
  "isPublic": true
}
```

#### POST `/api/profile/projects/upload`
Add project with image upload
```
Content-Type: multipart/form-data
Body: Form data with image file and project details
```

### Skills Endpoints

#### POST `/api/profile/skills`
Add skill to profile
```json
{
  "skill": "React"
}
```

#### DELETE `/api/profile/skills/:skill`
Remove skill from profile

### Work Experience Endpoints

#### POST `/api/profile/work`
Add work experience
```json
{
  "company": "Tech Corp",
  "position": "Senior Developer",
  "description": "Led development team",
  "startDate": "2023-01-01",
  "endDate": "2024-01-01",
  "isCurrent": false,
  "location": "San Francisco"
}
```

### Social Links Endpoints

#### PUT `/api/profile/links`
Update social links
```json
{
  "github": "https://github.com/username",
  "linkedin": "https://linkedin.com/in/username",
  "portfolio": "https://portfolio.com",
  "website": "https://website.com"
}
```

---

## 🔌 Complete API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `POST` | `/api/auth/register` | User registration | ❌ | `{name, email, password}` |
| `POST` | `/api/auth/login` | User login | ❌ | `{email, password}` |

**Response Format:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "_id": "user_id",
      "name": "John Doe",
      "email": "john@example.com"
    },
    "token": "jwt_token_here"
  }
}
```

### Profile Management Routes (`/api/profile`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `GET` | `/api/profile` | Get current user profile | ✅ | - |
| `POST` | `/api/profile` | Create new profile | ✅ | `{name, bio, education, location, isPublic}` |
| `PUT` | `/api/profile` | Update existing profile | ✅ | `{name, bio, education, location, isPublic}` |
| `GET` | `/api/profile/:userId` | Get public profile by ID | ❌ | - |

**Profile Response Format:**
```json
{
  "success": true,
  "data": {
    "profile": {
      "_id": "profile_id",
      "userId": "user_id",
      "name": "John Doe",
      "bio": "Full-stack developer",
      "education": "B.Tech Computer Science",
      "location": "New York",
      "avatar": "avatar_url",
      "isPublic": true,
      "skills": ["React", "Node.js"],
      "projects": [...],
      "work": [...],
      "links": {...},
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  }
}
```

### Project Management Routes (`/api/profile/projects`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `POST` | `/api/profile/projects` | Add project without image | ✅ | `{title, description, technologies, links, isPublic}` |
| `POST` | `/api/profile/projects/upload` | Add project with image | ✅ | `FormData: {image, title, description, technologies, links, isPublic}` |
| `PUT` | `/api/profile/projects/:projectId` | Update project | ✅ | `{title, description, technologies, links, isPublic}` |
| `DELETE` | `/api/profile/projects/:projectId` | Delete project | ✅ | - |

**Project Request Body:**
```json
{
  "title": "Project Title",
  "description": "Project description",
  "technologies": ["React", "Node.js", "MongoDB"],
  "links": ["https://github.com/project", "https://demo.com"],
  "isPublic": true
}
```

**Project Upload Request:**
```
Content-Type: multipart/form-data
Body: {
  image: File,
  title: "Project Title",
  description: "Project description",
  technologies: ["React", "Node.js"],
  links: ["https://github.com/project"],
  isPublic: true
}
```

### Skills Management Routes (`/api/profile/skills`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `POST` | `/api/profile/skills` | Add skill to profile | ✅ | `{skill}` |
| `DELETE` | `/api/profile/skills/:skill` | Remove skill from profile | ✅ | - |

**Skills Response Format:**
```json
{
  "success": true,
  "message": "Skill added successfully",
  "data": {
    "profile": {
      "skills": ["React", "Node.js", "MongoDB"]
    }
  }
}
```

### Work Experience Routes (`/api/profile/work`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `POST` | `/api/profile/work` | Add work experience | ✅ | `{company, position, description, startDate, endDate, isCurrent, location}` |
| `PUT` | `/api/profile/work/:workId` | Update work experience | ✅ | `{company, position, description, startDate, endDate, isCurrent, location}` |
| `DELETE` | `/api/profile/work/:workId` | Delete work experience | ✅ | - |

**Work Experience Request Body:**
```json
{
  "company": "Tech Corporation",
  "position": "Senior Developer",
  "description": "Led development team of 5 developers",
  "startDate": "2023-01-01",
  "endDate": "2024-01-01",
  "isCurrent": false,
  "location": "San Francisco, CA"
}
```

### Social Links Routes (`/api/profile/links`)

| Method | Endpoint | Description | Auth Required | Request Body |
|--------|----------|-------------|---------------|--------------|
| `PUT` | `/api/profile/links` | Update social links | ✅ | `{github, linkedin, portfolio, website}` |

**Social Links Request Body:**
```json
{
  "github": "https://github.com/username",
  "linkedin": "https://linkedin.com/in/username",
  "portfolio": "https://portfolio.com",
  "website": "https://website.com"
}
```

### Public Projects Routes (`/api/projects`)

| Method | Endpoint | Description | Auth Required | Query Parameters |
|--------|----------|-------------|---------------|------------------|
| `GET` | `/api/projects` | Get all public projects | ❌ | `skill`, `search`, `limit`, `page` |

**Query Parameters:**
- `skill` (string): Filter projects by specific skill
- `search` (string): Search in project titles and descriptions
- `limit` (number): Number of results per page (default: 20)
- `page` (number): Page number for pagination (default: 1)

**Projects Response Format:**
```json
{
  "success": true,
  "data": {
    "projects": [
      {
        "_id": "project_id",
        "title": "Project Title",
        "description": "Project description",
        "technologies": ["React", "Node.js"],
        "links": ["https://github.com/project"],
        "imageUrl": "image_url",
        "isPublic": true,
        "createdAt": "2024-01-01T00:00:00.000Z",
        "updatedAt": "2024-01-01T00:00:00.000Z",
        "profile": {
          "id": "profile_id",
          "name": "John Doe",
          "avatar": "avatar_url",
          "skills": ["React", "Node.js"]
        }
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalProjects": 100,
      "hasNextPage": true,
      "hasPrevPage": false
    }
  }
}
```

### Search Routes (`/api/search`)

| Method | Endpoint | Description | Auth Required | Query Parameters |
|--------|----------|-------------|---------------|------------------|
| `GET` | `/api/search` | Advanced search across profiles, projects, and skills | ❌ | `query`, `type`, `limit`, `page` |

**Query Parameters:**
- `query` (string): Search term (required)
- `type` (string): Search type - `profiles`, `projects`, `skills`, or `all` (default: `all`)
- `limit` (number): Number of results per page (default: 20)
- `page` (number): Page number for pagination (default: 1)

**Search Response Format:**
```json
{
  "success": true,
  "data": {
    "profiles": [...],
    "projects": [...],
    "skills": [...],
    "pagination": {
      "currentPage": 1,
      "totalPages": 3,
      "totalResults": 60
    }
  }
}
```

### Skills Search Routes (`/api/skills`)

| Method | Endpoint | Description | Auth Required | Query Parameters |
|--------|----------|-------------|---------------|------------------|
| `GET` | `/api/skills` | Get profiles by skill | ❌ | `skill`, `limit`, `page` |

**Query Parameters:**
- `skill` (string): Skill to search for (required)
- `limit` (number): Number of results per page (default: 20)
- `page` (number): Page number for pagination (default: 1)

**Skills Search Response:**
```json
{
  "success": true,
  "data": {
    "profiles": [
      {
        "_id": "profile_id",
        "name": "John Doe",
        "bio": "Full-stack developer",
        "avatar": "avatar_url",
        "skills": ["React", "Node.js", "MongoDB"],
        "location": "New York"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 2,
      "totalProfiles": 35
    }
  }
}
```

### Health Check Routes (`/api/health`)

| Method | Endpoint | Description | Auth Required | Response |
|--------|----------|-------------|---------------|----------|
| `GET` | `/api/health` | Server health check | ❌ | `{status: "OK", timestamp}` |

**Health Check Response:**
```json
{
  "status": "OK",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "uptime": "2h 30m 15s",
  "environment": "development"
}
```

### Error Response Format

All endpoints return consistent error responses:

```json
{
  "success": false,
  "message": "Error description",
  "error": "Detailed error information",
  "statusCode": 400
}
```

**Common HTTP Status Codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (authentication required)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error

### Authentication Headers

For protected endpoints, include the JWT token in the Authorization header:

```
Authorization: Bearer <jwt_token>
```

### Rate Limiting

Public endpoints are rate-limited to prevent abuse:
- **Window**: 15 minutes
- **Max Requests**: 100 requests per window
- **Headers**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

---

## 🗄️ Database Schema

### User Model
```javascript
{
  _id: ObjectId,
  name: String (required),
  email: String (required, unique),
  password: String (required, hashed),
  createdAt: Date,
  updatedAt: Date
}
```

### Profile Model
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  name: String,
  bio: String,
  education: String,
  location: String,
  avatar: String (URL),
  isPublic: Boolean (default: true),
  skills: [String],
  projects: [{
    _id: ObjectId,
    title: String,
    description: String,
    technologies: [String],
    links: [String],
    imageUrl: String,
    isPublic: Boolean,
    createdAt: Date,
    updatedAt: Date
  }],
  work: [{
    _id: ObjectId,
    company: String,
    position: String,
    description: String,
    startDate: Date,
    endDate: Date,
    isCurrent: Boolean,
    location: String
  }],
  links: {
    github: String,
    linkedin: String,
    portfolio: String,
    website: String
  },
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🎨 Frontend Components

### Core Components

#### AuthContext
Manages user authentication state and provides login/logout functionality.

#### ProtectedRoute
Route wrapper that ensures user authentication before rendering protected pages.

#### Navbar
Navigation component with responsive design and theme toggle.

#### ThemeContext
Manages dark/light theme state across the application.

### Page Components

#### HomePage
Landing page with hero section, features, and call-to-action.

#### LoginPage/RegisterPage
Authentication forms with validation and error handling.

#### DashboardPage
User dashboard with quick actions for profile management.

#### ProfilePage
Displays user profile with projects, skills, and experience.

#### ProjectsPage
Shows all public projects with search and filtering.

#### SearchPage
Advanced search functionality for profiles, projects, and skills.

---

## 🔧 Backend Routes

### Route Structure
```
/api
├── /auth          # Authentication routes
├── /profile       # Profile management routes
├── /projects      # Project-related routes
├── /skills        # Skill management routes
├── /search        # Search functionality routes
└── /health        # Health check endpoint
```

### Middleware
- **authenticateToken**: JWT token verification
- **optionalAuth**: Optional authentication for public routes
- **upload**: Multer configuration for file uploads
- **errorHandler**: Global error handling middleware

---

## ✨ Features

### User Management
- Secure user registration and login
- JWT-based authentication
- Password hashing with bcrypt
- Profile creation and management

### Portfolio Features
- Project showcase with image uploads
- Skill management and categorization
- Work experience tracking
- Social media links integration

### Search & Discovery
- Advanced search across profiles, projects, and skills
- Filtering and pagination
- Real-time search suggestions
- Recent search history

### File Management
- Image upload for projects
- Automatic file cleanup on errors
- File size and type validation
- Secure file serving

### UI/UX Features
- Responsive design for all devices
- Dark/light theme toggle
- Smooth animations and transitions
- Loading states and error handling

---

## 🚀 Deployment

### Backend Deployment

1. **Environment Setup**
```bash
NODE_ENV=production
PORT=7000
MONGODB_URI=your-production-mongodb-uri
JWT_SECRET=your-production-jwt-secret
```

2. **Build and Start**
```bash
npm install --production
npm start
```

### Frontend Deployment

1. **Build for Production**
```bash
npm run build
```

2. **Serve Static Files**
```bash
npm install -g serve
serve -s dist -l 3000
```

### Docker Deployment (Optional)

```dockerfile
# Backend Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 7000
CMD ["npm", "start"]
```

---

## 🔍 Troubleshooting

### Common Issues

#### Backend Connection Refused
- Check if backend is running on port 7000
- Verify firewall settings
- Check CORS configuration

#### MongoDB Connection Issues
- Verify MONGODB_URI in .env file
- Check network connectivity
- Ensure IP is whitelisted (Atlas)

#### File Upload Errors
- Verify uploads directory exists
- Check file permissions
- Ensure file size is under 5MB limit

#### Authentication Issues
- Verify JWT_SECRET is set
- Check token expiration
- Ensure proper request headers

### Debug Mode

Enable debug logging in backend:
```javascript
// In app.js
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}
```

### Health Check

Test backend health:
```bash
curl http://localhost:7000/health
```

---

## 📝 Development Guidelines

### Code Style
- Use TypeScript for type safety
- Follow ESLint and Prettier configurations
- Write meaningful commit messages
- Add JSDoc comments for complex functions

### Testing
- Test API endpoints with Postman
- Verify frontend functionality across browsers
- Check responsive design on different screen sizes

### Security
- Never commit .env files
- Validate all user inputs
- Use HTTPS in production
- Implement rate limiting for public APIs

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License.

---

## 📞 Support

For technical support or questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review API documentation

---

**Last Updated**: August 30, 2025  
**Version**: 1.0.0  
**Maintainer**: Development Team
