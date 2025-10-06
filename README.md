# SIRAAT - Landing Website

A modern, responsive landing website for the SIRAAT Islamic prayer companion app.

## Features

- **Modern Design**: Clean, Islamic-inspired design with beautiful animations
- **Responsive**: Works perfectly on mobile, tablet, and desktop
- **Fast Loading**: Optimized for performance with static hosting
- **SEO Ready**: Proper meta tags and semantic HTML
- **App Showcase**: Beautiful display of app screenshots and features

## Sections

- **Hero**: Compelling introduction with app download buttons
- **Features**: Six key features with icons and descriptions
- **Screenshots**: App screenshots with descriptions
- **Download**: App Store download section (Android coming soon)
- **Contact**: Support and social media links

## Deployment to Render

1. **Connect Repository**: Link this GitHub repository to Render
2. **Create Static Site**: Choose "Static Site" service
3. **Configure**:
   - Build Command: `echo "No build required"`
   - Publish Directory: `.` (root)
4. **Deploy**: Render will automatically deploy your site

The `render.yaml` file is included for easy configuration.

## Customization

- **App Store Link**: Update the iOS download button link in `index.html`
- **Contact Info**: Update email and social media links in the contact section
- **Colors**: Modify CSS variables in `styles.css` for different color schemes
- **Content**: Update text content in `index.html` as needed

## File Structure

```
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript for interactivity
├── render.yaml         # Render deployment configuration
├── app-reference/      # App screenshots and assets
└── README.md           # This file
```

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Font Awesome icons
- Google Fonts (Inter)
- Responsive design principles

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)
