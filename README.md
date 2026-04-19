# TERRA 2.0 — Vercel Deploy

## Files
- index.html  (the app)
- vercel.json (routing config)

## Steps in Git Bash

### 1. Install Vercel CLI (once)
```
npm install -g vercel
```

### 2. Login to Vercel
```
vercel login
```
Opens browser — log in with GitHub/email.

### 3. Navigate to this folder
```
cd /path/to/terra2-vercel
```

### 4. Deploy
```
vercel --prod
```
- When asked "Set up and deploy?" → Y
- "Which scope?" → your account
- "Link to existing project?" → N
- "Project name?" → terra2 (or anything)
- "In which directory is your code?" → . (just press Enter)
- "Want to override settings?" → N

Done. Vercel gives you a live URL like:
https://terra2.vercel.app

### Re-deploy after changes
```
vercel --prod
```
Same command every time.
