# Vision Edge - Manual Testing Script

This document provides step-by-step instructions for manually testing all features of the Vision Edge website.

---

## Setup

1. **Open the site in a browser**: http://localhost:3000 (development) or production URL
2. **Open DevTools**: F12 or Right-click → Inspect
3. **Check Console**: Should have 0 errors (only the success message)
4. **Enable Responsive Mode**: Test different device sizes

---

## Test 1: Homepage Load

### Steps:
1. Navigate to the homepage
2. Wait for page to fully load
3. Observe animations

### Expected Results:
- [ ] Page loads in < 3 seconds
- [ ] Hero section displays with gradient background
- [ ] Floating cards animate smoothly
- [ ] Hero text is readable (white on dark background)
- [ ] Stats display correctly (500+, 98%, 24/7)
- [ ] No console errors

### Visual Check:
- [ ] Logo displays in header
- [ ] Navigation menu visible
- [ ] Buttons have correct styling
- [ ] Text is crisp and readable

---

## Test 2: Navigation

### Desktop Navigation:
1. Hover over each nav link
2. Click "Services" link
3. Click "Portfolio" link
4. Click "Testimonials" link
5. Click "Blog" link
6. Click "Contact" link
7. Click logo to return home

### Expected Results:
- [ ] Hover effects work (color change, background, underline)
- [ ] Smooth scroll to each section
- [ ] Active state updates on scroll
- [ ] Logo returns to top of page
- [ ] Navigation is sticky and follows scroll

### Mobile Navigation (< 768px):
1. Resize to mobile view
2. Click hamburger menu icon
3. Observe menu slide in
4. Click a nav link
5. Observe menu close
6. Click hamburger again
7. Click close button (X)

### Expected Results:
- [ ] Hamburger icon displays
- [ ] Menu slides in from right
- [ ] Menu is overlay with blur effect
- [ ] Links are tappable (44x44px minimum)
- [ ] Menu closes after link click
- [ ] Close button works
- [ ] No horizontal scroll

---

## Test 3: Services Section

### Steps:
1. Scroll to Services section
2. Observe card animations
3. Hover over each service card
4. Check all 7 services display

### Expected Results:
- [ ] Section title "Our Services" displays
- [ ] 7 service cards visible
- [ ] Cards animate in on scroll (if not in view)
- [ ] Hover effects work (lift, shadow)
- [ ] Icons display with purple background
- [ ] Text is readable
- [ ] Layout is responsive (grid adjusts)

### Services to Verify:
1. Website Design
2. Web Development
3. App Development
4. Software Development
5. Cloud Services
6. DevOps Services
7. IT Consulting

---

## Test 4: Portfolio Section

### Steps:
1. Scroll to Portfolio section
2. Observe grid layout
3. Hover over each portfolio item
4. Check overlay appears

### Expected Results:
- [ ] Section title "Our Portfolio" displays
- [ ] 4 portfolio items visible
- [ ] Images load correctly (from CDN)
- [ ] Hover shows overlay with project info
- [ ] Tags display correctly
- [ ] Layout is responsive (2x2 on desktop, 1 column on mobile)
- [ ] AOS animations work

### Portfolio Items:
1. E-commerce Platform
2. Social Media App
3. Cloud Infrastructure
4. Analytics Dashboard

---

## Test 5: Testimonials Section

### Steps:
1. Scroll to Testimonials section
2. Check 3 testimonials display
3. Verify star ratings
4. Check author images load

### Expected Results:
- [ ] Section title "What Our Clients Say" displays
- [ ] 3 testimonial cards visible
- [ ] 5 stars display on each
- [ ] Author images load (from Pexels)
- [ ] Text is readable
- [ ] Cards have consistent styling
- [ ] Layout responsive (3 columns → 1 column)

### Testimonials to Verify:
1. Mark Johnson - TechStart Inc.
2. Michael Chen - RetailPro
3. Emily Rodriguez - DataFlow Solutions

---

## Test 6: Blog Section

### Steps:
1. Scroll to Blog section
2. Check 3 blog posts display
3. Hover over "Read More" links
4. Verify images load

### Expected Results:
- [ ] Section title "Latest Insights" displays
- [ ] 3 blog cards visible
- [ ] Images load correctly
- [ ] Dates and categories display
- [ ] "Read More" links have hover effect (underline animation)
- [ ] Layout responsive

### Blog Posts:
1. AI in Business (March 15, 2024)
2. Cloud Security (March 10, 2024)
3. DevOps Trends (March 5, 2024)

---

## Test 7: Contact Section & Form

### Steps:
1. Scroll to Contact section
2. Review contact information
3. Test form validation
4. Submit form

### Contact Info Test:
- [ ] Location displays correctly (173C, Mohafiz Town, Gujranwala)
- [ ] Working hours display (Mon - Fri, 9AM - 6PM PKT)
- [ ] Email displays (info@visionedge.tech, support@visionedge.tech)
- [ ] Icons display correctly

### Form Validation Test:
1. Try to submit empty form
   - [ ] Error messages appear
   - [ ] Fields marked as invalid

2. Enter invalid email (e.g., "test@test")
   - [ ] Email validation error appears

