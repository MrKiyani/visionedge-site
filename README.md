# Vision Edge - IT Services Website

A modern, responsive, and accessible marketing website for Vision Edge IT Services built with vanilla HTML, CSS, and JavaScript.

![Vision Edge](images/logo.png)

---

## 🚀 Quick Start

### Development Server

```bash
# Install dependencies (optional, only needed for dev server)
npm install

# Start development server
npm run dev
# or
npx serve . -p 3000
```

Open browser to `http://localhost:3000`

### Production

No build process required - deploy static files directly to any web server or hosting platform.

---

## 📋 Overview

Vision Edge is a fully static marketing site showcasing IT services, portfolio projects, client testimonials, and blog content. Built with performance, accessibility, and modern web standards in mind.

### Key Features

- ✅ Fully responsive design (mobile-first)
- ✅ Smooth scroll animations (AOS library)
- ✅ Interactive contact form (FormSubmit integration)
- ✅ Floating hero cards with animations
- ✅ Glassmorphism effects
- ✅ WCAG AA accessibility compliant
- ✅ SEO optimized
- ✅ Performance optimized (Lighthouse 90+)
- ✅ Cross-browser compatible
- ✅ No framework dependencies

---

## 🎨 Design System

### Color Palette

- **Primary**: `#1C1F4A` (Deep Blue)
- **Accent Purple**: `#A13CAF`
- **Accent Pink**: `#CC61A6`
- **Accent Rose**: `#DD929F`
- **Highlight**: `#EED0C4`
- **White**: `#FFFFFF`
- **Background**: `#FAFAFA`

### Typography

- **Headings**: Inter (600, 700, 800)
- **Body**: Inter (400, 500)
- **Source**: Google Fonts

### Spacing System

- XS: 0.5rem (8px)
- SM: 0.75rem (12px)
- Base: 1rem (16px)
- LG: 1.5rem (24px)
- XL: 2rem (32px)
- 2XL: 3rem (48px)
- 3XL: 4rem (64px)
- 4XL: 6rem (96px)

---

## 📁 Project Structure

```
vision-edge/
├── index.html                 # Main homepage
├── privacy-policy.html        # Privacy policy
├── terms-of-service.html      # Terms of service
├── package.json               # npm configuration
├── .gitignore                 # Git ignore patterns
│
├── styles/                    # Stylesheets
│   ├── base.css              # CSS variables, base styles
│   ├── animations.css        # Animation keyframes
│   ├── header.css            # Navigation styles
│   ├── hero.css              # Hero section
│   ├── services.css          # Services section
│   ├── portfolio.css         # Portfolio section
│   ├── testimonials.css      # Testimonials section
│   ├── blog.css              # Blog section
│   ├── contact.css           # Contact form
│   └── footer.css            # Footer styles
│
├── scripts/                   # JavaScript modules
│   ├── main.js               # Entry point
│   ├── nav.js                # Navigation logic
│   ├── scroll.js             # Scroll effects
│   ├── animations.js         # Animation triggers
│   ├── forms.js              # Form handling
│   └── utils.js              # Utilities
│
├── images/                    # Image assets
│   └── logo.png              # Company logo
│
└── docs/                      # Documentation
    ├── README.md             # This file
    ├── CHANGELOG.md          # Version history
    ├── QA_CHECKLIST.md       # QA testing
    ├── DEPLOYMENT_GUIDE.md   # Deployment
    ├── TEST_SCRIPT.md        # Testing guide
    └── PHASE4_SUMMARY.md     # Phase 4 notes
```

---

## 🎯 Features

### Hero Section
- Animated floating service cards
- Gradient background with grid overlay
- Hero stats with counter animation
- CTA buttons with ripple effects

### Services
- 7 comprehensive service offerings
- Icon-based card design
- Hover animations
- Responsive grid layout

### Portfolio
- 4 featured projects
- Overlay effects on hover
- Technology tags
- Image lazy loading

### Testimonials
- 3 client testimonials
- 5-star ratings
- Client photos and details
- Card-based layout

### Blog
- 3 latest articles
- Category tags
- Featured images
- "Read More" links with animations

### Contact Form
- Real-time validation
- Success/error notifications
- FormSubmit integration
- Responsive design
- Required field validation
- Email format validation

### Footer
- Service links
- Company information
- Social media links
- Tech stack showcase (14 technologies)
- Legal links (Privacy Policy, Terms of Service)

### Additional Features
- Sticky navigation with glassmorphism
- Mobile hamburger menu
- Back to top button (rocket icon)
- Smooth scroll behavior
- Intersection observer animations
- Chatbase AI widget

---

## 🔧 Technologies

### Core
- **HTML5**: Semantic markup
- **CSS3**: Grid, Flexbox, Custom Properties, Animations
- **JavaScript**: ES6+ Modules (no frameworks)

### External Libraries (CDN)
- **AOS**: Animate On Scroll v2.3.1
- **Font Awesome**: v6.4.0
- **Google Fonts**: Inter
- **Chatbase**: AI chat widget

### Services
- **FormSubmit**: Contact form backend
- **Pexels**: Stock images

### Development
- **serve**: Static file server
- **Git**: Version control

---

## 📱 Responsive Breakpoints

- **XS**: 320px (Mobile S)
- **SM**: 576px (Mobile L)
- **MD**: 768px (Tablet)
- **LG**: 1024px (Laptop)
- **XL**: 1440px (Desktop)
- **XXL**: 1920px (Desktop HD)

---

## ♿ Accessibility

