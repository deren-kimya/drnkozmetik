# CLAUDE.md - AI Assistant Guide for DRN Kozmetik Website

## Project Overview

**Project Name:** DRN Kozmetik - Fason Kozmetik Üretimi Web Sitesi
**Type:** Static Single-Page Website (SPA)
**Language:** Turkish (tr)
**Company:** DRN Kozmetik - Contract cosmetics manufacturing company affiliated with Cosmed
**Production Status:** Production-ready, fully functional

### Purpose
Professional website for DRN Kozmetik, a Turkish contract cosmetics manufacturer. The site showcases services, products, and provides contact capabilities through WhatsApp integration.

---

## Tech Stack

### Core Technologies
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid, Flexbox, CSS Variables, and animations
- **Vanilla JavaScript** - Pure JS, no frameworks or libraries

### Key Characteristics
- ✅ **Zero dependencies** - No npm, no build tools, no external libraries
- ✅ **Single-file architecture** - Everything in `index.html`
- ✅ **Offline-capable** - All resources embedded (except Google Maps)
- ✅ **Mobile-first responsive design**
- ✅ **SEO optimized** with comprehensive meta tags

### External Integrations
- **Google Maps** - Embedded iframe for location
- **WhatsApp API** - Direct messaging via `wa.me` links

---

## File Structure

```
drnkozmetik/
├── index.html           # Main website (all HTML, CSS, JS in one file)
├── README.md            # General project documentation (Turkish)
├── HOSTING.md           # Quick hosting instructions
├── HOSTING-GUIDE.md     # Detailed hosting guide
├── CLAUDE.md            # This file - AI assistant guide
└── .git/                # Git repository
```

### Single-File Architecture
The `index.html` file (~1150 lines) contains:
- Lines 1-14: HTML head with meta tags and SEO
- Lines 15-689: Complete CSS in `<style>` tag
- Lines 690-1044: HTML body structure
- Lines 1049-1152: JavaScript in `<script>` tag

---

## Design System

### Color Palette
```css
:root {
    --primary-gradient: linear-gradient(135deg, #E91E63 0%, #9C27B0 100%);
    --primary-pink: #E91E63;      /* Cosmed brand pink */
    --primary-purple: #9C27B0;    /* Cosmed brand purple */
    --text-dark: #2c3e50;
    --text-light: #7f8c8d;
    --bg-light: #f8f9fa;
    --white: #ffffff;
    --shadow: 0 10px 30px rgba(0,0,0,0.1);
    --shadow-hover: 0 15px 40px rgba(0,0,0,0.15);
}
```

### Typography
- **Font Family:** 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Hero Title:** 3rem (2rem on mobile)
- **Section Titles:** 2.5rem
- **Body Text:** Base size with 1.6 line-height

### Responsive Breakpoints
- **Mobile:** < 768px (uses `@media (max-width: 768px)`)
- **Desktop:** ≥ 768px (default)

---

## Website Sections

### 1. Header / Navigation (lines 693-706)
- **Fixed position** navigation bar
- **Desktop:** Horizontal menu with 6 items
- **Mobile:** Hamburger menu (☰) with slide-in drawer
- **Smooth scroll** to sections with anchor links
- **Scroll effect:** Enhanced shadow on scroll

### 2. Hero Section (lines 709-718)
- **Background:** Pink-purple gradient with SVG wave overlay
- **CTAs:** Two buttons - "Hemen Başlayın" and "WhatsApp ile İletişim"
- **Animation:** FadeInUp on load

### 3. Stats Section (lines 721-740)
- **Grid layout:** 4 stats cards (25+ years, 500+ formulations, 1000+ projects, 100% satisfaction)
- **Hover effect:** Translate up and enhanced shadow
- **Animation:** Fade-in on scroll

### 4. Services Section (lines 743-778)
- **6 service cards:** Formulation, Production, Packaging, Logistics, Regulatory, Branding
- **Icons:** Emoji-based (🧪, 🏭, 📦, 🚚, 📋, 💡)
- **Layout:** CSS Grid with auto-fit

