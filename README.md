# Web Engineering Lab 2 - CSS & Responsive Design

- **Name**: [RAO ANAS]
- **Student ID**: [02-13431-065]
- **Course**: SEL-310 Web Engineering
- **Semester**: VI
- **Institution**: Bahria University
- **Lab**: Lab 2 - CSS & Responsive Design
- **Submission Date**: [1ST OCT 2025]

*This project was created as part of the Web Engineering course curriculum. All code is original work demonstrating understanding of responsive design, semantic HTML, CSS Grid, Flexbox, and clean coding practices.*

## Project Overview

For this lab assignment, I chose to replicate the W3Schools website layout as it perfectly demonstrates the concepts we learned in class. This project challenged me to build a fully responsive website using only **HTML** and **CSS** - no frameworks allowed! It was a great learning experience that helped me understand how modern web layouts work under the hood.

## What I Learned & Implemented

### 📱 Responsive Design Challenge
This was probably the most challenging part! I had to make sure the website looks good on:
- **Desktop** (>1024px): Full layout with horizontal navigation
- **Tablet** (768px-1024px): Adjusted spacing, some sections stack
- **Mobile** (480px-768px): Hamburger menu, single column layout
- **Small Mobile** (<480px): Compact design, hidden logo text

I used flexible units like percentages and `minmax()` instead of fixed pixels, which was tricky at first but really paid off!

### 🏗️ Semantic HTML Structure
I learned the importance of using the right HTML tags:
- `<header>` for the top navigation area
- `<nav>` for navigation menus
- `<main>` for the main content
- `<section>` for different content areas
- `<article>` for individual language cards
- `<footer>` for the bottom section

This makes the code much more readable and accessible!

### 🍔 Mobile Menu Magic (Checkbox Hack!)
The coolest part was implementing the mobile menu without any JavaScript! I used the checkbox hack:
- Hidden checkbox controls the menu state
- CSS `:checked` pseudo-class shows/hides the menu
- Smooth animations make it feel professional

### 🎨 CSS Grid & Flexbox Combo
I used both layout systems strategically:
- **CSS Grid** for major page sections and card layouts
- **Flexbox** for smaller components like buttons and navigation

This combination gave me the best of both worlds!

### 🎯 Clean Code Practices
- Used CSS custom properties (variables) for consistent colors and spacing
- Organized CSS with clear comments and sections
- Meaningful class names that describe what elements do
- No external frameworks - pure HTML/CSS as required

## Project Files

```
lab2-web-engineering/
├── index.html          # Main HTML file with semantic structure
├── css/
│   └── style.css      # Complete stylesheet with responsive design
├── images/            # Images for features section
└── README.md          # This documentation file
```

## Technologies Used

- **HTML5**: Semantic markup with proper accessibility
- **CSS3**: Flexbox, Grid, Custom Properties, Media Queries
- **Pure CSS**: No frameworks as required by the assignment

## Code Highlights

### 🍔 The Checkbox Hack (My Favorite Part!)
I was amazed that you can create interactive menus without JavaScript! Here's how I did it:

```html
<!-- Hidden checkbox controls the menu -->
<input type="checkbox" id="nav-toggle" class="nav-toggle">
<label for="nav-toggle" class="nav-toggle-label">
    <span></span><span></span><span></span> <!-- Hamburger lines -->
</label>
```

```css
/* When checkbox is checked, show the menu */
.nav-toggle:checked ~ .main-header .main-nav {
    max-height: 500px;
}
```

### 🎨 CSS Grid Magic
I used CSS Grid for the main layouts - it's so powerful!

```css
/* Two-column layout for language sections */
.section-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-lg);
}

/* Responsive card grid that adapts to screen size */
.languages-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: var(--spacing-md);
}
```

### 📱 Responsive Typography
The `clamp()` function was a game-changer for responsive text:

```css
.hero-title {
    font-size: clamp(2.5rem, 5vw, 4rem);
    /* Min: 2.5rem, Preferred: 5% of viewport width, Max: 4rem */
}
```

### 🎨 CSS Variables
I organized all my colors and spacing using CSS custom properties:

```css
:root {
    --primary-green: #04AA6D;
    --spacing-md: 2rem;
    --font-primary: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
```

