# Responsive Navigation Bar

A modern, responsive navigation bar built with Bootstrap 5 that automatically collapses into a hamburger menu on smaller screens.

## Features

- **Fully Responsive**: Adapts to all screen sizes from mobile to desktop
- **Hamburger Menu**: Collapses navigation links into a hamburger menu on mobile devices
- **Smooth Scrolling**: Smooth scroll animation when clicking navigation links
- **Active Link Highlighting**: Automatically highlights the current section in the navigation
- **Dropdown Menu**: Includes a dropdown menu with additional navigation options
- **Modern Design**: Clean, professional design with hover effects and animations
- **Bootstrap 5**: Built with the latest Bootstrap framework
- **Font Awesome Icons**: Includes beautiful icons for enhanced visual appeal

## Structure

```
Responsive Navigation Bar/
├── index.html          # Main HTML file with navigation structure
├── styles.css          # Custom CSS for styling and responsiveness
├── script.js           # JavaScript for interactive functionality
└── README.md           # Project documentation
```

## Navigation Sections

The navigation bar includes links to the following sections:

- **Home**: Landing section with welcome message
- **About**: Information about the website/company
- **Services**: Services offered with card layout
- **Portfolio**: Portfolio/work showcase section
- **More** (Dropdown):
  - Blog
  - Testimonials
  - FAQ
- **Contact**: Contact information and call-to-action

## Responsive Breakpoints

The navigation bar adapts to different screen sizes:

- **Desktop (≥992px)**: Full horizontal navigation bar
- **Tablet (768px - 991px)**: Horizontal bar with adjusted spacing
- **Mobile (<768px)**: Collapsed hamburger menu

## Key Features Explained

### 1. Bootstrap Navbar Component
- Uses Bootstrap's `navbar-expand-lg` class for responsive behavior
- `navbar-toggler` creates the hamburger menu button
- `collapse navbar-collapse` handles the collapsible content

### 2. Smooth Scrolling
- JavaScript handles smooth scrolling between sections
- Accounts for fixed navbar height when scrolling
- Automatically closes mobile menu after navigation

### 3. Active Link Detection
- Scroll spy functionality highlights current section
- Updates navigation state based on scroll position
- Visual indicator shows active section

### 4. Mobile Optimization
- Touch-friendly navigation elements
- Proper spacing and sizing for mobile devices
- Backdrop blur effect for modern appearance

## Customization

### Colors
The primary color scheme uses Bootstrap's primary blue. To customize:

```css
:root {
    --bs-primary: #your-color;
}
```

### Brand Logo
Update the navbar brand in `index.html`:

```html
<a class="navbar-brand fw-bold" href="#home">
    <i class="fas fa-your-icon me-2"></i>Your Brand
</a>
```

### Navigation Links
Add or modify navigation links in the `navbar-nav` section:

```html
<li class="nav-item">
    <a class="nav-link" href="#your-section">
        <i class="fas fa-your-icon me-1"></i>Your Link
    </a>
</li>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Dependencies

- **Bootstrap 5.3.2**: CSS framework for responsive design
- **Font Awesome 6.4.0**: Icon library
- **Modern browsers**: ES6+ JavaScript support

## Getting Started

1. Clone or download the project files
2. Open `index.html` in a web browser, or
3. Serve the files using a local server:
   ```bash
   python -m http.server 8000
   ```
4. Navigate to `http://localhost:8000`

## Performance

- Optimized CSS with minimal custom styles
- Efficient JavaScript with event delegation
- CDN-hosted dependencies for fast loading
- Smooth animations with CSS transitions

## Accessibility

- Proper ARIA labels for screen readers
- Keyboard navigation support
- High contrast ratios for text
- Semantic HTML structure

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to submit issues and enhancement requests!

---

**Note**: This navigation bar is designed to be easily integrated into any website project. Simply copy the HTML structure and include the CSS and JavaScript files.
