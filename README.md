[README.md](https://github.com/user-attachments/files/22635435/README.md)
# Daily Task Tracker - Landing Page

A modern, responsive landing page for the Daily Task Tracker app with a prominent download button that redirects users to the Google Play Store.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, gradient-based design with smooth animations
- **Download Button**: Prominent Google Play Store download button with hover effects
- **Accessibility**: Keyboard navigation and focus indicators
- **Performance**: Optimized with smooth scrolling and intersection observer animations

## Files Structure

```
├── index.html          # Main HTML file
├── styles.css          # CSS styling and responsive design
├── script.js           # JavaScript functionality for download button
└── README.md           # This file
```

## Deployment to GitHub Pages

To deploy this landing page to your GitHub Pages site (dugyalaanoop-prog.github.io):

1. **Upload files to your GitHub repository**:
   - Go to your GitHub repository: `dugyalaanoop-prog`
   - Upload `index.html`, `styles.css`, and `script.js` to the root directory
   - Commit the changes

2. **Enable GitHub Pages** (if not already enabled):
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Save the settings

3. **Access your site**:
   - Your site will be available at: `https://dugyalaanoop-prog.github.io/`
   - The download button will redirect to: `https://play.google.com/store/apps/details?id=com.adugyala.dailytasktracker`

## Customization

### Changing the App Store URL

To change the Google Play Store URL, edit the `playStoreUrl` variable in `script.js`:

```javascript
const playStoreUrl = 'https://play.google.com/store/apps/details?id=YOUR_APP_ID';
```

### Updating App Information

- **App Name**: Change the title and headings in `index.html`
- **Features**: Update the feature items in the features grid
- **Colors**: Modify the gradient and color scheme in `styles.css`
- **Content**: Update the hero subtitle and descriptions

### Adding Analytics

The code includes optional Google Analytics tracking. To enable it:

1. Add Google Analytics script to the `<head>` section of `index.html`
2. The download button clicks will automatically be tracked

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- **Lazy Loading**: Images and animations load when needed
- **Smooth Animations**: CSS transitions and transforms for better UX
- **Optimized Fonts**: Google Fonts with preconnect for faster loading
- **Responsive Images**: Scalable design for all screen sizes

## License

This project is open source and available under the [MIT License](LICENSE).

