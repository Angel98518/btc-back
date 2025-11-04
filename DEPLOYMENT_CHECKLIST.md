# Railway Deployment Checklist

Use this checklist to ensure your project is ready for deployment to Railway.

## Pre-Deployment Checklist

### 1. Code Preparation
- [x] Server configured to serve React build in production
- [x] Build scripts added to package.json
- [x] Railway configuration files created (railway.json, nixpacks.toml, Procfile)
- [x] .gitignore properly configured
- [ ] All code committed to Git repository

### 2. Database Setup
Choose one option:
- [ ] **Option A:** MongoDB Atlas cluster created and configured
  - [ ] Database user created
  - [ ] Network access configured (0.0.0.0/0 whitelisted)
  - [ ] Connection string obtained
- [ ] **Option B:** Plan to use Railway MongoDB plugin

### 3. Environment Variables Ready
- [ ] `MONGODB_URI` connection string ready
- [ ] `NODE_ENV=production` (will be set in Railway)
- [ ] `PORT` (Railway will set automatically)

### 4. Git Repository
- [ ] Code pushed to GitHub/GitLab/Bitbucket
- [ ] Repository is accessible (public or Railway has access)
- [ ] All changes committed
- [ ] No sensitive data in repository (.env file not committed)

### 5. Railway Account
- [ ] Railway.app account created
- [ ] Payment method added (if using beyond free tier)

## Deployment Steps

### Quick Deployment (GitHub)
1. [ ] Go to Railway.app and login
2. [ ] Click "New Project"
3. [ ] Select "Deploy from GitHub repo"
4. [ ] Choose your repository
5. [ ] Wait for automatic deployment
6. [ ] Add environment variables in Railway dashboard
7. [ ] Generate domain for your service
8. [ ] Test the deployed application

### Alternative: CLI Deployment
1. [ ] Install Railway CLI: `npm install -g @railway/cli`
2. [ ] Login: `railway login`
3. [ ] Initialize: `railway init`
4. [ ] Deploy: `railway up`
5. [ ] Add environment variables: `railway variables set MONGODB_URI=<your-uri>`
6. [ ] Generate domain in Railway dashboard

## Post-Deployment Verification

### 1. Application Health
- [ ] Application URL is accessible
- [ ] Sign-in page loads correctly
- [ ] Can successfully sign in
- [ ] Dashboard loads without errors

### 2. Database Connection
- [ ] Can create new entries
- [ ] Can view existing entries
- [ ] Can edit entries
- [ ] Can delete entries
- [ ] Data persists after page refresh

### 3. Production Features
- [ ] All API endpoints working
- [ ] Static files (CSS, JS) loading correctly
- [ ] No console errors in browser
- [ ] Mobile responsive design works

### 4. Monitoring
- [ ] Check Railway logs for any errors
- [ ] Verify no build warnings
- [ ] Monitor resource usage in Railway dashboard

## Troubleshooting Quick Links

If something goes wrong:

1. **Build fails:** Check Railway build logs
2. **App doesn't start:** Verify start command and check runtime logs
3. **Database connection fails:** Verify MONGODB_URI and network access
4. **404 errors:** Ensure build folder exists and NODE_ENV=production
5. **API errors:** Check CORS configuration and API routes

For detailed troubleshooting, see [DEPLOYMENT.md](DEPLOYMENT.md)

## Rollback Plan

If deployment fails:
1. Check Railway deployment logs
2. Use Railway's "Rollback" feature to previous working deployment
3. Verify environment variables are correct
4. Test locally with production build before redeploying

## Environment Variables Template

Copy this to Railway Variables section:

```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/tao-management
NODE_ENV=production
```

## Success Criteria

Your deployment is successful when:
- ✅ Application loads at Railway URL
- ✅ Can sign in successfully
- ✅ Can perform all CRUD operations
- ✅ No errors in Railway logs
- ✅ Data persists correctly

---

**Estimated Deployment Time:** 5-10 minutes (first time)

**Need Help?** See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed instructions.

