# Railway Deployment Fix

## Changes Made

This package includes the following fixes for Railway deployment:

### 1. **Package.json Updates**
- Added `serve` package as a dependency
- Added `start` script: `"start": "serve -s dist -l $PORT"`
  - Serves the `dist` folder (Angular build output)
  - Uses Railway's `$PORT` environment variable
  - Enables SPA fallback routing with `-s` flag

### 2. **Base Href Configuration**
- Added `<base href="/">` to `index.html`
- Ensures proper routing for Angular SPA

### 3. **Railway Configuration Files**

#### `nixpacks.toml`
- Configures build process for Railway
- Installs dependencies, runs build, and starts the server

#### `railway.toml`
- Specifies deployment settings
- Sets start command for the service

#### `serve.json`
- Configures `serve` package behavior
- Enables SPA fallback routing (all routes → index.html)
- Sets proper cache headers for static assets

## Deployment Steps

1. **Push to Repository**
   ```bash
   git add .
   git commit -m "Fix Railway deployment configuration"
   git push origin main
   ```

2. **Railway Auto-Deploy**
   - Railway will automatically detect the changes
   - It will run `npm install`, `npm run build`, and `npm start`
   - The app will be served from the `dist` folder
   - SPA routing will work correctly

3. **Verify Deployment**
   - Check Railway logs for successful deployment
   - Visit your domain to confirm the app loads correctly
   - Test navigation to ensure SPA routing works

## Build Output Structure

The Angular build outputs to:
```
dist/
  ├── index.html
  ├── index.css
  ├── index.tsx (compiled JS)
  └── ... (other assets)
```

The `serve` command serves this folder with SPA fallback enabled.

## Troubleshooting

If the deployment still fails:

1. **Check Railway Logs**
   - Look for build errors or start command failures

2. **Verify Environment Variables**
   - Ensure `PORT` is available (Railway provides this automatically)

3. **Check Build Output**
   - Verify `dist` folder is created during build
   - Check that `index.html` exists in `dist`

4. **Test Locally**
   ```bash
   npm install
   npm run build
   PORT=3000 npm start
   ```
   Then visit `http://localhost:3000`

## Key Points

- **Build folder**: `dist` (as configured in `angular.json`)
- **Start command**: `npm start` → `serve -s dist -l $PORT`
- **SPA fallback**: Enabled via `-s` flag and `serve.json`
- **Base href**: Set to `/` in `index.html`
- **Port**: Uses Railway's `$PORT` environment variable

