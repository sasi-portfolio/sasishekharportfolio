# SasiShekhar Thapa - Static Portfolio Website

A modern, responsive portfolio website built as a static site that can be hosted for free on GitHub Pages. Features an admin panel for content management using localStorage.

## 🌟 Features

- **Static Site**: No backend required, perfect for free hosting
- **Admin Panel**: Full content management system with localStorage
- **Responsive Design**: Works on all devices
- **Blog System**: Create and manage blog posts
- **Project Showcase**: Organize projects by category
- **Research Publications**: Highlight research work
- **Contact Form**: Email integration via mailto links
- **Free Hosting**: Ready for GitHub Pages deployment

## 🚀 Quick Start

### Local Development

1. **Clone the repository**:
```bash
git clone https://github.com/yourusername/sasiportfolio.git
cd sasiportfolio
```

2. **Serve locally** (choose one):
```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have it installed)
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. **Open your browser**:
   - Portfolio: `http://localhost:8000`
   - Admin Panel: `http://localhost:8000/admin-login.html`

### Admin Access

- **Username**: `admin`
- **Password**: `admin123`

> ⚠️ **Important**: Change the admin password in `admin-login.html` before deploying!

## 📁 Project Structure

```
sasiportfolio/
├── index.html              # Main entry point
├── sasi.html               # Portfolio website
├── admin-login.html        # Admin authentication
├── admin-dashboard.html    # Content management panel
├── js/
│   └── data-manager.js    # Data management system
├── data/
│   ├── profile.json       # Profile information
│   ├── blogs.json         # Blog posts
│   ├── projects.json      # Projects
│   └── research.json      # Research works
├── public/
│   └── uploads/           # Image uploads
└── .github/
    └── workflows/
        └── deploy.yml     # GitHub Pages deployment
```

## 🎨 Customization

### Updating Content

1. **Via Admin Panel** (Recommended):
   - Login to admin panel
   - Add/edit content through the interface
   - Changes are saved to localStorage

2. **Via JSON Files**:
   - Edit files in the `data/` directory
   - Update `profile.json`, `blogs.json`, `projects.json`, `research.json`

### Changing Admin Password

Edit `admin-login.html` and update these lines:
```javascript
const ADMIN_USERNAME = 'admin';
const ADMIN_PASSWORD = 'your-new-password';
```

### Styling

The website uses CSS variables for easy theming. Main colors are defined in the `:root` section of `sasi.html`.

## 🚀 Deployment

### GitHub Pages (Free)

1. **Push to GitHub**:
```bash
   git add .
   git commit -m "Initial static portfolio"
   git push origin main
   ```

2. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch
   - Your site will be available at `https://yourusername.github.io/sasiportfolio`

### Other Hosting Options

This static site works with any static hosting service:
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your GitHub repository
- **Firebase Hosting**: Use Firebase CLI
- **AWS S3**: Upload files to S3 bucket

## 🔧 Technical Details

### Data Management

- **Storage**: Uses localStorage for admin panel data persistence
- **Fallback**: Falls back to JSON files if localStorage is unavailable
- **Export/Import**: Admin panel includes data export functionality

### Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### Performance

- No external dependencies (except CDN fonts/icons)
- Optimized images
- Minimal JavaScript footprint
- Fast loading times

## 📝 Content Management

### Adding Blog Posts

1. Login to admin panel
2. Go to "Blog Posts" section
3. Click "Add New Blog"
4. Fill in title, description, content
5. Set status (published/draft)
6. Save

### Managing Projects

1. Go to "Projects" section
2. Add projects with categories:
   - Buildings
   - Roads
   - Academic
3. Upload images (stored locally)

### Research Works

1. Go to "Research" section
2. Add research publications
3. Include tags for categorization
4. Add detailed content

## 🛠️ Troubleshooting

### Admin Panel Not Working

- Check browser console for errors
- Ensure JavaScript is enabled
- Clear localStorage and try again

### Images Not Loading

- Check file paths in JSON files
- Ensure images are in the correct directory
- Use relative paths (e.g., `aboutmesasi.png`)

### Contact Form Issues

- Contact form uses mailto links
- Requires email client to be configured
- Works best with desktop email applications

## 📄 License

MIT License - feel free to use this template for your own portfolio!

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue on GitHub
- Email: sasishekharthapa@gmail.com

---

**Made with ❤️ for SasiShekhar Thapa**