### 5. Products Section (lines 781-838)
- **4 product categories:** Skin Care, Hair Care, Body Care, Sun Protection
- **Visual cards** with gradient headers and bullet lists
- **Icons:** Emoji-based (🧴, 💆, 🧼, ☀️)

### 6. About Section (lines 841-867)
- **Company intro** and values
- **3 cards:** Mission, Vision, Values

### 7. FAQ Section (lines 870-923)
- **6 FAQ items** with accordion functionality
- **JavaScript interaction:** Click to expand/collapse
- **Auto-close:** Only one FAQ open at a time

### 8. Contact Section (lines 925-996)
- **Two-column layout:**
  - **Left:** Contact information (address, phone, WhatsApp, hours)
  - **Right:** Contact form
- **Form behavior:** Submits via WhatsApp with pre-filled message
- **Google Maps:** Embedded iframe showing Tuzla, Istanbul location

### 9. Footer (lines 999-1044)
- **4-column layout:** Company info, Quick links, Products, Contact
- **Social links:** Placeholder links for Facebook, Instagram, LinkedIn, WhatsApp
- **Copyright:** © 2024 DRN Kozmetik

### 10. WhatsApp Float Button (line 1047)
- **Fixed position:** Bottom-right corner
- **Always visible** throughout the site
- **Direct link:** Opens WhatsApp chat with +905452922102

---

## JavaScript Features

### 1. Mobile Menu Toggle (lines 1051-1065)
- Toggles `.active` class on nav
- Changes icon between ☰ and ✕
- Auto-closes when link clicked

### 2. Header Scroll Effect (lines 1068-1075)
- Adds `.scrolled` class when scrollY > 100px
- Enhances shadow on scroll

### 3. FAQ Accordion (lines 1078-1095)
- Click to expand/collapse answers
- Auto-closes other FAQs
- Smooth max-height transition

### 4. Intersection Observer (lines 1098-1113)
- Observes `.fade-in` elements
- Adds `.visible` class when in viewport
- Triggers CSS fade-in animations

### 5. Smooth Scroll (lines 1116-1127)
- All anchor links scroll smoothly
- Uses native `scrollIntoView` API

### 6. Form Submission (lines 1130-1148)
- Prevents default submission
- Formats message for WhatsApp
- Opens WhatsApp in new tab
- Resets form and shows alert

---

## Contact Information

**Critical Constants** - Update these when contact info changes:

- **Phone/WhatsApp:** +905452922102 (appears in 8 locations)
- **Location:** Tuzla, İstanbul, Türkiye
- **Business Hours:** Pazartesi-Cuma 09:00-17:00
- **Domain:** www.drnkozmetik.com.tr

### Locations to Update Phone Number
1. Line 8: Meta keywords
2. Line 715: Hero CTA button
3. Line 943: Contact section phone
4. Line 950: Contact section WhatsApp
5. Line 1008: Footer WhatsApp link
6. Line 1035: Footer phone
7. Line 1036: Footer WhatsApp
8. Line 1047: Float button
9. Line 1142: Form submission handler

---

## Development Workflow

### Making Changes

Since this is a single-file project, all edits happen in `index.html`:

1. **CSS Changes:** Edit the `<style>` section (lines 15-689)
2. **HTML Changes:** Edit the `<body>` section (lines 690-1044)
3. **JavaScript Changes:** Edit the `<script>` section (lines 1049-1152)

### Testing Locally
```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Use Python simple server
python3 -m http.server 8000

# Option 3: Use Node.js http-server
npx http-server
```

### Code Style Guidelines

#### HTML
- Use semantic HTML5 elements
- Maintain proper indentation (4 spaces)
- Use `id` for unique elements, `class` for reusable styles
- Include `aria-label` for accessibility on icon buttons

#### CSS
- Use CSS variables for colors and common values
- Follow BEM-like naming for components (e.g., `.service-card`, `.faq-item`)
- Mobile-first approach: base styles for mobile, `@media` for desktop
- Prefer flexbox/grid over floats
- Use `rem` for font sizes, `px` for borders/shadows

#### JavaScript
- Use vanilla JS, no jQuery or frameworks
- Use modern APIs (Intersection Observer, addEventListener)
- Prefer `const` over `let`, avoid `var`
- Use template literals for string concatenation
- Comment complex logic

