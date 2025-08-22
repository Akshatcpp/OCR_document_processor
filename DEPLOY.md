# Deployment Guide

## Quick Deploy to Vercel

### Option 1: Deploy via Vercel Dashboard

1. **Push to GitHub/GitLab/Bitbucket**
   - Create a new repository
   - Push your code to the repository

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your repository
   - Vercel will automatically detect it as a Vite project

3. **Configure Build Settings** (Usually auto-detected)
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

4. **Deploy**
   - Click "Deploy"
   - Your app will be live at `https://your-project-name.vercel.app`

### Option 2: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel
   ```
   - Follow the prompts
   - Your app will be deployed automatically

### Option 3: Deploy Button

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=YOUR_GITHUB_REPO_URL)

## Environment Variables

If you need to add environment variables for OCR API integration:

1. Go to your Vercel project dashboard
2. Navigate to Settings → Environment Variables
3. Add your variables (e.g., `VITE_OCR_API_KEY`)

## Custom Domain

1. Go to your Vercel project dashboard
2. Navigate to Settings → Domains
3. Add your custom domain
4. Follow DNS configuration instructions

## Build Optimization

The project is already configured with:
- ✅ Vite for fast builds
- ✅ TypeScript for type safety
- ✅ Code splitting for optimal loading
- ✅ SPA routing configuration in `vercel.json`

## Troubleshooting

### Build Fails
- Check that all dependencies are properly installed
- Ensure TypeScript compiles without errors: `npm run lint`

### Routes Not Working
- The `vercel.json` file should handle SPA routing
- Ensure all routes redirect to `/index.html`

### Performance Issues
- The app uses React Query for caching
- Images are optimized automatically by Vercel
- Consider adding more aggressive caching headers if needed

## Other Deployment Platforms

### Netlify
1. Connect your repository to Netlify
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Add `_redirects` file: `/* /index.html 200`

### GitHub Pages
1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts: `"deploy": "gh-pages -d dist"`
3. Run: `npm run build && npm run deploy`

### Docker
```dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
