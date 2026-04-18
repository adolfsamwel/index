# Tanzania Green Alliance Website - Technical Guide

## Color Variables Reference

```css
:root {
  --primary: #1b5e20;      /* Main Green */
  --secondary: #43a047;    /* Medium Green */
  --accent: #66bb6a;       /* Light Green */
  --dark: #0b3d2e;         /* Dark Green Background */
  --light: #f6fbf7;        /* Light Background */
  --white: #ffffff;        /* White */
  --text: #2e2e2e;         /* Text Color */
  --shadow: 0 8px 25px rgba(0,0,0,0.08);
  --shadow-hover: 0 12px 35px rgba(0,0,0,0.12);
}
```

---

## Responsive Breakpoints

### Mobile First Approach

| Device | Width | Breakpoint | Grid Columns | Adjustments |
|--------|-------|-----------|--------------|-------------|
| Mobile | 320-480px | @media (max-width: 480px) | 1 | Full width, stacked nav |
| Tablet | 481-768px | @media (max-width: 768px) | 1-2 | Flexible, wrapped nav |
| Laptop | 769px+ | Default | 2-4 | Full layout |

### Font Size Adjustments

| Element | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| h1 | 2.5-3rem | 1.8rem | 1.5rem |
| h2 | 1.8rem | 1.4rem | 1.2rem |
| h3 | 1.3rem | 1.1rem | 1rem |
| p | 1rem | 0.95rem | 0.95rem |
| button | 1rem | 0.95rem | 0.9rem |

---

## Component Structure

### Navigation

```html
<header>
  <div class="logo">
    <h1>Tanzania Green Alliance 🌱</h1>
  </div>
  <nav>
    <div class="dropdown">
      <a href="#" class="dropbtn">Menu <span class="arrow">▼</span></a>
      <div class="dropdown-content">
        <a href="#section">Link</a>
      </div>
    </div>
  </nav>
</header>
```

**Features:**
- Animated dropdown arrows (hidden by default)
- Hover/focus-within activation
- Keyboard accessible
- Mobile-friendly collapse

### Hero Section

```html
<section class="hero">
  <div>
    <h1>Page Title</h1>
    <p>Descriptive subtitle</p>
    <div class="hero-actions">
      <button class="btn">Action 1</button>
      <button class="btn">Action 2</button>
    </div>
  </div>
</section>
```

**Features:**
- Full viewport height on desktop
- Reduced on mobile
- Centered content
- Multiple CTA buttons

### Card Component

```html
<div class="grid">
  <div class="card">
    <img src="image.jpg" alt="Description">
    <h3>Title</h3>
    <p>Content</p>
    <button class="btn">Action</button>
  </div>
</div>
```

**Features:**
- Responsive grid (1-4 columns)
- Hover lift effect
- Flexible height
- Shadow effects

### Impact Card (Variant)

```html
<div class="card impact-card impact-card--forest">
  <h3>500+</h3>
  <p>Trees Planted</p>
</div>
```

**Variants:**
- `impact-card--forest` - Forest green
- `impact-card--community` - Community green
- `impact-card--projects` - Projects green
- `impact-card--service` - Service green

### Footer

```html
<footer class="site-footer">
  <div class="footer-inner container">
    <div class="footer-column">
      <h3>Title</h3>
      <p>Content</p>
      <ul>
        <li><a href="#">Link</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 Tanzania Green Alliance</p>
  </div>
</footer>
```

**Features:**
- 4-column layout on desktop
- 1-column on mobile
- Multi-section support
- Social links

---

## Form Styling

### Input Elements

```html
<form>
  <label for="field">Label</label>
  <input type="text" id="field" required>
  <textarea name="message" rows="6"></textarea>
  <button type="submit" class="btn">Submit</button>
</form>
```

**Features:**
- Consistent padding (12px)
- Focus states with box-shadow
- Full-width on mobile
- Proper label association

---

## Button Styles

### Primary Button
```html
<button class="btn">Click Me</button>
```
- Green background
- White text
- Hover lift effect
- Full width on mobile

### Button Variants
- `.btn` - Primary button
- `.btn-secondary` - Secondary style
- Form buttons automatically inherit `.btn` styling

---

## Typography Hierarchy

### Heading Sizes

**h1** (Main page title)
- Desktop: 2.5-3rem
- Mobile: 1.5rem
- Weight: 700
- Color: Primary green

**h2** (Section heading)
- Desktop: 1.8rem
- Mobile: 1.2rem
- Weight: 700
- Color: Inherit

**h3** (Card/subsection title)
- Desktop: 1.3rem
- Mobile: 1rem
- Weight: 600
- Color: Primary green on cards

**p** (Body text)
- Desktop: 1rem
- Mobile: 0.95rem
- Line-height: 1.75-1.8
- Color: #454545

---

## Grid System

