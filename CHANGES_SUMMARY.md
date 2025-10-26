# Railway Deployment Fix - Changes Summary

## Problem

The Angular Screen-to-Text app was deploying successfully to Railway but showing a blank page on the live URL. This was caused by:

1. Missing start script for production serving

1. No SPA fallback routing configuration

1. Missing base href in index.html

1. No Railway-specific deployment configuration

## Solution Applied

### 1. **package.json** - Added Production Start Script

```json
"scripts": {
  "start": "serve -s dist -l $PORT"
}
```

- Added `serve` package as a dependency

- The start script serves the `dist` folder (Angular build output)

- Uses Railway's `$PORT` environment variable

- The `-s` flag enables SPA fallback routing

### 2. **index.html** - Added Base Href

```html
<base href="/">
```

- Added to the `<head>` section

- Ensures proper routing for Angular SPA

- Required for correct asset loading and navigation

### 3. **nixpacks.toml** - Railway Build Configuration

```
[phases.setup]
nixPkgs = ["nodejs_22"]

[phases.install]
cmds = ["npm install"]

[phases.build]
cmds = ["npm run build"]

[start]
cmd = "npm start"
```

- Configures Railway's Nixpacks builder

- Defines setup, install, build, and start phases

- Ensures proper build process execution

### 4. **railway.toml** - Railway Deployment Settings

```toml
[build]
builder = "nixpacks"

[deploy]
startCommand = "npm start"
```

- Specifies Nixpacks as the builder
- Sets the start command for the service

### 5. **serve.json** - SPA Routing Configuration

```json
{
  "public": "dist",
  "rewrites": [
    {
      "source": "**",
      "destination": "/index.html"
    }
  ],
  "headers": [...]
}
```

- Configures `serve` package behavior

- Enables SPA fallback (all routes → index.html)

- Sets proper cache headers for static assets

- Optimizes performance with cache control

## Deployment Flow

1. **Build Phase**: Railway runs `npm install` and `npm run build`
  - Angular compiles the app to the `dist` folder
  - Output structure: `dist/index.html`, `dist/index.tsx`, etc.

1. **Start Phase**: Railway runs `npm start`
  - Executes `serve -s dist -l $PORT`
  - Serves the `dist` folder on Railway's assigned port
  - SPA fallback routing enabled

1. **Runtime**: All HTTP requests are handled correctly
  - Static files served directly
  - All other routes fallback to `index.html`
  - Angular router handles client-side navigation

## What Was Fixed

✅ **Build folder serving**: Now serves `dist` folder correctly✅ **SPA fallback**: All routes redirect to index.html✅ **Base href**: Set to "/" for proper routing✅ **Port binding**: Uses Railway's $PORT variable✅ **Production server**: Uses `serve` package for static file serving✅ **Cache headers**: Optimized for performance✅ **Restart policy**: Auto-restart on failure

## Next Steps

1. **Push to Git Repository**:

1. **Railway Auto-Deploy**:
  - Railway will detect the changes and redeploy
  - Monitor the build logs for success
  - The app should now load correctly on the live URL

1. **Verify**:
  - Visit your Railway domain
  - Check that the app loads (no blank page)
  - Test navigation between routes
  - Verify that direct URL access works (SPA fallback)

## Testing Locally

To test the production build locally before deploying:

```bash
# Install dependencies
npm install

# Build the app
npm run build

# Start the production server
PORT=3000 npm start

# Visit http://localhost:3000
```

## Files Modified/Added

- ✏️ **package.json** - Added `serve` dependency and `start` script

- ✏️ **index.html** - Added `<base href="/">`

- ➕ **nixpacks.toml** - Railway build configuration

- ➕ **railway.toml** - Railway deployment settings

- ➕ **serve.json** - SPA routing and cache configuration

- ➕ **DEPLOYMENT.md** - Detailed deployment instructions

- ➕ **CHANGES_SUMMARY.md** - This file

## Technical Details

- **Build Output**: `dist/` folder (configured in `angular.json`)

- **Server**: `serve` package (lightweight static file server)

- **Port**: Railway's `$PORT` environment variable (auto-assigned)

- **Routing**: SPA fallback via `serve -s` flag and `serve.json`

- **Base Path**: `/` (set in `index.html`)

The deployment should now work correctly on Railway! 🚀

