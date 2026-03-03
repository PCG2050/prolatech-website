# Azure Static Web Apps Deployment Instructions

## Your website is ready to deploy from the clean `deploy/` folder

### Files included:
- All HTML pages (index.html, about.html, services.html, etc.)
- bundle/ folder (CSS, JS)
- img/ folder (images)
- favicon/ folder
- staticwebapp.config.json (routing configuration)

### Option 1: Get New Deployment Token
1. Go to Azure Portal: https://portal.azure.com
2. Navigate to your Static Web App resource
3. Go to Settings > Deployment tokens
4. Copy the deployment token
5. Run: swa deploy --app-location ./ --output-location ./ --deployment-token YOUR_NEW_TOKEN --env production

### Option 2: Deploy via GitHub Actions (Recommended)
1. Push your code to GitHub
2. Azure will automatically deploy via GitHub Actions workflow

### Option 3: Deploy via Azure Portal
1. Go to your Static Web App in Azure Portal
2. Use the "Deploy" option
3. Upload the contents of this deploy/ folder

### The Key Fix Applied:
The staticwebapp.config.json file now properly excludes HTML files from navigation fallback,
allowing all your pages (about.html, blog.html, etc.) to be served directly instead of
getting caught by the fallback route which caused 404 errors.

### Config Applied:
```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/*.html", "/*.css", "/*.js", "/*.png", "/*.jpg", "/*.gif", "/*.ico", "/*.svg"]
  }
}
```

This ensures:
- All HTML files are served directly
- Only non-existent routes fall back to index.html
- Static assets are properly served
