# Ahmed Mokhtar - Interactive Portfolio Website

A modern, fully interactive portfolio website showcasing Ahmed Mokhtar's professional experience and skills with engaging animations and interactive elements.

## ✨ Features

### Interactive Elements
- **Animated Typing Effect**: Dynamic text animation in hero section
- **Smooth Scrolling Navigation**: Sticky navbar with active section highlighting
- **Dark/Light Theme Toggle**: Switch between themes with persistent storage
- **Expandable Sections**: Click to expand experience and project details
- **Animated Counters**: Statistics animate when scrolled into view
- **Floating Tech Cards**: Animated cards in hero section
- **Interactive Skill Tags**: Hover effects on skill tags
- **Scroll Animations**: Elements fade in as you scroll
- **Mobile Responsive Menu**: Hamburger menu for mobile devices

### Sections
1. **Hero Section**: Animated introduction with typing effect
2. **About**: Personal summary with animated statistics
3. **Skills**: Interactive skill cards organized by category
4. **Experience**: Timeline view with expandable details
5. **Projects**: Project cards with expandable information
6. **Contact**: Contact form and social links

### Technical Features
- **Responsive Design**: Works perfectly on all devices
- **Dark Mode**: Toggle between light and dark themes
- **Smooth Animations**: CSS and JavaScript animations throughout
- **Performance Optimized**: Efficient code with Intersection Observer API
- **Accessible**: Semantic HTML and ARIA labels
- **Print-Friendly**: Optimized styles for printing

## 📁 Files

- `index.html` - Main HTML structure
- `styles.css` - All styling with CSS variables for theming
- `script.js` - Interactive JavaScript functionality
- `Ahmed-cv.pdf` - PDF version of the CV (to be added)

## 🚀 Setup

1. Place the compiled PDF file (`Ahmed-cv.pdf`) in this directory
2. Open `index.html` in a web browser
3. Or serve it using a local web server:
   ```bash
   # Using Python
   python3 -m http.server 8000
   
   # Using Node.js
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```

## 🎨 Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    /* ... */
}
```

### Typing Animation Text
Edit the `typingTexts` array in `script.js`:
```javascript
const typingTexts = [
    'DevOps Engineer',
    'Cloud Architect',
    // Add your own...
];
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🌐 Deployment

This website can be easily deployed to:
- **GitHub Pages**: Just push to a repository and enable Pages
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your repository
- **Any static hosting service**

## 📝 Notes

- The contact form uses `mailto:` links to open the default email client
- Theme preference is saved in localStorage
- All animations use CSS transforms for better performance
- The website is fully self-contained (no external dependencies except Font Awesome CDN)

## 🔧 Dependencies

- **Font Awesome 6.4.0** (via CDN) - For icons
- **Google Fonts - Roboto** (via CDN) - For typography

## 📄 License

Personal portfolio website - All rights reserved.