### Responsive Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}
```

**Behavior:**
- Desktop (1920px): 4 columns
- Tablet (1024px): 2-3 columns
- Mobile (480px): 1 column
- Auto-responsive with `auto-fit`

---

## Spacing System

### Margin & Padding

```
Small: 10px (8-12px)
Medium: 20px (15-25px)
Large: 30px (25-40px)
XLarge: 50px (40-60px)
```

### Section Padding
- Desktop: `50px 8%`
- Tablet: `40px 5%`
- Mobile: `30px 5%`

---

## Shadow Effects

### Subtle Shadow
```css
box-shadow: 0 8px 25px rgba(0,0,0,0.08);
```
Used for: Cards, containers

### Hover Shadow
```css
box-shadow: 0 12px 35px rgba(0,0,0,0.12);
```
Used for: Card hover, interactive elements

---

## Transitions & Animations

### Standard Transition
```css
transition: all 0.25s ease;
```
Used for: Button hover, color changes

### Smooth Transition
```css
transition: transform 0.35s ease, box-shadow 0.35s ease;
```
Used for: Card hover (lift effect)

### Logo Animation
```css
animation: logoGlow 3s ease-in-out infinite, colorShift 5s ease-in-out infinite;
```
Continuous glow and color shift

---

## Utility Classes

### Text Alignment
```html
<div class="text-center">Centered text</div>
<div class="text-right">Right aligned</div>
```

### Spacing
```html
<div class="mt-10">Margin top 10px</div>
<div class="mt-20">Margin top 20px</div>
<div class="mb-10">Margin bottom 10px</div>
<div class="mb-20">Margin bottom 20px</div>
<div class="p-20">Padding 20px</div>
```

### Highlights
```html
<span class="highlight">Highlighted text</span>
<p class="subtle-text">Subtle grey text</p>
```

---

## Special Components

### Press Release
```html
<article class="press-release">
  <h2>Title</h2>
  <p class="date">Date, Location</p>
  <p>Content...</p>
</article>
```

### Event Card
```html
<div class="card">
  <h3>Event Name</h3>
  <p><strong>Date:</strong> Date<br>
     <strong>Location:</strong> Location</p>
  <button class="btn">Register</button>
</div>
```

### Gallery Item
```html
<div class="gallery-item">
  <img src="image.jpg" alt="Description">
  <div class="gallery-item-caption">
    <h4>Title</h4>
    <p>Description</p>
  </div>
</div>
```

---

## Mobile-First Strategy

### Development Order
1. Design for mobile (320px)
2. Add mobile styles
3. Add tablet breakpoint (768px)
4. Add desktop enhancements

### Mobile Considerations
- Touch targets minimum 44px
- Single column by default
- Stack navigation vertically
- Full-width forms and buttons
- Larger font sizes for readability
- Simplified layouts
- Thumb-friendly button placement

---

## Browser Compatibility

### CSS Features Used
- CSS Grid ✅
- CSS Flexbox ✅
- CSS Variables ✅
- Box-shadow ✅
- Transforms ✅
- Transitions ✅
- Media Queries ✅
- Gradients ✅

### Supported Browsers
- Chrome 89+
- Firefox 87+
- Safari 14+
- Edge 89+
- Mobile browsers (iOS Safari 14+, Chrome Mobile)

---

## Performance Tips

### CSS Optimization
- Use CSS Variables for colors
- Combine related properties
- Use shorthand notation
- Minimize media queries
- Use class selectors (more efficient)

### Image Optimization
- Use external image URLs (Unsplash)
- Specify dimensions
- Use descriptive alt text
- Consider WebP format

### JavaScript
- Minimal JS (mostly CSS-based effects)
- Event listeners for dropdowns
- No external frameworks required
- Pure HTML/CSS/JS approach

---

## Common Customizations

### Change Primary Color
```css
:root {
  --primary: #new-color; /* Change this */
  --secondary: #lighter-shade;
  --accent: #lightest-shade;
}
```

### Adjust Spacing
```css
section {
  padding: 60px 10%; /* Increase padding */
}
```

### Modify Grid Columns
```css
.grid {
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}
```

### Change Font Family
```css
* {
  font-family: 'Your Font', sans-serif;
}
```

---

## Troubleshooting Guide

### Navigation not working
- Check dropdown-content visibility
- Verify focus-within styles
- Test hover state

### Grid not responsive
- Verify grid-template-columns
- Check auto-fit settings
- Test media query breakpoints

### Mobile layout broken
- Check viewport meta tag
- Verify media query syntax
- Test on actual mobile device

### Colors not displaying
- Check CSS variables
- Verify hex color values
- Check z-index for overlays

---

## Support & Maintenance

### Regular Tasks
- [ ] Update content
- [ ] Check links
- [ ] Update social media links
- [ ] Monitor performance
- [ ] Test responsive design

### Monthly Tasks
- [ ] Update news/events
- [ ] Review analytics
- [ ] Check for broken links
- [ ] Update social media

### Quarterly Tasks
- [ ] Review design
- [ ] Update gallery images
- [ ] Check SEO performance
- [ ] Test forms

---

## Additional Resources

- **Google Fonts:** https://fonts.google.com/
- **Color Palette:** https://colorhexa.com/
- **Responsive Test:** https://responsivedesignchecker.com/
- **CSS Validator:** https://jigsaw.w3.org/css-validator/
- **HTML Validator:** https://validator.w3.org/

---

**Website Version:** 1.0
**Last Updated:** April 17, 2026
**Maintainer:** Development Team
**Status:** Production Ready ✅
