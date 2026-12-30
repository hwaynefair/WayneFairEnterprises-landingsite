# Wayne Fair Enterprises - Landing Page

A professional, Google-friendly landing page for Wayne Fair Enterprises with integrated Privacy Policy and Terms of Service pages.

## Files Created

1. **wayne-fair-enterprises.html** - Main landing page
2. **privacy.html** - Privacy Policy page
3. **terms.html** - Terms of Service page

## Features

### Design
- Clean, modern, professional design
- Responsive layout (mobile, tablet, desktop)
- Gradient hero section with clear messaging
- Card-based project showcase
- Smooth scrolling navigation
- Professional color scheme (muted blues/grays)

### Compliance
- **Google Ads Ready** - Clear, non-deceptive language
- **OAuth/Verification Friendly** - Transparent business information
- **SEO Optimized** - Proper meta tags and semantic HTML
- **Accessibility** - Proper heading hierarchy and alt text support

### Sections Included

1. **Hero Section** - Business name, tagline, description, CTA
2. **About Section** - Business overview and philosophy
3. **Projects Section** - Four project cards:
   - Monet's Cat
   - SceneFlowAI
   - Fair Impressions Art Gallery
   - Tuscaloosa AI
4. **Business Information** - DBA details and location
5. **Contact Section** - Email contact
6. **Footer** - Navigation links and copyright
7. **Privacy Policy** - Separate page with complete policy
8. **Terms of Service** - Separate page with complete terms

## How to Deploy

### Option 1: Upload to Web Host
1. Upload all three HTML files to your web server
2. Rename `wayne-fair-enterprises.html` to `index.html`
3. Ensure files are in the same directory
4. Access at: `https://waynefairenterprises.com`

### Option 2: GitHub Pages (Free)
1. Create a new GitHub repository
2. Upload files to the repository
3. Rename `wayne-fair-enterprises.html` to `index.html`
4. Go to Settings > Pages
5. Enable GitHub Pages from main branch
6. Connect custom domain: `waynefairenterprises.com`

### Option 3: Netlify/Vercel (Free)
1. Drag and drop all files to Netlify or Vercel
2. Rename `wayne-fair-enterprises.html` to `index.html`
3. Connect custom domain in settings
4. Automatic HTTPS and CDN included

### Option 4: Google Sites (No Coding)
Follow the step-by-step checklist you provided to recreate this on Google Sites if preferred.

## Customization

### Change Colors
Edit the CSS `:root` variables:
```css
:root {
    --primary-color: #2c3e50;      /* Dark blue-gray */
    --secondary-color: #3498db;    /* Bright blue */
    --text-color: #333;            /* Dark gray */
    --light-bg: #f8f9fa;           /* Light gray */
}
```

### Update Project Links
Find and replace URLs in the projects section:
- Monet's Cat: `https://www.monetscat.com`
- SceneFlowAI: `https://sceneflowai.app`
- Fair Impressions Art Gallery: `https://waynefairart.com`
- Tuscaloosa AI: `https://www.tuscaloosaai.com`

### Add Logo
Add an image tag in the header:
```html
<a href="/" class="logo">
    <img src="logo.png" alt="Wayne Fair Enterprises" height="40">
</a>
```

### Change Contact Email
Replace all instances of `contact@waynefair.com` with your actual email.

## Testing Checklist

- [ ] Open in Chrome, Firefox, Safari, Edge
- [ ] Test on mobile device (or Chrome DevTools mobile view)
- [ ] Verify all links work
- [ ] Check Privacy Policy and Terms pages load
- [ ] Verify smooth scrolling works
- [ ] Test contact email link opens mail client
- [ ] Run through Google PageSpeed Insights
- [ ] Check HTML validation at validator.w3.org

## Google Ads / Verification Notes

This landing page is specifically designed to pass Google's verification requirements:

1. **Clear Business Identity** - Name, DBA status, location clearly stated
2. **Transparent Descriptions** - No hype, no unverifiable claims
3. **Contact Information** - Email clearly visible
4. **Privacy Policy** - Complete, accessible policy page
5. **Terms of Service** - Clear terms available
6. **Professional Presentation** - Clean, trustworthy design
7. **No Deceptive Content** - All claims are factual and verifiable

## Next Steps

1. **Test Locally** - Open `wayne-fair-enterprises.html` in a browser
2. **Add Real Content** - Replace placeholder links with actual URLs
3. **Add Analytics** - Insert Google Analytics code before `</head>`
4. **Add Favicon** - Create and link a favicon.ico file
5. **Deploy** - Choose a hosting option and go live
6. **Verify Domain** - Connect to Google Search Console
7. **Submit Sitemap** - Help Google index your pages

## Support

For questions or modifications, contact the business at contact@waynefair.com

---

**Created:** December 18, 2025
**Version:** 1.0
