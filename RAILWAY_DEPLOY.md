# Railway Deployment Guide for Genesis

## Quick Deploy Steps:

### 1. Login to Railway (DONE - Browser should be open)
```bash
railway login
```

### 2. Initialize Your Project
```bash
railway init
```
- Choose "Create new project"
- Name it: "genesis-crowdfunding" (or your preference)

### 3. Link to GitHub (Optional but Recommended)
```bash
railway link
```

### 4. Add Environment Variables
```bash
railway variables set REACT_APP_INFURA_ID=your_infura_id
railway variables set REACT_APP_COMETCHAT_APP_ID=your_cometchat_app_id
railway variables set REACT_APP_COMETCHAT_AUTH_KEY=your_cometchat_auth_key
railway variables set REACT_APP_COMETCHAT_REGION=your_cometchat_region
railway variables set REACT_APP_CONTRACT_ADDRESS=your_contract_address
```

### 5. Deploy!
```bash
railway up
```

### 6. Generate a Public URL
```bash
railway domain
```

### 7. Open Your Deployed App
```bash
railway open
```

---

## Useful Commands:

```bash
# View live logs
railway logs

# Check status
railway status

# Redeploy
railway up

# Open Railway dashboard
railway open
```

---

## Why Railway is Better:

✅ **Simpler** - No complex configuration needed
✅ **Faster** - Deploys in minutes
✅ **Cheaper** - Free tier is generous
✅ **Automatic HTTPS** - SSL certificates included
✅ **Zero Config** - Auto-detects your app
✅ **Better Logs** - Real-time logging built-in
✅ **Instant Rollbacks** - One-click previous version restore

---

## Alternative: Deploy via Dashboard

1. Go to https://railway.app/new
2. Click "Deploy from GitHub repo"
3. Select your Genesis repository
4. Add environment variables in the Variables tab
5. Click "Generate Domain" in Settings > Networking
6. Done! 🎉