---

## Common Modifications

### 1. Update Contact Phone Number

Find and replace all instances:
```javascript
// Old: +905452922102 or 905452922102
// New: +90XXXXXXXXXX or 90XXXXXXXXXX
```

Search for: `905452922102` and replace in all 9 locations

### 2. Change Brand Colors

Edit CSS variables (lines 23-32):
```css
:root {
    --primary-pink: #E91E63;      /* Change to new primary color */
    --primary-purple: #9C27B0;    /* Change to new secondary color */
    --primary-gradient: linear-gradient(135deg, #E91E63 0%, #9C27B0 100%);
}
```

### 3. Add Logo Image

Replace text logo (line 695):
```html
<!-- Before -->
<div class="logo">DRN Kozmetik</div>

<!-- After -->
<div class="logo">
    <img src="logo.png" alt="DRN Kozmetik" style="height: 40px;">
</div>
```

### 4. Update Google Maps Location

Replace iframe src (line 991):
1. Go to Google Maps
2. Search for location
3. Click "Share" → "Embed a map"
4. Copy the iframe code
5. Replace the src URL

### 5. Add Social Media Links

Update placeholder links in footer (lines 1005-1008):
```html
<a href="https://facebook.com/drnkozmetik">📘</a>
<a href="https://instagram.com/drnkozmetik">📷</a>
<a href="https://linkedin.com/company/drnkozmetik">💼</a>
```

### 6. Modify Services/Products

Edit the grid sections:
- **Services:** lines 746-777
- **Products:** lines 784-837

Copy existing card structure and modify content.

### 7. Update FAQ Items

Add/edit FAQ items (lines 874-921):
```html
<div class="faq-item fade-in">
    <div class="faq-question">
        Your question here?
    </div>
    <div class="faq-answer">
        Your answer here.
    </div>
</div>
```

### 8. Change Hero Text

Edit hero content (lines 711-716):
```html
<h1>Your new headline</h1>
<p>Your new description</p>
```

---

## Deployment

### Option 1: Netlify (Recommended - Free)

```bash
# Manual deploy
1. Go to https://netlify.com
2. Drag and drop index.html
3. Site is live in 10 seconds

# CLI deploy
npm install -g netlify-cli
netlify deploy --prod --dir=.
```

### Option 2: Vercel (Free)

```bash
npm install -g vercel
vercel --prod
```

### Option 3: GitHub Pages (Free)

```bash
# Already in git repository
git add index.html
git commit -m "Deploy website"
git push origin main

# Enable Pages in repo settings
# Settings > Pages > Source: main branch
```

### Option 4: Shared Hosting (cPanel)

1. Login to cPanel
2. Open File Manager
3. Navigate to `public_html`
4. Upload `index.html`
5. Visit domain

### Custom Domain Setup

For `drnkozmetik.com.tr`:

**Netlify DNS:**
```
A Record: @ → 75.2.60.5
CNAME: www → your-site.netlify.app
```

**Vercel DNS:**
```
A Record: @ → 76.76.21.21
CNAME: www → cname.vercel-dns.com
```

See `HOSTING-GUIDE.md` for detailed instructions.

---

## SEO & Meta Tags

### Current SEO Setup (lines 4-13)

- **Title:** DRN Kozmetik - Fason Kozmetik Üretimi | Contract Manufacturing
- **Description:** Full service description
- **Keywords:** Relevant Turkish keywords
- **OG Tags:** Facebook/social media preview
- **Charset:** UTF-8
- **Viewport:** Mobile responsive

### Improving SEO

1. **Add structured data (JSON-LD):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "DRN Kozmetik",
  "telephone": "+905452922102",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Tuzla",
    "addressRegion": "İstanbul",
    "addressCountry": "TR"
  }
}
</script>
```

2. **Add Google Analytics:**
```html
<!-- Before </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

3. **Add favicon:**
```html
<link rel="icon" type="image/png" href="favicon.png">
```

---

## Performance Optimization

