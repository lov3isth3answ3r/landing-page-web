# Love Is The Answer (LITA) - Coming Soon Landing Page

A modern, responsive "coming soon" landing page for the Love Is The Answer brand.

## 📁 Project Structure

```
landing-page-web/
├── index.html          # Main HTML file (single entry point)
├── css/
│   └── styles.css      # All styles — no preprocessor
├── js/
│   └── main.js         # Vanilla JS: slideshow, animations, form handler
├── assets/
│   ├── LITA-logo.svg          # Brand logo
│   ├── LITA-video.mp4         # Hero video
│   └── *.webp                 # Slideshow images
├── CLAUDE.md           # Project source of truth
└── README.md           # This file
```

## ✨ Features

- **Responsive Design**: Works on all devices (375px → 1440px)
- **Modern CSS**: Grid, Flexbox, custom properties, CSS animations
- **Email Notification**: Form with mailto fallback; `#successMessage` ready for API integration
- **Social Media Links**: Instagram + email, extensible
- **Accessible**: ARIA labels, semantic HTML, keyboard navigation
- **Performance**: Zero external dependencies, no CDN, no build step
- **Animated**: Smooth transitions, rainbow hearts, floating particles, typewriter, parallax

## 🎬 Media Slideshow

To add or remove slideshow items, edit the `MEDIA_ITEMS` array at the top of `js/main.js`:

```js
const MEDIA_ITEMS = [
    { type: 'video', src: 'assets/my-clip.mp4' },
    { type: 'image', src: 'assets/my-photo.jpg' },
    // add as many as you like
];
```

- **Videos** auto-advance when the clip ends (10s hard cap)
- **Images** display for 6 seconds then fade to the next item
- Dots and arrows appear automatically when there is more than one item

## 🎨 Design Highlights

- Beautiful gradient backgrounds
- Glass-morphism effects
- Smooth animations and transitions
- Custom logo with animated sparkles
- Mobile-first responsive approach
- Professional typography with fluid sizing

## 🚀 Getting Started

1. **Open the page**: Simply open `index.html` in any modern web browser
2. **Customize**: Edit the content in `index.html` to match your needs
3. **Add your logo**: Replace `assets/LITA-logo.jpg` with your actual logo
4. **Deploy**: merge to `main`; GitHub Pages publishes it (see `docs/DEPLOY.md`)

## 🛠️ Customization

### Colors
Edit the CSS custom properties in `css/styles.css`:
```css
:root {
    --primary-color: #ff6b9d;
    --secondary-color: #c44569;
    --accent-color: #ffa07a;
    /* ... more colors */
}
```

### Social Links
Update the social media URLs in `index.html`:
```html
<a href="YOUR_INSTAGRAM_URL" class="social-link">📷</a>
```

### Email Integration
Replace the simulated form submission in `js/main.js` with your actual API endpoint or email service (e.g., Mailchimp, SendGrid, etc.)

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is free to use and modify for your needs.

## 🕰️ Recent Improvements

### May 2026 — Brand Audit & Animation Update
- Deleted stale draft file `index-simple-video1.html.html`
- Fixed all CSS/HTML mismatches (orphaned classes removed, unstyled elements added)
- Updated all brand copy to canonical values (taglines, CTA, social handles, footer)
- Added `CLAUDE.md` as single source of truth for the project
- Implemented email form handler with mailto fallback wired to `#successMessage`
- Added rainbow-cycling pulsing hearts on every `L❤️VE` mention
- Replaced single video with configurable PNG/MP4 slideshow (dots + arrows)
- Added floating hearts background animation (ambient CSS particles)
- Added typewriter reveal effect on sub-tagline
- Added mouse-parallax depth effect on main card (desktop only)

## 💖 About Love Is The Answer

Love Is The Answer (LITA) is a brand dedicated to turning L❤️VE into action — Peace • Unity • Respect • Nature.

- Instagram: [@LOVEistheANSW3R](https://instagram.com/LOVEistheANSW3R)
- Email: hello@loveistheanswer.to

---

**Built with ❤️ using HTML5, CSS3, and Vanilla JavaScript**
