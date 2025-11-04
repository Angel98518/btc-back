# Railway Deployment Guide for TAO Management System

This guide will help you deploy the TAO AI Data Management System to Railway.app.

## Prerequisites

1. A [Railway.app](https://railway.app) account
2. A MongoDB database (MongoDB Atlas recommended)
3. Git repository with your code

## Deployment Steps

### 1. Prepare MongoDB Database

You have two options:

#### Option A: Use MongoDB Atlas (Recommended)
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free cluster
3. Create a database user
4. Whitelist all IP addresses (0.0.0.0/0) for Railway access
5. Get your connection string (it looks like: `mongodb+srv://username:password@cluster.mongodb.net/tao-management`)

#### Option B: Use Railway MongoDB Plugin
1. In your Railway project, click "New" → "Database" → "Add MongoDB"
2. Railway will automatically provide a `MONGODB_URI` environment variable

### 2. Deploy to Railway

#### Method 1: Deploy from GitHub (Recommended)

1. Push your code to a GitHub repository:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-github-repo-url>
git push -u origin main
```

2. Go to [Railway.app](https://railway.app) and login
3. Click "New Project"
4. Select "Deploy from GitHub repo"
5. Choose your repository
6. Railway will automatically detect and deploy your project

#### Method 2: Deploy from CLI

1. Install Railway CLI:
```bash
npm install -g @railway/cli
```

2. Login to Railway:
```bash
railway login
```

3. Initialize and deploy:
```bash
railway init
railway up
```

### 3. Configure Environment Variables

In your Railway project dashboard:

1. Click on your service
2. Go to "Variables" tab
3. Add the following environment variables:

```
MONGODB_URI=<your-mongodb-connection-string>
NODE_ENV=production
PORT=<leave-empty-or-use-default>
```

**Note:** Railway automatically sets the `PORT` variable, but you can leave it as 5000 if needed.

### 4. Configure Build Settings (Optional)

Railway should automatically detect the build configuration from `railway.json`, but you can verify:

- **Build Command:** `npm run railway-build`
- **Start Command:** `npm start`

### 5. Access Your Application

1. Once deployed, Railway will provide you with a public URL
2. Go to your service → "Settings" → "Generate Domain"
3. Your app will be available at: `https://your-app-name.up.railway.app`

## Project Structure

This project is structured as a monorepo:
- `/server` - Express.js backend server
- `/client` - React frontend application

The deployment process:
1. Installs root dependencies
2. Installs client dependencies
3. Builds the React app
4. Serves the built React app from the Express server in production

## Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `MONGODB_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/tao-management` |
| `NODE_ENV` | Node environment | `production` |
| `PORT` | Server port (set by Railway) | `5000` |

## Troubleshooting

### Build Failures

If the build fails:
1. Check the Railway logs for error messages
2. Ensure all dependencies are listed in `package.json`
3. Verify that `railway.json` build command is correct

### MongoDB Connection Issues

If you can't connect to MongoDB:
1. Verify your `MONGODB_URI` is correct
2. Check that your database user has proper permissions
3. Ensure IP whitelist includes 0.0.0.0/0 (for MongoDB Atlas)
4. Check Railway logs for connection errors

### Application Not Loading

If the app deploys but doesn't load:
1. Check Railway logs for runtime errors
2. Verify all environment variables are set
3. Check that the build directory exists: `client/build`
4. Ensure `NODE_ENV` is set to `production`

### Database Connection Timeout

If you see timeout errors:
1. Make sure you whitelisted all IPs in MongoDB Atlas
2. Test your connection string locally first
3. Check if MongoDB service is running (Atlas dashboard)

## Local Testing of Production Build

To test the production build locally:

1. Build the client:
```bash
npm run build
```

2. Set environment variables:
```bash
# Windows PowerShell
$env:NODE_ENV="production"
$env:MONGODB_URI="your-connection-string"

# Windows CMD
set NODE_ENV=production
set MONGODB_URI=your-connection-string

# Linux/Mac
export NODE_ENV=production
export MONGODB_URI=your-connection-string
```

3. Start the server:
```bash
npm start
```

4. Visit `http://localhost:5000`

## Updating Your Deployment

Railway automatically redeploys when you push to your connected GitHub repository:

```bash
git add .
git commit -m "Your commit message"
git push origin main
```

Or using Railway CLI:
```bash
railway up
```

## Monitoring and Logs

- View logs: Railway Dashboard → Your Service → "Deployments" → Click on a deployment
- Monitor metrics: Railway Dashboard → Your Service → "Metrics"
- Set up alerts: Railway Dashboard → Your Service → "Settings" → "Notifications"

## Additional Resources

- [Railway Documentation](https://docs.railway.app/)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Express.js Production Best Practices](https://expressjs.com/en/advanced/best-practice-performance.html)

## Support

If you encounter issues:
1. Check Railway's [status page](https://status.railway.app/)
2. Visit [Railway's Discord](https://discord.gg/railway)
3. Review [Railway's documentation](https://docs.railway.app/)

---

**Important Notes:**
- The first deployment may take 3-5 minutes
- Railway's free tier has usage limits; monitor your usage
- Always use environment variables for sensitive data (never commit `.env` files)
- Keep your dependencies up to date for security