3. Fill all fields correctly:
   - Name: Test User
   - Email: test@example.com
   - Company: Test Company
   - Service: Web Development
   - Message: This is a test message

4. Submit form
   - [ ] Button shows "Sending..." state
   - [ ] Success notification appears
   - [ ] Form resets after submission
   - [ ] Notification auto-closes after 5 seconds

### Expected Results:
- [ ] Form validation works for required fields
- [ ] Email validation works
- [ ] Dropdown works
- [ ] Textarea expands correctly
- [ ] Submit button has ripple effect on click
- [ ] Success/error notifications appear
- [ ] Form is mobile-friendly

**Note**: First submission requires FormSubmit email verification.

---

## Test 8: Footer

### Steps:
1. Scroll to footer
2. Review all sections
3. Test footer links

### Expected Results:
- [ ] Logo and tagline display
- [ ] Social media icons present (LinkedIn, Facebook, Instagram)
- [ ] Services links work (scroll to #services)
- [ ] Company links work
- [ ] Tech logos display with colors
- [ ] Privacy Policy link works
- [ ] Terms of Service link works
- [ ] Copyright notice displays (© 2024 Vision Edge)
- [ ] Layout responsive

### Footer Sections:
1. **Brand Section**: Logo, description, social links
2. **Services**: 6 service links
3. **Company**: 6 company links
4. **Tech Trust**: 14 technology logos
5. **Bottom**: Copyright and legal links

---

## Test 9: Back to Top Button

### Steps:
1. Scroll down past 500px
2. Observe button appear
3. Hover over button
4. Click button
5. Scroll up
6. Observe button disappear

### Expected Results:
- [ ] Button appears after scrolling down
- [ ] Button has rocket icon
- [ ] Hover effect works (animation, glow)
- [ ] Click scrolls to top smoothly
- [ ] Button disappears when near top
- [ ] Button positioned correctly (bottom-right)

---

## Test 10: Animations

### Floating Cards (Hero):
- [ ] 5 cards float independently
- [ ] Movement is smooth, not jerky
- [ ] Cards don't overlap
- [ ] Animation continues infinitely

### Scroll Animations (AOS):
- [ ] Service cards animate in
- [ ] Portfolio items zoom in
- [ ] Testimonials fade up
- [ ] Blog cards fade up
- [ ] Animations trigger once

### Button Animations:
- [ ] Hover state shows glow
- [ ] Click shows ripple effect
- [ ] Transform lift on hover
- [ ] Transitions are smooth

### Link Animations:
- [ ] Nav links have underline expansion
- [ ] Blog links have underline expansion
- [ ] Hover states are consistent

---

## Test 11: Responsive Design

### Breakpoints to Test:
1. **Mobile (375px)** - iPhone SE
2. **Mobile (414px)** - iPhone Plus
3. **Tablet (768px)** - iPad
4. **Tablet (820px)** - iPad Air
5. **Desktop (1024px)** - Small desktop
6. **Desktop (1440px)** - Standard desktop
7. **Desktop (1920px)** - Full HD
8. **Wide (2560px)** - 2K display

### For Each Breakpoint:
- [ ] No horizontal scroll
- [ ] All text readable
- [ ] Images scale properly
- [ ] Buttons are tappable
- [ ] Layout adjusts correctly
- [ ] Navigation works
- [ ] Form is usable

### Specific Mobile Checks (< 768px):
- [ ] Hero buttons stack vertically
- [ ] Service cards single column
- [ ] Portfolio single column
- [ ] Testimonials single column
- [ ] Blog single column
- [ ] Footer sections stack
- [ ] Touch targets ≥ 44x44px
- [ ] Text ≥ 16px (no zoom on focus)

---

## Test 12: Performance

### Lighthouse Audit:
1. Open DevTools
2. Go to Lighthouse tab
3. Select all categories
4. Run audit (mobile and desktop)

### Expected Scores:
- [ ] Performance ≥ 90
- [ ] Accessibility = 100
- [ ] Best Practices ≥ 90
- [ ] SEO ≥ 90

### Manual Performance Checks:
- [ ] Page load time < 3 seconds
- [ ] Images lazy load
- [ ] No layout shift on load
- [ ] Animations run at 60fps
- [ ] No memory leaks

### Performance Tips:
- Use throttling to simulate 3G/4G
- Check Network tab for slow requests
- Use Performance tab to identify bottlenecks

---

## Test 13: Accessibility

### Keyboard Navigation:
1. Tab through all interactive elements
2. Use Enter to activate links/buttons
3. Use Escape to close mobile menu

### Expected Results:
- [ ] All elements are reachable by keyboard
- [ ] Focus indicators are visible
- [ ] Tab order is logical
- [ ] No keyboard traps
- [ ] Skip links work (if present)

### Screen Reader Test:
1. Enable screen reader (NVDA, JAWS, or VoiceOver)
2. Navigate through page
3. Test form fields

### Expected Results:
- [ ] All content is announced
- [ ] Images have alt text
- [ ] Form labels are associated
- [ ] Error messages are announced
- [ ] Landmarks are identified

### Color Contrast:
Use WebAIM Contrast Checker:
- [ ] Body text ≥ 4.5:1
- [ ] Heading text ≥ 4.5:1
- [ ] Button text ≥ 4.5:1
- [ ] Link text ≥ 4.5:1

### Touch Targets:
- [ ] All buttons ≥ 44x44px
- [ ] Nav links ≥ 44x44px on mobile
- [ ] Form inputs easy to tap
- [ ] Adequate spacing between targets

---

## Test 14: Browser Compatibility

### Browsers to Test:
1. **Chrome** (latest)
2. **Firefox** (latest)
3. **Safari** (latest)
4. **Edge** (latest)
5. **Mobile Safari** (iOS)
6. **Chrome Mobile** (Android)

### For Each Browser:
- [ ] Page loads correctly
- [ ] Layout is consistent
- [ ] Animations work
- [ ] Form submits
- [ ] Hover effects work
- [ ] Backdrop blur works (or fallback)
- [ ] CSS Grid/Flexbox works
- [ ] No console errors

---

## Test 15: Legal Pages

### Privacy Policy:
1. Click "Privacy Policy" in footer
2. Review page loads

### Expected Results:
- [ ] Page loads (privacy-policy.html)
- [ ] Content displays correctly
- [ ] Navigation works
- [ ] Back to top button works
- [ ] Responsive layout

### Terms of Service:
1. Click "Terms of Service" in footer
2. Review page loads

### Expected Results:
- [ ] Page loads (terms-of-service.html)
- [ ] Content displays correctly
- [ ] Navigation works
- [ ] Back to top button works
- [ ] Responsive layout

---

## Test 16: External Integrations

### AOS (Animate On Scroll):
- [ ] Library loads from CDN
- [ ] Animations trigger on scroll
- [ ] No console errors

### Font Awesome:
- [ ] Icons display correctly
- [ ] No missing icons
- [ ] Loads from CDN

### Google Fonts:
- [ ] Inter font loads
- [ ] Text renders correctly
- [ ] Font-display: swap works

### Chatbase Widget:
- [ ] Widget loads (bottom-right)
- [ ] Chat icon appears
- [ ] Widget is functional
- [ ] Doesn't block content

---

## Test 17: SEO

### Meta Tags:
1. View page source
2. Check <head> section

### Expected Tags:
- [ ] Title tag present and descriptive
- [ ] Meta description present
- [ ] Viewport meta tag present
- [ ] Charset specified (UTF-8)
- [ ] Language specified (en)

### Content SEO:
- [ ] Proper heading hierarchy (H1, H2, H3)
- [ ] Only one H1 per page
- [ ] Alt text on all images
- [ ] Descriptive link text
- [ ] Semantic HTML used

---

## Test 18: Security

### HTTPS:
- [ ] Site loads over HTTPS (in production)
- [ ] No mixed content warnings
- [ ] SSL certificate valid

### Forms:
- [ ] No sensitive data stored locally
- [ ] Form submission uses POST
- [ ] No API keys exposed
- [ ] FormSubmit uses HTTPS

---

## Test 19: Error Handling

### 404 Testing:
1. Navigate to /nonexistent-page

### Expected Results:
- [ ] Appropriate error handling
- [ ] No broken page
- [ ] Way to return home

### Form Errors:
1. Test with no internet connection
2. Submit form

### Expected Results:
- [ ] Error notification appears
- [ ] User-friendly error message
- [ ] Form doesn't break

---

## Test 20: Final Verification

### Pre-Launch Checklist:
- [ ] All above tests passed
- [ ] No critical issues found
- [ ] Stakeholder approval received
- [ ] Content reviewed and approved
- [ ] Contact information verified
- [ ] Analytics configured
- [ ] FormSubmit verified
- [ ] SSL certificate active
- [ ] DNS configured correctly
- [ ] Backup created

### Post-Launch Monitoring (24 hours):
- [ ] Monitor error logs
- [ ] Check form submissions
- [ ] Review analytics
- [ ] Test from different locations
- [ ] Verify email delivery
- [ ] Check performance metrics

---

## Issue Reporting Template

When you find an issue, document it using this template:

**Issue #**: [Number]
**Severity**: Critical / High / Medium / Low
**Component**: [e.g., Navigation, Contact Form]
**Browser**: [Chrome, Safari, etc.]
**Device**: [Desktop, Mobile, Tablet]
**Steps to Reproduce**:
1. Step 1
2. Step 2
3. Step 3

**Expected Behavior**: [What should happen]
**Actual Behavior**: [What actually happens]
**Screenshot**: [If applicable]

---

## Test Results Summary

**Date**: _____________
**Tester**: _____________
**Environment**: Development / Staging / Production

### Results:
- Total Tests: 20
- Passed: ___
- Failed: ___
- Blocked: ___

### Critical Issues: ___
### High Issues: ___
### Medium Issues: ___
### Low Issues: ___

### Overall Status: ✅ PASS / ❌ FAIL / ⏸️ BLOCKED

### Notes:
_____________________________________________
_____________________________________________
_____________________________________________

### Sign-off: _______________ Date: _______________