### Current Performance
- ✅ Single HTTP request (single file)
- ✅ No external dependencies
- ✅ Minimal CSS (~20KB)
- ✅ Optimized JavaScript (~5KB)
- ✅ Lazy-loaded animations (Intersection Observer)

### Potential Improvements

1. **Minify HTML/CSS/JS:**
```bash
# Use online tools or build step
# Reduces file size by ~30%
```

2. **Add service worker for offline:**
```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

3. **Optimize images (when added):**
- Use WebP format
- Add lazy loading: `<img loading="lazy">`
- Compress to <100KB

4. **Add preconnect for Google Maps:**
```html
<link rel="preconnect" href="https://www.google.com">
```

---

## Accessibility (a11y)

### Current Accessibility Features
- ✅ Semantic HTML5 elements
- ✅ Proper heading hierarchy (h1 → h2 → h3)
- ✅ ARIA labels on icon buttons
- ✅ Keyboard navigation support
- ✅ Focus states on interactive elements
- ✅ Sufficient color contrast

### Accessibility Checklist
- [ ] Test with screen reader (NVDA, JAWS, VoiceOver)
- [ ] Verify keyboard-only navigation
- [ ] Check color contrast ratios (WCAG AA)
- [ ] Add alt text when images added
- [ ] Test with browser zoom (up to 200%)

---

## Browser Support

### Tested Browsers
- ✅ Chrome/Edge (Chromium) 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile Safari (iOS 14+)
- ✅ Chrome Mobile (Android)

### Key Compatibility Features
- CSS Grid (IE11 not supported - acceptable tradeoff)
- Intersection Observer (polyfill needed for IE11)
- CSS Variables (IE11 not supported)
- Flexbox (full support)
- Smooth scroll behavior (graceful degradation)

---

## Known Issues & Limitations

### Current Limitations

1. **No backend:** Form submits via WhatsApp only
2. **No database:** All content is static
3. **No CMS:** Content editing requires HTML knowledge
4. **Single language:** Turkish only (no i18n)
5. **No image optimization:** When images added, manual optimization needed

### Potential Issues

1. **WhatsApp link on desktop:** May not work if WhatsApp desktop not installed
2. **Google Maps:** Requires internet connection
3. **Long FAQ answers:** May need max-height adjustment (currently 500px)
4. **Form validation:** Basic HTML5 only, no complex validation

---

## Git Workflow

### Branch Strategy
- **Main branch:** Production-ready code
- **Feature branches:** `claude/claude-md-*` for AI assistant work
- **No develop branch:** Simple single-branch strategy for static site

### Commit Message Guidelines
```bash
# Good commit messages
git commit -m "Update contact phone number to +90XXXXXXXXXX"
git commit -m "Change primary brand color to blue"
git commit -m "Add new service card for Quality Control"

# Bad commit messages
git commit -m "Changes"
git commit -m "Update"
git commit -m "Fix"
```

### Before Pushing
1. Test in multiple browsers (Chrome, Firefox, Safari)
2. Test on mobile device or emulator
3. Verify all links work
4. Check responsive layout (use DevTools device mode)
5. Validate HTML: https://validator.w3.org/

---

## Security Considerations

### Current Security
- ✅ No server-side code (no backend vulnerabilities)
- ✅ No database (no SQL injection risk)
- ✅ No user authentication (no password issues)
- ✅ Static hosting (minimal attack surface)
- ✅ HTTPS recommended (via Netlify/Vercel)

### Best Practices
1. **Always use HTTPS** when deployed
2. **Content Security Policy (optional):**
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; frame-src https://www.google.com;">
```

3. **No sensitive data** in HTML (all public)
4. **Validate form inputs** (currently minimal, relies on WhatsApp)

---

## Testing Checklist

### Before Deployment
- [ ] All links work (no 404s)
- [ ] WhatsApp buttons open correctly
- [ ] Form submits to WhatsApp
- [ ] Mobile menu toggles properly
- [ ] FAQ accordion expands/collapses
- [ ] Smooth scroll works on all links
- [ ] Animations trigger on scroll
- [ ] Contact information is correct
- [ ] Google Maps shows correct location
- [ ] All sections display properly
- [ ] Responsive design works (mobile, tablet, desktop)
- [ ] No console errors
- [ ] Page loads in < 2 seconds

