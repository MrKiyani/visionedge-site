# Vision Edge - Deployment Guide

## Pre-Deployment Checklist

### 1. Code Quality Checks
- [x] All HTML files are valid
- [x] CSS files are properly formatted
- [x] JavaScript modules load correctly
- [x] No console errors in dev tools
- [x] All images load correctly
- [x] Forms are functional

### 2. Configuration Verification
- [x] Email configured: info@visionedge.tech
- [x] FormSubmit endpoint configured
- [x] Contact information accurate
- [x] Social media links present (placeholders)
- [x] Logo image present

### 3. Content Review
- [x] All copy is accurate
- [x] Contact details correct
- [x] Services listed correctly
- [x] Portfolio items present
- [x] Blog posts present
- [x] Testimonials present

---

## FormSubmit Configuration

**Important**: FormSubmit requires email verification on first use.

### Setup Steps:
1. Deploy the site to production
2. Submit the contact form for the first time
3. Check the inbox for info@visionedge.tech
4. Click the verification link in the FormSubmit email
5. Test the form again to confirm it's working

### FormSubmit Features Used:
- Free tier (no API key required)
- Endpoint: `https://formsubmit.co/info@visionedge.tech`
- No signup required
- Simple POST request

---

## Deployment Options

### Option 1: Static Hosting (Recommended)

#### Netlify
1. Connect GitHub repository
2. Build command: `npm run build` (or leave empty for static)
3. Publish directory: `.` (root)
4. Deploy!

**Pros**: Free, automatic deployments, CDN, HTTPS
**Cons**: None for static sites

#### Vercel
1. Import Git repository
2. Framework: Other
3. Root directory: `./`
4. Deploy!

**Pros**: Free, fast, excellent DX
**Cons**: None for static sites

#### GitHub Pages
1. Push to GitHub
2. Settings → Pages
3. Source: main branch / root
4. Save

**Pros**: Free, simple, integrated with GitHub
**Cons**: Custom domain requires configuration

#### Cloudflare Pages
1. Connect repository
2. Build command: (empty)
3. Build output: (empty)
4. Deploy!

**Pros**: Free, fast CDN, great performance
**Cons**: Requires Cloudflare account

---

### Option 2: Traditional Hosting

#### cPanel / Shared Hosting
1. Upload files via FTP/SFTP
2. Extract to public_html or www directory
3. Set permissions (755 for directories, 644 for files)
4. Access via domain

**Required Files**:
```
/index.html
/privacy-policy.html
/terms-of-service.html
/styles/ (all CSS files)
/scripts/ (all JS files)
/images/ (logo and other images)
/package.json
/.gitignore
```

---

### Option 3: Container Deployment

