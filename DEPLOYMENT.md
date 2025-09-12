# 🚀 Vercel Deployment Guide

## 📋 **Prerequisites**

1. **Vercel Account**: Sign up at [vercel.com](https://vercel.com)
2. **MongoDB Atlas**: Set up a cloud database
3. **Git Repository**: Push your code to GitHub/GitLab

## 🔧 **Backend Deployment (Node.js + Express)**

### **Step 1: Prepare Backend**

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Navigate to backend folder**:
   ```bash
   cd backend
   ```

3. **Deploy to Vercel**:
   ```bash
   vercel
   ```

### **Step 2: Configure Environment Variables**

In Vercel Dashboard → Your Project → Settings → Environment Variables:

```
NODE_ENV=production
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/predusk
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=7d
CORS_ORIGIN=https://your-frontend-domain.vercel.app
```

### **Step 3: Get Backend URL**

After deployment, copy your backend URL:
```
https://your-backend-name.vercel.app
```

## 🌐 **Frontend Deployment (React + Vite)**

### **Step 1: Prepare Frontend**

1. **Navigate to frontend folder**:
   ```bash
   cd frontend
   ```

2. **Update API URL**:
   Create `.env.production` file:
   ```
   VITE_API_URL=https://your-backend-name.vercel.app
   ```

3. **Deploy to Vercel**:
   ```bash
   vercel
   ```

### **Step 2: Configure Environment Variables**

In Vercel Dashboard → Your Project → Settings → Environment Variables:

```
VITE_API_URL=https://your-backend-name.vercel.app
```

## 🔗 **Connect Frontend & Backend**

### **Update CORS in Backend**

In your backend `.env` file:
```
CORS_ORIGIN=https://your-frontend-domain.vercel.app
```

### **Update API URLs in Frontend**

All API calls will automatically use the `VITE_API_URL` environment variable.

## 📁 **File Structure After Deployment**

```
your-project/
├── backend/
│   ├── vercel.json          ✅ Vercel config
│   ├── package.json         ✅ Build scripts
│   └── src/
│       └── app.js          ✅ Production ready
├── frontend/
│   ├── vercel.json          ✅ Vercel config
│   ├── package.json         ✅ Build scripts
│   ├── src/
│   │   ├── config/
│   │   │   └── api.ts      ✅ API configuration
│   │   └── services/
│   │       └── api.ts      ✅ Axios instance
│   └── env.production.example
└── DEPLOYMENT.md            ✅ This guide
```

## 🚨 **Important Notes**

1. **MongoDB Atlas**: Ensure your IP is whitelisted or use `0.0.0.0/0` for all IPs
2. **Environment Variables**: Never commit sensitive data to Git
3. **CORS**: Update CORS origin to match your frontend domain
4. **File Uploads**: Vercel functions have limitations for file uploads

## 🔍 **Troubleshooting**

### **Backend Issues**
- Check MongoDB connection string
- Verify environment variables
- Check Vercel function logs

### **Frontend Issues**
- Verify API URL environment variable
- Check CORS configuration
- Ensure build completes successfully

## 📱 **Testing Deployment**

1. **Backend Health Check**:
   ```
   https://your-backend-name.vercel.app/health
   ```

2. **Frontend**:
   ```
   https://your-frontend-name.vercel.app
   ```

3. **API Endpoints**:
   ```
   https://your-backend-name.vercel.app/api/profile
   ```

## 🎯 **Next Steps**

1. **Custom Domain**: Add custom domain in Vercel
2. **SSL**: Vercel provides automatic SSL
3. **Monitoring**: Set up Vercel Analytics
4. **CI/CD**: Connect GitHub for automatic deployments

---

**Happy Deploying! 🚀**
