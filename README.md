# MathTutor Wien – Next.js Landing Page

A professional German-language one-page landing page for math tutoring in Vienna.

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Open in browser
# http://localhost:3000
```

## 📦 Build for Production

```bash
npm run build
npm run start
```

## ⚙️ Customization Checklist

### 1. WhatsApp Number
Search the entire project for `43YOURPHONENUMBER` and replace with your actual Austrian number.
Example: `4369912345678` (Austria country code 43, no leading 0)

### 2. Contact Form
The form currently uses a mock submit (setTimeout).
To connect a real backend:
- **Option A**: Use [Formspree](https://formspree.io) – free tier available
- **Option B**: Use [EmailJS](https://www.emailjs.com)
- **Option C**: Create a Next.js API route at `app/api/contact/route.ts`

### 3. Privacy & Impressum Pages
Update the `href="#"` links in the footer and contact form with real pages.
Required by Austrian law (DSGVO / GDPR).

### 4. Google Analytics / Tag Manager
Add your GA4 tag in `app/layout.tsx`.

### 5. Google Business Profile
Register at https://business.google.com to appear in local search.

### 6. Domain & Hosting
Recommended: [Vercel](https://vercel.com) (free tier, Next.js-native)
```bash
npm i -g vercel
vercel
```

## 📁 Project Structure

```
mathtutor/
├── app/
│   ├── layout.tsx        # HTML <head>, metadata, fonts
│   ├── page.tsx          # Main page (assembles sections)
│   └── globals.css       # Global styles & animations
├── components/
│   ├── Logo.tsx          # SVG logo component
│   ├── Navigation.tsx    # Sticky nav with mobile menu
│   ├── Hero.tsx          # Hero section with illustration
│   ├── Trust.tsx         # Trust & benefits grid
│   ├── MathFocus.tsx     # Subject focus + chalkboard SVG
│   ├── HowItWorks.tsx    # 4-step process
│   ├── Contact.tsx       # Contact form + WhatsApp CTA
│   ├── Footer.tsx        # Footer
│   ├── ScrollReveal.tsx  # Intersection Observer animations
│   └── FloatingWhatsApp.tsx  # Floating WA button
├── public/
│   └── logo.svg          # Standalone logo file
└── package.json
```

## 🎨 Design System

- **Primary**: Navy `#1e3a8a` / Dark Navy `#0f1535`  
- **Accent**: Gold `#f59e0b`  
- **Background**: Cream `#faf8f3`  
- **Display Font**: Playfair Display (Google Fonts)  
- **Body Font**: DM Sans (Google Fonts)

## 🔍 SEO

The page includes:
- German meta title & description
- Local Vienna keywords
- `geo.region` and `geo.placename` meta tags
- Open Graph tags
- Semantic HTML headings (h1 → h2 → h3)
- Mobile responsive design

## 📋 Future Expansion (Phase 2)

When ready to expand:
- Add subject pages: `/faecher/physik`, `/faecher/englisch`
- Add teacher profiles: `/lehrer/[name]`
- Add booking system (Cal.com or Calendly embed)
- Add Bewertungen / Reviews section
- Set up Google Ads landing page variants