### Cross-Browser Testing
- [ ] Chrome (desktop & mobile)
- [ ] Firefox
- [ ] Safari (desktop & iOS)
- [ ] Edge

### Performance Testing
- [ ] Run Lighthouse audit (target: 90+ score)
- [ ] Check page size (target: < 50KB)
- [ ] Verify load time (target: < 2 seconds)

---

## AI Assistant Guidelines

### When Making Changes

1. **Always read first:** Read `index.html` before making changes
2. **Understand context:** Know which section you're editing (line numbers)
3. **Test locally:** Encourage user to test changes
4. **Maintain style:** Follow existing patterns and conventions
5. **Document changes:** Explain what was changed and why

### Code Patterns to Follow

**Adding a new service card:**
```html
<div class="service-card fade-in">
    <div class="service-icon">🎨</div>
    <h3>Service Name</h3>
    <p>Service description here.</p>
</div>
```

**Adding a new stat:**
```html
<div class="stat-card fade-in">
    <div class="stat-number">50+</div>
    <div class="stat-label">Label Text</div>
</div>
```

**Adding a new FAQ:**
```html
<div class="faq-item fade-in">
    <div class="faq-question">
        Question here?
    </div>
    <div class="faq-answer">
        Answer here.
    </div>
</div>
```

### Common Requests & Solutions

**"Change the colors"**
→ Edit CSS variables at lines 23-32

**"Add a logo"**
→ Replace text logo at line 695 with `<img>` tag

**"Update phone number"**
→ Find/replace `905452922102` in 9 locations

**"Add more services"**
→ Copy service-card structure at lines 747-776

**"Change the map location"**
→ Replace iframe src at line 991

**"Make text bigger"**
→ Edit font sizes in CSS (hero h1 at line 143, section-title at line 246, etc.)

**"Add Google Analytics"**
→ Insert GA script before `</head>` at line 13

**"The site looks broken on mobile"**
→ Test media queries at lines 651-688

**"Form doesn't work"**
→ Check form handler at lines 1130-1148, verify WhatsApp number

### Red Flags - Don't Do This

❌ **Don't split into multiple files** - Keep single-file architecture
❌ **Don't add npm dependencies** - Stay framework-free
❌ **Don't use jQuery** - Use vanilla JavaScript
❌ **Don't add build tools** - Keep it simple
❌ **Don't break mobile responsiveness** - Test all changes
❌ **Don't remove accessibility features** - Keep ARIA labels
❌ **Don't hard-code new contact info** - Ask user to verify first
❌ **Don't remove Turkish language** - This is a Turkish business

### Green Flags - Good Practices

✅ **Do test changes locally** before deploying
✅ **Do maintain consistent spacing** (4-space indentation)
✅ **Do use CSS variables** for colors
✅ **Do keep animations smooth** (use CSS transitions)
✅ **Do preserve SEO meta tags**
✅ **Do ask for clarification** when requirements are unclear
✅ **Do suggest improvements** based on best practices
✅ **Do consider performance** when adding features

---

## Troubleshooting

### Common Issues

**Issue:** Mobile menu doesn't close when clicking links
**Solution:** Check JavaScript at lines 1060-1065, verify `.active` class toggle

**Issue:** FAQ doesn't expand
**Solution:** Check JavaScript at lines 1078-1095, verify event listeners

**Issue:** WhatsApp link doesn't work
**Solution:** Verify phone number format: `+905452922102` (with +)

**Issue:** Animations don't trigger
**Solution:** Check Intersection Observer at lines 1098-1113, verify `.fade-in` class

**Issue:** Form submission fails
**Solution:** Check form handler at lines 1130-1148, verify WhatsApp message encoding

**Issue:** Map doesn't load
**Solution:** Check iframe src at line 991, verify internet connection

**Issue:** Smooth scroll doesn't work
**Solution:** Check event listeners at lines 1116-1127, verify `href^="#"` selector

### Debug Tools

**View in browser console:**
```javascript
// Check if script loaded
console.log('DRN Kozmetik Website Loaded Successfully!'); // Line 1151

// Verify elements exist
document.querySelectorAll('.fade-in').length
document.getElementById('contactForm')
document.getElementById('navLinks')
```