## Testing & Compatibility

I tested the website on different devices and browsers:

| Device Type | Screen Size | What Changes |
|-------------|-------------|--------------|
| Desktop | > 1024px | Full layout, horizontal navigation |
| Tablet | 768px - 1024px | Adjusted spacing, some sections stack |
| Mobile | 480px - 768px | Hamburger menu, single column layout |
| Small Mobile | < 480px | Compact design, hidden logo text |

**Browser Support:** Works on Chrome, Firefox, Safari, and mobile browsers

## Accessibility Features

I made sure the website is accessible:
- Semantic HTML for screen readers
- ARIA labels on interactive elements
- Focus styles for keyboard navigation
- Good color contrast ratios
- Responsive text that scales properly
- Support for users who prefer reduced motion

## How to View My Project

1. **Live Demo**: [GitHub Pages URL will go here]
2. **Local Testing**: Open `index.html` in any web browser
3. **Responsive Testing**: Resize your browser window to see the magic happen!
4. **Mobile Testing**: Use browser dev tools or test on actual mobile devices


## Assignment Requirements Checklist

Let me show you how I met each requirement:

| Requirement | ✅ Status | How I Did It |
|------------|----------|--------------|
| **Replicate real-world website** | ✅ Complete | Chose W3Schools as inspiration - perfect for demonstrating web dev concepts |
| **Responsive design** | ✅ Complete | Works on desktop, tablet, and mobile with proper breakpoints |
| **Semantic HTML** | ✅ Complete | Used `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` |
| **Flexbox & CSS Grid** | ✅ Complete | Grid for layouts, Flexbox for components - used both strategically |
| **No external frameworks** | ✅ Complete | Pure HTML/CSS only - no Bootstrap, Tailwind, or other frameworks |
| **Responsive navbar with checkbox hack** | ✅ Complete | Mobile menu works perfectly with CSS-only solution |
| **Clean file structure** | ✅ Complete | Organized folders, clear naming, proper separation |
| **Professional class naming** | ✅ Complete | Meaningful names like `hero-section`, `language-card` |
| **Optimized images** | ✅ Complete | Used appropriate images with proper alt attributes |
| **Clean code** | ✅ Complete | Well-commented CSS, consistent formatting |

## What I Learned From This Project

This lab really helped me understand:

1. **Responsive Design**: How to make websites work on any device
2. **CSS Layout Systems**: When to use Grid vs Flexbox
3. **Semantic HTML**: Why proper HTML structure matters
4. **CSS-Only Interactions**: The checkbox hack is amazing!
5. **Mobile-First Thinking**: Starting with mobile and enhancing up
6. **Code Organization**: How to write maintainable CSS
7. **Accessibility**: Making websites usable for everyone
8. **Modern CSS**: Custom properties, clamp(), and advanced selectors

## Challenges I Faced

- **Mobile Menu**: Getting the checkbox hack to work smoothly took some trial and error
- **Responsive Typography**: Learning `clamp()` and viewport units was tricky at first
- **Grid vs Flexbox**: Deciding when to use which layout system
- **Cross-browser Testing**: Making sure everything works on different browsers

## Future Improvements

If I had more time, I'd love to add:
- Dark mode toggle (CSS-only, of course!)
- More interactive examples
- Smooth scroll behavior
- Loading animations
- More language sections
- Actual code editor functionality

## Screenshots

*[Screenshots will be added here showing:*
- *Homepage on desktop*
- *Mobile view with hamburger menu*
- *Tablet view*
- *At least 2 inner sections]*

## Submission Details

- **GitHub Repository**: [GitHub repo URL](https://github.com/rao-anas/lab2-web-engineering/)

---

**Student Information:**
- **Name**: [RAO ANAS]
- **Student ID**: [02-13431-065]
- **Course**: SEL-310 Web Engineering
- **Semester**: VI
- **Institution**: Bahria University
- **Lab**: Lab 2 - CSS & Responsive Design
- **Submission Date**: [1ST OCT 2025]

*This project was created as part of the Web Engineering course curriculum. All code is original work demonstrating understanding of responsive design, semantic HTML, CSS Grid, Flexbox, and clean coding practices.*
# lab2-web-engineering
# lab2-web-engineering
