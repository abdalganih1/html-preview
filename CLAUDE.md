# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a collection of static HTML files showcasing Arabic (RTL) skincare/beauty website templates. All files are self-contained with inline CSS and JavaScript.

## Repository Structure

- **Gallery System**: `gallery.html` - An index page that displays all HTML templates in a visual grid
- **Templates**: Multiple standalone HTML files, each representing a complete website design:
  - `القالب الاول.html` - LumiSkin template (modern glassmorphism design)
  - `skincare-website.html` - Lumière template (luxury skincare brand)
  - Additional templates may be present

## Key Characteristics

### Language & Direction
- All content is in Arabic
- Uses `dir="rtl"` (right-to-left text direction)
- Font: Primarily 'Tajawal' web font from Google Fonts

### Architecture Pattern
Each HTML template follows a **monolithic single-file architecture**:
- All CSS is embedded in `<style>` tags within `<head>`
- All JavaScript is embedded in `<script>` tags before `</body>`
- No external dependencies except:
  - Google Fonts (Tajawal)
  - Unsplash images via CDN URLs

### Common Template Structure
1. **Navigation**: Fixed header with glassmorphism/blur effects
2. **Hero Section**: Full-height landing section with gradient backgrounds
3. **Features/Products Section**: Grid-based card layouts
4. **About Section**: Company information with statistics
5. **Testimonials**: Customer reviews
6. **Contact Section**: Contact form and information
7. **Footer**: Multi-column footer with links
8. **Modals**: Product detail overlays (where applicable)

## Common Development Tasks

### Viewing Templates
Simply open any HTML file in a web browser. The `gallery.html` file provides a convenient overview of all templates.

### Adding New Templates to Gallery
Edit `gallery.html` and add the filename to the `htmlFiles` array around line 110:
```javascript
const htmlFiles = [
    "1.html",
    "skincare-website.html",
    "your-new-file.html"  // Add here
];
```

### Modifying Templates
Since all templates are self-contained:
1. Open the HTML file in any text editor
2. Edit CSS in the `<style>` section
3. Edit JavaScript in the `<script>` section
4. Refresh browser to see changes

## Design Patterns & Features

### CSS Patterns
- **CSS Variables**: Used extensively for color theming (`:root` definitions)
- **Grid Layouts**: `display: grid` with `repeat(auto-fit, minmax())` for responsive cards
- **Modern Effects**:
  - Glassmorphism (`backdrop-filter: blur()`)
  - Gradient backgrounds
  - Smooth animations and transitions
  - Box shadows for depth

### JavaScript Features
- **Smooth Scrolling**: Anchor links with `scrollIntoView({behavior: 'smooth'})`
- **Modal Systems**: Click-to-open product details
- **Category Filtering**: Product filtering by category
- **Scroll Effects**: Header styling changes on scroll
- **Form Handling**: Basic form submission with `preventDefault()`

### Animation Techniques
- `@keyframes` animations: `fadeIn`, `slideUp`, `float`, etc.
- CSS `transition` properties for hover effects
- Intersection Observer API for scroll-triggered animations

## Technical Notes

### Image Sources
All images use Unsplash URLs with query parameters:
```
https://images.unsplash.com/photo-{ID}?w=800&h=600&fit=crop
```

### Responsive Design
- Mobile-first approach with `@media (max-width: 768px)`
- Grid layouts automatically adjust with `auto-fit`
- Hamburger menus for mobile navigation

### Browser Compatibility
Templates use modern CSS features that require recent browsers:
- CSS Grid
- CSS Custom Properties (Variables)
- `backdrop-filter` (may need fallbacks for older browsers)
- Intersection Observer API

## Color Schemes

**LumiSkin Template** (القالب الاول.html):
- Primary: Purple gradient `#667eea` → `#764ba2`
- Background: Light gray `#fafafa`

**Lumière Template** (skincare-website.html):
- Primary: Gold `#c9a961`
- Accent: Cream `#e8dcc4`
- Secondary: Dark blue `#2c3e50`

## File Organization

This is a flat-file repository with no build process. All files are production-ready and can be deployed directly to any web server or opened locally.