---

## Future Enhancements

### Potential Features to Add

1. **Multi-language support (EN/TR)**
   - Add language toggle
   - Duplicate content in English
   - Use JavaScript to switch content

2. **Contact form backend**
   - Netlify Forms integration
   - Google Forms alternative
   - Email service (EmailJS)

3. **Image gallery**
   - Product photos
   - Facility photos
   - Lightbox viewer

4. **Blog section**
   - Industry news
   - Company updates
   - SEO content

5. **Live chat widget**
   - Tawk.to integration
   - Intercom alternative
   - Facebook Messenger

6. **Product catalog PDF**
   - Downloadable brochure
   - Product specifications

7. **Video background**
   - Hero section video
   - Autoplay with mute
   - Fallback image

8. **Client testimonials**
   - Slider component
   - Star ratings
   - Client logos

---

## Resources & References

### Documentation
- **Project README:** `README.md` (Turkish)
- **Hosting Guide:** `HOSTING-GUIDE.md` (Detailed deployment steps)
- **Quick Hosting:** `HOSTING.md` (Quick reference)

### External Resources
- [MDN Web Docs](https://developer.mozilla.org/) - HTML/CSS/JS reference
- [Can I Use](https://caniuse.com/) - Browser compatibility
- [Netlify Docs](https://docs.netlify.com/) - Deployment guide
- [Google Maps Embed](https://developers.google.com/maps/documentation/embed) - Map integration

### Design Inspiration
- Pink-purple gradient theme inspired by Cosmed branding
- Modern, clean aesthetic for B2B audience
- Mobile-first approach for accessibility

---

## Contact & Support

### Project Stakeholders
- **Company:** DRN Kozmetik
- **Phone:** +90 545 292 21 02
- **Location:** Tuzla, İstanbul, Türkiye
- **Website:** www.drnkozmetik.com.tr

### For Technical Issues
- Check this CLAUDE.md file first
- Review README.md for general info
- Test in multiple browsers
- Check browser console for errors
- Verify all file paths are correct

---

## Version History

### Current Version: 1.0 (Production)
- ✅ Single-page responsive website
- ✅ 8 main sections
- ✅ WhatsApp integration
- ✅ FAQ accordion
- ✅ Contact form
- ✅ Google Maps
- ✅ Mobile menu
- ✅ Smooth animations

### Changelog
- **2024-11-14:** Initial production release
- **2024-11-14:** Added CLAUDE.md documentation

---

## Quick Reference

### File Locations
- **HTML:** `index.html` lines 1-14, 690-1044
- **CSS:** `index.html` lines 15-689
- **JavaScript:** `index.html` lines 1049-1152

### Key Components
- **Navigation:** lines 693-706
- **Hero:** lines 709-718
- **Services:** lines 743-778
- **Products:** lines 781-838
- **FAQ:** lines 870-923
- **Contact:** lines 925-996
- **Footer:** lines 999-1044

### Important Constants
- **Phone:** +905452922102
- **Location:** Tuzla, İstanbul
- **Hours:** Mon-Fri 09:00-17:00
- **Primary Color:** #E91E63 (pink)
- **Secondary Color:** #9C27B0 (purple)

---

## Summary for AI Assistants

**This is a production-ready, single-file static website.** When working with this codebase:

1. **Read first, edit second** - Always read `index.html` before making changes
2. **Preserve simplicity** - Don't add frameworks, dependencies, or build tools
3. **Test thoroughly** - Encourage testing on multiple devices and browsers
4. **Follow patterns** - Match existing code style and structure
5. **Document changes** - Explain what you changed and why
6. **Be cautious with contact info** - Verify phone numbers and addresses with user
7. **Maintain responsive design** - Test all changes on mobile
8. **Keep it accessible** - Preserve ARIA labels and semantic HTML

**Remember:** This website is in Turkish for a Turkish business. Respect the language and cultural context when making changes.

---

**Last Updated:** 2024-11-14
**Maintained By:** AI Assistants working with drnkozmetik repository
**Status:** Active, Production-Ready
