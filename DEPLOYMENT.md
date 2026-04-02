# Everything Unscripted — Deployment Guide

## What's included
`index.html` — Complete 5-page website:
- **Home** — Cinematic hero, philosophy, featured work grid, recognition strip, testimonials, CTA
- **About** — Grefin's story, stats, founder portrait section, approach and method
- **The Work** — Filterable portfolio grid (Hindu, Christian, Sikh, Muslim, Destination)
- **Stories** — Blog / editorial card grid
- **Contact** — Dual-panel form, FAQ accordion

All pages are in a single file with animated page transitions, scroll-triggered reveals, mobile navigation, testimonial slider, and portfolio filtering — no build tools required.

---

## Option 1: Quick Launch (Netlify Drop)
The fastest way to go live in under 5 minutes.

1. Go to https://netlify.com and sign up free
2. Drag and drop the `index.html` file (or the whole folder) onto the deploy area
3. You'll get a live URL instantly (e.g. `https://something-random.netlify.app`)
4. In **Site Settings → Domain management**, add your custom domain when ready

---

## Option 2: GitHub + Vercel (Recommended for production)

### Step 1: Push to GitHub
```bash
cd /path/to/everything-unscripted
git init
git add .
git commit -m "Initial launch: Everything Unscripted"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/everything-unscripted.git
git push -u origin main
```

### Step 2: Deploy on Vercel
1. Go to https://vercel.com → "Add New Project"
2. Import your GitHub repository
3. No build settings needed — it's a static file
4. Click **Deploy**
5. You'll get a live URL within 60 seconds

### Step 3: Connect Your Domain
In Vercel → Project → Settings → Domains:
- Add `everythingunscripted.com`
- Add `www.everythingunscripted.com`
- Follow the DNS instructions (add CNAME/A records at your registrar)
- SSL is automatic and free

---

## Option 3: GitHub Pages (Free, simple)
1. Create a new GitHub repository named `everything-unscripted`
2. Upload `index.html`
3. Go to **Settings → Pages → Source: main branch**
4. Site goes live at `https://yourusername.github.io/everything-unscripted`

---

## Replacing placeholder images

Currently all portfolio images show dark gradient placeholders. To replace them with real photos:

### Method A: Direct URL
Replace any `work-card-img-placeholder` div with:
```html
<img src="https://your-cloudinary-url.com/wedding-photo.jpg"
     class="work-card-img" alt="Couple names, location" loading="lazy">
```

### Method B: Cloudinary (Recommended)
1. Sign up at https://cloudinary.com (free tier is generous)
2. Upload your photos
3. Use their auto-optimized URLs with responsive sizing:
```
https://res.cloudinary.com/YOUR_CLOUD/image/upload/w_800,q_auto,f_auto/photo-name.jpg
```

### Hero Background
Replace `.hero-image-placeholder` with a real `<img>` or CSS background:
```css
.hero-image-placeholder {
  background-image: url('your-hero-photo.jpg');
  background-size: cover;
  background-position: center;
}
```

---

## Making the contact form actually send emails

The form currently shows a success animation but doesn't send real emails. To wire it up:

### Option A: Formspree (Easiest, no code)
1. Sign up at https://formspree.io
2. Create a form, get your endpoint URL
3. In `index.html`, find the `<form>` tag and change:
```html
<form id="contactForm" onsubmit="submitForm(event)">
```
to:
```html
<form id="contactForm" action="https://formspree.io/f/YOUR_ID" method="POST" onsubmit="submitForm(event)">
```
4. Update the `submitForm` function to actually submit the form data

### Option B: EmailJS (Free tier, works with Gmail)
1. Sign up at https://emailjs.com
2. Add to the `<head>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script>emailjs.init('YOUR_PUBLIC_KEY');</script>
```
3. Replace the `submitForm` function:
```javascript
function submitForm(e) {
  e.preventDefault();
  const btn = e.target.querySelector('.form-submit');
  btn.textContent = 'Sending...';
  btn.disabled = true;

  emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', e.target)
    .then(() => {
      document.getElementById('contactForm').style.display = 'none';
      document.getElementById('successMessage').classList.add('show');
    })
    .catch(() => {
      btn.textContent = 'Something went wrong. Try again.';
      btn.disabled = false;
    });
}
```

### Option C: Resend + Vercel Serverless (Production-grade)
See the full strategy document for the complete API route implementation.

---

## Google Analytics
Add before `</head>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```
Replace `G-XXXXXXXXXX` with your GA4 Measurement ID from https://analytics.google.com.

---

## SEO: Add Google Search Console
1. Go to https://search.google.com/search-console
2. Add your property (domain)
3. Verify via HTML tag (add to `<head>`)
4. Submit sitemap

---

## Custom fonts
The site uses Google Fonts (Cormorant Garamond + Jost). These load automatically with internet access. For offline/self-hosted use, download from https://fonts.google.com and host locally.

---

## Quick content changes

| What | Where in HTML |
|------|--------------|
| Hero headline | `<h1 class="hero-title">` |
| Hero subtext | `<p class="hero-sub">` |
| Testimonials | `<div class="testimonial-slide">` × 3 |
| About text | `<div class="about-split-body">` sections |
| Contact email | `contact-detail-value` links |
| Portfolio items | `<div class="portfolio-item">` × 9 |
| Blog post titles | `<h3 class="blog-card-title">` |
| Press mentions | `<span class="press-item">` |

---

## Brand color reference
| Variable | Value | Use |
|----------|-------|-----|
| `--cream` | `#F5F0E8` | Page background |
| `--ink` | `#1A1815` | Text, dark sections |
| `--warm-gray` | `#6B6459` | Body text, captions |
| `--gold` | `#C4A96B` | Accent, hover states |
| `--red-accent` | `#8B1A1A` | Italic accent colour |

Change any of these in the `:root` block at the top of `<style>`.

---

## Questions?
Everything built here is plain HTML/CSS/JavaScript — no framework required, no build step needed, opens in any browser. Just edit and upload.

For the full production version with Next.js, Sanity CMS, Cloudinary, and Resend email — refer to the strategy document for the complete technical architecture.
