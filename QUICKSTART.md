# Royal Kitchen Website - Quick Start Guide

## 🚀 Getting Started (3 Simple Steps)

### Step 1: View Your Website Locally
Simply open `index.html` in any modern web browser. That's it! No installation or build process required.

### Step 2: Customize Content
See sections below for common customizations.

### Step 3: Deploy to Internet
Use the **Publish Tab** to make your website live instantly.

---

## 📝 Common Customizations

### 1. Update Business Logo
**File**: `js/App.jsx` (Line ~37)

**Find**:
```javascript
<i className="fas fa-crown"></i>
```

**Replace with**:
```javascript
<img src="images/logo.png" alt="Royal Kitchen Logo" style={{height: '50px'}} />
```

Then upload your logo to `images/logo.png`

---

### 2. Change Phone Numbers
**File**: `js/App.jsx` (Lines ~350-370)

**Find the contact info section** and update phone numbers:
```javascript
<a href="tel:+2348068477033">0806 847 7033</a>
```

Replace `tel:+234XXXXXXXXXX` with your numbers.

---

### 3. Update Gallery Images
**File**: `js/App.jsx` (Line ~313)

**Find**:
```javascript
const galleryImages = [
    { url: 'https://images.unsplash.com/...', title: 'Gourmet Presentation' },
```

**Replace with**:
```javascript
const galleryImages = [
    { url: 'images/gallery-1.jpg', title: 'Gourmet Presentation' },
    { url: 'images/gallery-2.jpg', title: 'Event Setup' },
    // etc.
];
```

Then upload your photos to the `images/` directory.

---

### 4. Update Google Maps Location
**File**: `js/App.jsx` (Line ~428)

**Current**: Generic Akoka location

**To customize**:
1. Go to Google Maps: https://www.google.com/maps
2. Search for your exact address: "104, St. Finbars College Road, Akoka, Lagos"
3. Click "Share" → "Embed a map"
4. Copy the iframe src URL
5. Replace the src in the code

---

### 5. Update Social Media Links
**File**: `js/App.jsx` (Lines ~540-552)

**Find**:
```javascript
<a href="https://facebook.com" target="_blank">
```

**Replace with**:
```javascript
<a href="https://facebook.com/royalkitchenlagos" target="_blank">
```

Update for Facebook, Instagram, and WhatsApp links.

---

### 6. Change Color Scheme
**File**: `css/style.css` (Lines 1-20)

**Find**:
```css
:root {
    --color-black: #0a0a0a;
    --color-orange: #ff6b35;
    --color-gold: #d4af37;
}
```

Change these hex color codes to your preferred colors. The entire site will update automatically.

---

### 7. Edit About Section Text
**File**: `js/App.jsx` (Lines ~270-305)

Find the `<About>` component and edit the paragraph text directly.

---

### 8. Add More Services
**File**: `js/App.jsx` (Lines ~230-250)

**Find**:
```javascript
const services = [
    {
        icon: 'fa-calendar-alt',
        title: 'Event Planning & Coordination',
        description: 'Professional event management...',
        features: ['Weddings', 'Birthdays', ...]
    },
```

**Add new service**:
```javascript
    {
        icon: 'fa-utensils',
        title: 'Your New Service',
        description: 'Service description here',
        features: ['Feature 1', 'Feature 2', 'Feature 3']
    }
```

Find more Font Awesome icons at: https://fontawesome.com/icons

---

## 🎨 Design Customization

### Change Font Styles
**File**: `css/style.css` (Lines 8-9)

```css
--font-heading: 'Playfair Display', serif;
--font-body: 'Inter', sans-serif;
```

Find fonts at Google Fonts: https://fonts.google.com/

Don't forget to update the link in `index.html` (Line 16)!

### Adjust Spacing
**File**: `css/style.css` (Lines 11-16)

```css
--spacing-sm: 1rem;
--spacing-md: 2rem;
--spacing-lg: 3rem;
```

Increase/decrease values to make sections more spacious or compact.

---

## 📱 Testing Checklist

Before going live, test:

- [ ] **All phone numbers click to call**
- [ ] **Email opens mail client**
- [ ] **WhatsApp button works**
- [ ] **Booking form submits to WhatsApp**
- [ ] **Navigation smooth scrolls to sections**
- [ ] **Mobile menu works on small screens**
- [ ] **All images load properly**
- [ ] **Test on iPhone Safari**
- [ ] **Test on Android Chrome**
- [ ] **Test on desktop browsers (Chrome, Firefox, Safari)**

---

## 🐛 Troubleshooting

### Images Not Showing
- Check file paths match exactly (case-sensitive)
- Verify images are uploaded to `images/` directory
- Check browser console for errors (F12 → Console tab)

### WhatsApp Not Opening
- Verify phone number format: `+234XXXXXXXXXX`
- Test on mobile device (some desktop browsers have restrictions)

### Mobile Menu Not Working
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Check JavaScript console for errors

### Styling Looks Wrong
- Clear browser cache
- Verify `css/style.css` is loading (check browser Network tab)
- Check for CSS syntax errors

---

## 🚀 Deployment Options

### Option 1: Publish Tab (Easiest)
1. Click **Publish** button in the Publish tab
2. Get your live URL instantly
3. Share with customers!

### Option 2: Netlify (Free)
1. Go to https://app.netlify.com/drop
2. Drag entire project folder
3. Get live URL instantly
4. Optional: Connect custom domain

### Option 3: GitHub Pages (Free)
1. Create GitHub account
2. Create new repository
3. Upload all files
4. Enable GitHub Pages in settings
5. Access at: `username.github.io/repository-name`

### Option 4: Traditional Hosting
1. Use cPanel File Manager or FTP client
2. Upload all files to `public_html/` directory
3. Access via your domain

---

## 📊 Performance Tips

### Speed Up Loading
1. Compress images with TinyPNG
2. Use WebP format for images
3. Enable browser caching (via hosting)
4. Consider CDN for images

### SEO Optimization
1. Add Google Analytics code to `index.html`
2. Submit sitemap to Google Search Console
3. Get reviews on Google My Business
4. Share on social media regularly

---

## 🎯 Marketing Tips

### Get More Bookings
1. Share website URL on all social media
2. Add URL to business cards
3. Include in email signatures
4. Use QR code pointing to website
5. Run Facebook/Instagram ads to website

### Track Success
- Use Google Analytics to see visitor count
- Track phone call increases
- Monitor WhatsApp inquiries
- Ask customers "How did you find us?"

---

## ❓ Need Help?

### Resources
- **React Documentation**: https://react.dev/
- **Font Awesome Icons**: https://fontawesome.com/icons
- **Google Fonts**: https://fonts.google.com/
- **CSS Reference**: https://developer.mozilla.org/en-US/docs/Web/CSS

### Quick Support
For technical questions about the code, check:
- Browser console (F12 key)
- README.md for full documentation
- Images/README.md for image guidelines

---

**Happy customizing! 🎉**

*Royal Kitchen & Foods Company Limited*  
*"The fresh taste makes us different"*
