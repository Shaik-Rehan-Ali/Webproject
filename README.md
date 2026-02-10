# Sigma Institute Website

A professional, modern, and responsive website for an educational institution.

## Features

- **Fully Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Navigation**: Sticky navbar with smooth scrolling
- **Key Sections**:
  - Hero section with call-to-action buttons
  - Statistics showcase
  - About section with mission and vision
  - Programs overview (Undergraduate, Postgraduate, Research, Professional)
  - Admissions information with application process
  - Faculty showcase
  - Student testimonials
  - Contact information with map integration
  - Professional footer with quick links

## Structure

```
Sigma/
├── index.html           # Main HTML file
├── styles/
│   └── main.css        # All CSS styles
├── scripts/
│   └── main.js         # JavaScript functionality
├── assessts/           # Assets folder for images
│   ├── logo.png        # Institution logo
│   ├── campus.jpg      # Campus image
│   ├── hero-bg.jpg     # Hero background image
│   ├── faculty1-4.jpg  # Faculty member photos
│   └── [other images]
└── README.md           # This file
```

## How to Use

1. **Add Your Assets**: Upload your institution's images to the `assessts` folder:
   - `logo.png` - Your institution's logo
   - `hero-bg.jpg` - Hero section background image
   - `campus.jpg` - Campus/building photo
   - `faculty1.jpg`, `faculty2.jpg`, etc. - Faculty member photos

2. **Customize Content**: 
   - Open `index.html` and replace placeholder text with your institution's information
   - Update contact details, addresses, phone numbers
   - Modify program names and descriptions
   - Add your faculty members' names and credentials
   - Update statistics to match your institution

3. **Customize Colors**: 
   - Open `styles/main.css`
   - Modify CSS variables in the `:root` section to match your brand colors:
     ```css
     --primary-color: #2563eb;    /* Main brand color */
     --secondary-color: #1e40af;  /* Secondary color */
     --accent-color: #f59e0b;     /* Accent color */
     ```

4. **Open the Website**: 
   - Simply open `index.html` in any modern web browser
   - Or use a local server for better performance

## Customization Guide

### Changing Colors
Edit the CSS variables in [styles/main.css](styles/main.css#L11-L16)

### Adding More Programs
Add a new program card in the programs section of [index.html](index.html)

### Modifying Navigation
Update the navigation menu items in [index.html](index.html#L22-L29)

### Contact Form Integration
The form currently shows a notification. To send emails, integrate with a backend service:
- FormSpree
- EmailJS
- Your own backend API

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive features and animations
- **Google Fonts**: Poppins font family

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Lazy loading for images
- Intersection Observer for scroll animations
- Optimized CSS and JavaScript
- Minimal external dependencies

## Future Enhancements

Consider adding:
- Student portal login
- Online application system
- Event calendar
- News/blog section
- Photo gallery
- Video testimonials
- Live chat support

## License

This website template is free to use for educational institutions.

## Support

For questions or customization help, refer to the code comments in each file.

---

**Built with ❤️ for educational excellence**
