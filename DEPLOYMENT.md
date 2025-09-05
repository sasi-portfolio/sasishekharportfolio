# 🚀 Deployment Guide - Static Portfolio Website

## Quick Deployment to GitHub Pages (Free)

### Step 1: Prepare Your Repository

1. **Initialize Git** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial static portfolio setup"
   ```

2. **Create GitHub Repository**:
   - Go to [GitHub](https://github.com)
   - Click "New repository"
   - Name it `sasiportfolio` (or your preferred name)
   - Make it public (required for free GitHub Pages)
   - Don't initialize with README (we already have one)

3. **Connect Local Repository**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/sasiportfolio.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Enable GitHub Pages

1. **Go to Repository Settings**:
   - Navigate to your repository on GitHub
   - Click "Settings" tab

2. **Configure Pages**:
   - Scroll down to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch
   - Select "/ (root)" folder
   - Click "Save"

3. **Wait for Deployment**:
   - GitHub will build and deploy your site
   - This usually takes 2-10 minutes
   - You'll see a green checkmark when ready

4. **Access Your Site**:
   - Your site will be available at: `https://YOUR_USERNAME.github.io/sasiportfolio`
   - Admin panel: `https://YOUR_USERNAME.github.io/sasiportfolio/admin-login.html`

### Step 3: Customize Before Deployment

**⚠️ Important Security Steps:**

1. **Change Admin Password**:
   - Edit `admin-login.html`
   - Update these lines:
   ```javascript
   const ADMIN_USERNAME = 'admin';
   const ADMIN_PASSWORD = 'your-secure-password-here';
   ```

2. **Update Contact Information**:
   - Edit `data/profile.json`
   - Update email, phone, location, etc.

3. **Add Your Content**:
   - Edit `data/blogs.json` for blog posts
   - Edit `data/projects.json` for projects
   - Edit `data/research.json` for research works

## Alternative Hosting Options

### Netlify (Free)

1. **Drag & Drop**:
   - Go to [Netlify](https://netlify.com)
   - Drag your project folder to the deploy area
   - Your site will be live instantly

2. **Git Integration**:
   - Connect your GitHub repository
   - Automatic deployments on every push

### Vercel (Free)

1. **Import Project**:
   - Go to [Vercel](https://vercel.com)
   - Import your GitHub repository
   - Deploy automatically

### Firebase Hosting (Free)

1. **Install Firebase CLI**:
   ```bash
   npm install -g firebase-tools
   ```

2. **Initialize Project**:
   ```bash
   firebase init hosting
   ```

3. **Deploy**:
   ```bash
   firebase deploy
   ```

## Local Development

### Using Python (Built-in)

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

### Using Node.js

```bash
# Install serve globally
npm install -g serve

# Serve the site
serve .
```

### Using PHP

```bash
php -S localhost:8000
```

## Custom Domain (Optional)

### GitHub Pages with Custom Domain

1. **Add Custom Domain**:
   - In repository Settings > Pages
   - Add your domain in "Custom domain" field
   - Create `CNAME` file with your domain

2. **DNS Configuration**:
   - Add CNAME record: `www` → `YOUR_USERNAME.github.io`
   - Add A records for apex domain:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`

## Troubleshooting

### Common Issues

1. **Site Not Loading**:
   - Check repository is public
   - Verify Pages is enabled
   - Wait for deployment to complete

2. **Admin Panel Not Working**:
   - Ensure JavaScript is enabled
   - Check browser console for errors
   - Clear localStorage and try again

3. **Images Not Loading**:
   - Use relative paths in JSON files
   - Ensure images are in correct directories
   - Check file permissions

4. **Contact Form Issues**:
   - Contact form uses mailto links
   - Requires email client configuration
   - Test with different email clients

### Performance Optimization

1. **Image Optimization**:
   - Compress images before uploading
   - Use WebP format when possible
   - Optimize for web delivery

2. **Caching**:
   - GitHub Pages automatically handles caching
   - Use version numbers for cache busting

## Security Considerations

1. **Admin Access**:
   - Change default password before deployment
   - Use strong, unique passwords
   - Consider IP restrictions for admin access

2. **Data Protection**:
   - Admin data is stored in localStorage
   - Clear browser data when using public computers
   - Regular backups recommended

## Maintenance

### Regular Updates

1. **Content Updates**:
   - Use admin panel for regular updates
   - Export data periodically for backup

2. **Security Updates**:
   - Monitor for security advisories
   - Update dependencies if any are added

3. **Performance Monitoring**:
   - Use Google PageSpeed Insights
   - Monitor Core Web Vitals
   - Optimize based on recommendations

## Support

- **GitHub Issues**: Create issues for bugs or feature requests
- **Email**: sasishekharthapa@gmail.com
- **Documentation**: Check README.md for detailed information

---

**Your static portfolio is now ready for free hosting! 🎉**