#### Docker
```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build and run:
```bash
docker build -t vision-edge .
docker run -p 80:80 vision-edge
```

---

## Environment-Specific Configuration

### Development
```bash
npm run dev
# or
npx serve . -p 3000
```

### Production
No build step required - deploy static files directly.

---

## Post-Deployment Testing

### Functional Tests
1. **Homepage loads correctly**
   - [ ] Hero section displays
   - [ ] Navigation works
   - [ ] All sections visible

2. **Navigation**
   - [ ] All nav links work
   - [ ] Mobile menu opens/closes
   - [ ] Smooth scrolling works
   - [ ] Active states update

3. **Contact Form**
   - [ ] Form submits successfully
   - [ ] Validation works
   - [ ] Success/error messages appear
   - [ ] Email received (after verification)

4. **Animations**
   - [ ] Floating cards animate
   - [ ] Hover effects work
   - [ ] Scroll animations trigger
   - [ ] Back to top button works

5. **Responsive Design**
   - [ ] Mobile layout correct
   - [ ] Tablet layout correct
   - [ ] Desktop layout correct
   - [ ] Touch targets adequate

---

## Performance Optimization

### Before Deployment:
1. **Optimize Images**
   - Current logo: 91KB (acceptable)
   - Use WebP format for better compression
   - Lazy load images (already implemented)

2. **Minify Assets** (Optional)
   ```bash
   # CSS Minification
   npm install -g clean-css-cli
   cleancss -o styles.min.css styles/*.css
   
   # JS Minification
   npm install -g terser
   terser scripts/*.js -o scripts.min.js
   ```

3. **Enable Compression**
   - Most hosting providers enable gzip automatically
   - Verify with: https://giftofspeed.com/gzip-test/

4. **CDN Configuration**
   - External resources already use CDN (AOS, Font Awesome, Google Fonts)
   - Consider hosting static assets on CDN for better performance

---

## DNS Configuration

### Custom Domain Setup:

#### For Netlify/Vercel/Cloudflare Pages:
1. Add custom domain in dashboard
2. Update DNS records:
   ```
   Type: A Record
   Name: @
   Value: [Provided IP]
   
   Type: CNAME
   Name: www
   Value: [Provided domain]
   ```

#### For Traditional Hosting:
1. Point domain to hosting IP
   ```
   Type: A Record
   Name: @
   Value: [Hosting IP]
   ```

2. Add www subdomain
   ```
   Type: CNAME
   Name: www
   Value: yourdomain.com
   ```

---

## SSL/HTTPS Configuration

### Automatic (Recommended):
- Netlify: Automatic Let's Encrypt
- Vercel: Automatic
- Cloudflare Pages: Automatic
- GitHub Pages: Automatic with custom domain

### Manual:
- Use Let's Encrypt (free)
- Configure in cPanel or hosting control panel
- Force HTTPS redirect

---

## Monitoring & Analytics

### Recommended Tools:

1. **Google Analytics**
   - Add tracking code to index.html
   - Track page views, user behavior
   - Monitor conversions

2. **Google Search Console**
   - Verify domain ownership
   - Monitor search performance
   - Check for indexing issues

3. **Sentry** (Error Tracking)
   ```javascript
   // Add to scripts/main.js
   Sentry.init({
     dsn: "YOUR_SENTRY_DSN",
     environment: "production"
   });
   ```

4. **Hotjar** (Heatmaps)
   - Add tracking code
   - Analyze user behavior
   - Optimize UX

---

## Backup Strategy

### What to Backup:
- [ ] All source files
- [ ] Database (if applicable)
- [ ] Configuration files
- [ ] Images and assets

### Backup Frequency:
- **Git Repository**: Continuous (automatic)
- **Hosting Backup**: Weekly (if available)
- **Local Backup**: Monthly

---

## Maintenance Schedule

### Daily:
- Check for console errors
- Monitor form submissions
- Review analytics

### Weekly:
- Run Lighthouse audit
- Check broken links
- Review performance metrics

### Monthly:
- Update dependencies
- Review and update content
- Security audit
- Backup verification

### Quarterly:
- Major content review
- SEO audit
- Accessibility audit
- Performance optimization

---

## Rollback Procedure

### If Deployment Fails:

1. **Identify Issue**
   - Check deployment logs
   - Review error messages
   - Test locally

2. **Quick Fix or Rollback**
   - Fix small issues immediately
   - Rollback for major issues

3. **Rollback Steps**:
   ```bash
   # For Git-based deployment
   git revert HEAD
   git push origin main
   
   # For manual deployment
   # Restore from backup
   # Re-upload previous version
   ```

---

## Support Contacts

### Technical Support:
- **Email**: support@visionedge.tech
- **Response Time**: 24-48 hours

### Hosting Support:
- Depends on hosting provider
- Keep credentials secure
- Document hosting configuration

---

## Common Issues & Solutions

### Issue: Contact Form Not Working
**Solution**: Verify FormSubmit email, check console for errors

### Issue: Animations Not Running
**Solution**: Check browser compatibility, verify CSS loaded

### Issue: Mobile Menu Not Working
**Solution**: Check JavaScript loaded, verify event listeners

### Issue: Slow Loading
**Solution**: Optimize images, enable compression, use CDN

### Issue: HTTPS Not Working
**Solution**: Verify SSL certificate, check hosting configuration

---

## Launch Checklist

### Final Pre-Launch:
- [ ] QA testing complete
- [ ] All issues resolved
- [ ] Stakeholder approval received
- [ ] Backup created
- [ ] DNS configured
- [ ] SSL certificate active
- [ ] Analytics configured
- [ ] FormSubmit verified

### Launch:
- [ ] Deploy to production
- [ ] Verify site loads
- [ ] Test all functionality
- [ ] Submit sitemap to Google
- [ ] Announce launch

### Post-Launch:
- [ ] Monitor for errors (24 hours)
- [ ] Check analytics setup
- [ ] Verify form submissions
- [ ] Review performance metrics
- [ ] Gather user feedback

---

## Success Criteria

✅ **Site loads in < 3 seconds**
✅ **Lighthouse scores ≥ 90**
✅ **0 console errors**
✅ **All functionality works**
✅ **Mobile responsive**
✅ **Forms submit successfully**
✅ **Analytics tracking**

---

## Emergency Contacts

### Critical Issues:
- **Technical Lead**: [Add contact]
- **Project Manager**: [Add contact]
- **Client Contact**: [Add contact]

### Escalation Path:
1. Developer/Technical Lead
2. Project Manager
3. Client Stakeholder

---

## Notes

- Static site requires minimal server configuration
- No database or backend required
- CDN hosting recommended for best performance
- FormSubmit handles form submissions
- Regular monitoring ensures optimal performance

**Document Version**: 1.0
**Last Updated**: Phase 4 Completion
**Next Review**: Post-deployment
