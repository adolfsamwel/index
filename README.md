# Tanzania Green Alliance - Website Documentation

## Project Overview
A professional, fully responsive website for Tanzania Green Alliance NGO built with HTML5, CSS3, and modern web standards.

## Website Structure

### Main Pages
1. **index.html** - Home page with hero section, impact metrics, programs, testimonials, and newsletter signup
2. **about.html** - About Us page with vision, mission, core values, strategic objectives, and board members
3. **projects.html** - Projects page showcasing environmental initiatives and donation information
4. **contact.html** - Contact page with contact form, office visit details, and contact information
5. **news-resources.html** - Hub for news and resource links

### News & Resources Sub-Pages
- **press-release.html** - Official press releases and announcements
- **media-centre.html** - Media resources, photos, videos, and branding materials
- **photo-video-gallery.html** - Visual gallery with image and video content
- **reports-publications.html** - Annual reports, research publications, and newsletters
- **events-calendar.html** - Upcoming and past events with registration

## Key Features

### Responsive Design
✅ **Mobile-First Approach** - Optimized for all devices
- Desktop (1024px+): Full layout with sidebars and multi-column grids
- Tablet (768px-1023px): Optimized column layouts and touch-friendly
- Mobile (480px-767px): Single column layout with improved readability
- Extra Small (<480px): Minimal padding, centered content, enlarged touch targets

### Professional Styling
✅ **Color Scheme**
- Primary Green: #1b5e20
- Secondary Green: #43a047
- Accent Green: #66bb6a
- Dark Background: #0b3d2e
- Light Background: #f6fbf7

✅ **Typography**
- Font Family: Poppins, Inter, Segoe UI (fallback)
- Responsive sizing for all heading levels
- Proper line-height for readability (1.75-1.8)

✅ **Components**
- Animated navigation with dropdown menus
- Impact cards with unique gradient backgrounds
- Hero sections with clear call-to-action buttons
- Professional cards with hover effects
- Consistent footer across all pages
- Optimized forms with focus states

### Accessibility Features
- Semantic HTML5 structure
- Proper heading hierarchy
- Focus-visible states for keyboard navigation
- Alt text for images (prepared)
- Proper form labeling
- ARIA-friendly dropdown menus

### Performance Optimizations
- CSS variables for maintainability
- Minimal JavaScript dependencies
- Optimized images (from Unsplash)
- Smooth transitions and animations
- Clean, minifiable CSS structure

## Page Details

### Home Page (index.html)
- Hero section with tagline and CTA buttons
- Highlights section (3-column accent cards)
- Mission cards (Environmental Protection, Sustainable Development, Community Empowerment)
- Impact metrics dashboard (500+ trees, 10K+ members, 1+ projects)
- Key programs showcase
- Support call-to-action section
- Latest updates section
- Testimonials section
- Partners section
- Newsletter subscription

### About Page (about.html)
- Who We Are section
- Vision & Mission cards
- Core Values (Sustainability, Community, Innovation, Integrity)
- Strategic Objectives (bulleted list)
- Board of Directors (4 key members)

### Projects Page (projects.html)
- Featured projects grid:
  - Tree Planting Initiative
  - Clean Energy Campaign
  - Plastic Recycling Program
  - Electronic Waste Management
- Why Donate section
- How to Donate section with CTA button

### Contact Page (contact.html)
- Contact info card (phone, email, location)
- WhatsApp support card with quick-action button
- Contact form (name, email, subject, message)
- Office visit information with hours and address

### News & Resources (news-resources.html)
- Overview section
- Link hub to sub-pages

### Press Release (press-release.html)
- Press release article template
- Media contact information
- Professional formatting

### Media Centre (media-centre.html)
- Photo gallery cards
- Video library section
- Logo/branding resources
- Media kit download

### Photo & Video Gallery (photo-video-gallery.html)
- Photo gallery with 4 sample images
- Video library with 2 video cards
- Responsive grid layout
- Image hover effects

### Reports & Publications (reports-publications.html)
- Annual reports section
- Research publications
- Newsletter archive
- Download functionality

### Events Calendar (events-calendar.html)
- Upcoming events with registration
- Past events archive
- Event details (date, location, description)
- Newsletter subscription

## CSS Structure

### File: style.css (22.8 KB)

#### CSS Sections
1. **CSS Variables** - Color scheme and shadow definitions
2. **Global Styles** - Base typography and selection
3. **Header & Navigation** - Animated logo and dropdown menus
4. **Hero Section** - Full-width banner with CTA buttons
5. **Containers & Grid** - Responsive layout system
6. **Cards** - Reusable card components with variants
7. **Buttons** - Interactive button styles with hover states
8. **Impact Cards** - Colored metric cards with gradients
9. **Accent Cards** - Featured content highlights
10. **Testimonials & Partners** - Quote and logo sections
11. **Footer** - Multi-column footer with links and social
12. **Newsletter** - Subscription form styling
13. **Press Release** - Article-specific styling
14. **Events** - Event card layouts
15. **Gallery** - Image gallery with hover captions
16. **Forms** - Input, textarea, and select styling
17. **Tables** - Responsive table layouts
18. **Utilities** - Helper classes
19. **Mobile Responsive** - Tablet media queries (@media 768px)
20. **Mobile Responsive** - Mobile media queries (@media 480px)

## Responsive Breakpoints

```css
@media (max-width: 768px) {
  /* Tablet optimizations */
  - Header stacking
  - Navigation wrapping
  - Single-column grid
  - Touch-friendly buttons
}

@media (max-width: 480px) {
  /* Mobile optimizations */
  - Minimal padding
  - Larger touch targets
  - Simplified typography
  - Full-width forms
  - Optimized images
}
```

## Navigation Structure

### Header
- Logo with animated gradient text
- Dropdown menus for main sections:
  - **Home** (5 internal links)
  - **About** (5 internal links)
  - **Projects** (3 internal links)
  - **News & Resources** (7 sub-page links)
- Direct link to Contact

### Footer
- Brand column with description
- Quick links column
- Contact info column with address
- Social media links column
- Copyright notice

## Best Practices Implemented

✅ Mobile-first responsive design
✅ Semantic HTML5 markup
✅ CSS Variables for maintainability
✅ Accessibility standards (WCAG 2.1)
✅ Performance optimization
✅ Cross-browser compatibility
✅ Professional color scheme
✅ Consistent branding
✅ Clear visual hierarchy
✅ Smooth animations and transitions
✅ Proper form validation UX
✅ SEO-friendly metadata

## Browser Support

- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Future Enhancements

- [ ] Add back-end form processing
- [ ] Implement video player functionality
- [ ] Add real donation system integration
- [ ] Create interactive map for office location
- [ ] Add search functionality
- [ ] Implement blog section
- [ ] Add multilingual support
- [ ] Create members login portal
- [ ] Add project tracking dashboard
- [ ] Implement email notifications

## File Structure

```
GREEN ALLIANCE/
├── index.html
├── about.html
├── projects.html
├── contact.html
├── news-resources.html
├── press-release.html
├── media-centre.html
├── photo-video-gallery.html
├── reports-publications.html
├── events-calendar.html
├── style.css
└── README.md (this file)
```

## Contact Information

**Tanzania Green Alliance**
- Phone: +255 748 084 549
- Email: info@tanzaniagreenalliance.org
- Location: Dodoma, Tanzania

---

**Last Updated:** April 17, 2026
**Website Version:** 1.0
**Status:** Complete & Responsive ✅
