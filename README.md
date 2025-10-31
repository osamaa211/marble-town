# Marbletown - Premium Turkish Marble & Travertine Website

A lightweight, responsive website for Marbletown, a premium Turkish marble and travertine supplier based in Istanbul.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI**: Clean, professional design with marble-themed color scheme
- **Interactive Elements**: Smooth scrolling, mobile menu, contact form
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Fast Loading**: Optimized images and minimal dependencies

## File Structure

\`\`\`
marbletown-website/
├── index.html          # Main website file
└── README.md          # Documentation
\`\`\`

## Deployment Instructions

### Option 1: Static Hosting Services

**Vercel (Recommended)**
1. Upload the files to a GitHub repository
2. Connect your GitHub account to Vercel
3. Deploy directly from the repository

**Netlify**
1. Drag and drop the `index.html` file to Netlify
2. Your site will be live instantly

**GitHub Pages**
1. Create a new repository
2. Upload `index.html`
3. Enable GitHub Pages in repository settings

### Option 2: Traditional Web Hosting

1. Upload `index.html` to your web hosting provider's public folder
2. Rename to `index.html` if needed
3. Your site will be accessible via your domain

### Option 3: Local Testing

1. Open `index.html` directly in your web browser
2. Or use a local server:
   \`\`\`bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   \`\`\`

## Customization

### Colors
The website uses CSS custom properties for easy color customization:
- `--marble-dark`: Main dark background
- `--marble-gray`: Secondary background
- `--marble-gold`: Accent color (gold)
- `--marble-light`: Text color
- `--marble-medium`: Border colors

### Content
- Update contact information in the contact section
- Replace product images with your own marble samples
- Modify company information in the about section

### Images
All images are currently using Unsplash URLs. For production:
1. Download and optimize your own images
2. Replace the Unsplash URLs with your image paths
3. Ensure images are properly compressed for web

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance

- Lightweight: Single HTML file under 50KB
- Fast loading: Optimized CSS and minimal JavaScript
- Mobile-first: Responsive design principles

## Contact

For questions about this website template, please contact the development team.