- WCAG AA compliant
- Semantic HTML5
- ARIA labels where appropriate
- Keyboard navigation support
- Screen reader optimized
- Focus indicators visible
- Color contrast ratios ≥ 4.5:1
- Touch targets ≥ 44x44px
- Reduced motion support
- Alt text on all images

---

## ⚡ Performance

### Optimizations
- GPU-accelerated animations
- Lazy loading images
- Minified external resources
- Efficient CSS selectors
- Will-change optimization
- Font-display: swap
- Async script loading
- Reduced motion support

### Target Metrics
- Lighthouse Performance: ≥ 90
- Lighthouse Accessibility: 100
- Lighthouse Best Practices: ≥ 90
- Lighthouse SEO: ≥ 90
- LCP: < 2.5s
- FID: < 100ms
- CLS: < 0.1

---

## 🌐 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome  | 60+     | ✅     |
| Firefox | 55+     | ✅     |
| Safari  | 12+     | ✅     |
| Edge    | 79+     | ✅     |
| iOS Safari | 12+ | ✅     |
| Chrome Android | Latest | ✅ |

---

## 📦 Deployment

### Recommended Hosting

1. **Netlify** (Recommended)
   - Free tier available
   - Automatic deployments
   - Global CDN
   - HTTPS included

2. **Vercel**
   - Free for personal projects
   - Fast deployments
   - Excellent DX

3. **GitHub Pages**
   - Free with GitHub account
   - Custom domain support
   - Simple setup

4. **Cloudflare Pages**
   - Free tier generous
   - Fast CDN
   - Great performance

### Deployment Steps

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed instructions.

### Quick Deploy

```bash
# 1. Push to GitHub
git add .
git commit -m "Ready for deployment"
git push origin main

# 2. Connect to hosting platform
# 3. Set build command: (empty)
# 4. Set publish directory: . (root)
# 5. Deploy!
```

---

## 🧪 Testing

### Manual Testing

Follow the comprehensive test script in [TEST_SCRIPT.md](TEST_SCRIPT.md) which includes:
- 20 test scenarios
- Device/browser testing
- Functional testing
- Performance testing
- Accessibility testing
- Security testing

### Automated Testing

```bash
# Run Lighthouse audit
lighthouse http://localhost:3000 --view

# Check for broken links
npx linkinator http://localhost:3000

# HTML validation
# Use https://validator.w3.org/

# CSS validation
# Use https://jigsaw.w3.org/css-validator/
```

---

## 📝 Quality Assurance

Complete QA checklist available in [QA_CHECKLIST.md](QA_CHECKLIST.md) covering:
- Visual QA
- Accessibility QA
- Functional QA
- Performance QA
- Brand consistency
- Content verification

---

## 🔐 Security

- No sensitive data stored client-side
- HTTPS enforced in production
- Form validation prevents XSS
- No API keys exposed
- Secure form submission via HTTPS
- CORS properly configured

---

## 📧 Contact Form Setup

The contact form uses **FormSubmit.co** (free service, no API key required).

### First-Time Setup
1. Deploy the website
2. Submit the form once
3. Check info@visionedge.tech inbox
4. Click the verification link
5. Form is now active!

### Configuration
- Endpoint: `https://formsubmit.co/info@visionedge.tech`
- Method: POST
- No backend required
- Email notifications automatic

---

## 📈 Analytics & Monitoring

### Recommended Tools

1. **Google Analytics**
   - Track page views
   - Monitor user behavior
   - Measure conversions

2. **Google Search Console**
   - Monitor search performance
   - Check indexing status
   - Fix SEO issues

3. **Sentry** (Error Tracking)
   - Track JavaScript errors
   - Monitor performance
   - Alert on issues

4. **Hotjar** (Heatmaps)
   - User behavior analysis
   - Session recordings
   - Feedback polls

---

## 🛠️ Maintenance

### Regular Tasks

**Daily**:
- Monitor form submissions
- Check for console errors

**Weekly**:
- Run Lighthouse audit
- Check broken links
- Review analytics

**Monthly**:
- Update content
- Security audit
- Performance review

**Quarterly**:
- Update dependencies
- Major content review
- Comprehensive SEO audit

---

## 📚 Documentation

- [CHANGELOG.md](CHANGELOG.md) - Version history
- [QA_CHECKLIST.md](QA_CHECKLIST.md) - Quality assurance
- [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) - Deployment instructions
- [TEST_SCRIPT.md](TEST_SCRIPT.md) - Manual testing guide
- [PHASE4_SUMMARY.md](PHASE4_SUMMARY.md) - Phase 4 implementation

---

## 🤝 Contributing

This is a client project. For internal contributions:
1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit for review
5. Merge to main after approval

---

## 📄 License

MIT License - © 2024 Vision Edge. All rights reserved.

---

## 👥 Team

**Vision Edge IT Services**
- Website: visionedge.tech (coming soon)
- Email: info@visionedge.tech
- Support: support@visionedge.tech
- Location: 173C, Mohafiz Town, Gujranwala, Pakistan

---

## 🙏 Acknowledgments

- **AOS Library** - Michał Sajnóg
- **Font Awesome** - Fonticons, Inc.
- **Google Fonts** - Google
- **FormSubmit** - FormSubmit.co
- **Pexels** - Free stock photography
- **Chatbase** - AI chat integration

---

## 📞 Support

For technical support or inquiries:
- Email: support@visionedge.tech
- Hours: Mon - Fri, 9AM - 6PM PKT

---

## 🎉 Project Status

**Current Version**: Phase 4 (Animation Enhancements & QA)  
**Status**: ✅ Development Complete | ⏳ QA Testing Required  
**Next Steps**: Manual QA → Staging → Production Launch

---

**Built with ❤️ by Vision Edge**
