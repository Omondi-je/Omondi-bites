# Omondi Bites – A Culinary Masterpiece

Where culinary artistry meets timeless elegance.

A sophisticated, single‑page restaurant website that embodies the spirit of fine dining. From the moment the page loads – with its cinematic preloader, elegant custom cursor, and rich parallax animations – the experience mirrors the excellence of the cuisine itself. The website showcases a dynamic menu (starters, mains, desserts, tasting menus), an executive chef profile, a curated wine cellar, a visual gallery, guest testimonials, and a fully styled reservation form – all wrapped in a warm, luxurious aesthetic.

---

## Features

- Fully responsive design – Flawless on desktop, tablet, and mobile.
- GSAP powered animations – Scroll‑triggered reveals, counter animations (years of craft, Michelin stars, signature dishes), parallax images, and smooth section entrances.
- Custom cursor – A refined gold‑accented cursor with interactive hover scaling (desktop only).
- Loading screen – A polished preloader that fades out once the page is fully ready.
- Dynamic category tabs – Switch between Starters, Mains, Desserts, and Tasting Menu without page reload. Each tab triggers a fresh animation on the visible cards.
- Rich media gallery – Grid of high‑end food and interior photography with zoom‑on‑hover effects.
- Reservation form – Client‑side form with toast confirmation (easily extendable for backend integration).
- Mobile‑friendly navigation – Off‑canvas menu for small screens.
- Particle background – Subtle animated particles adding depth to the hero section.
- Smooth scroll & anchor navigation – All internal links glide seamlessly.
- Wine section – Curated wine categories with pricing.
- Chef profile – Dedicated section with biography, credentials, and signature.

---

## Tech Stack

| Technology          | Purpose                                      |
| ------------------- | -------------------------------------------- |
| HTML5               | Semantic markup                              |
| CSS3 / Tailwind     | Utility‑first styling + custom animations   |
| GSAP                | Advanced scroll triggers & timeline control  |
| Font Awesome        | Icons for amenities, social links, etc.     |
| Google Fonts        | Playfair Display (display), Cormorant Garamond (serif), Montserrat (sans) |

All libraries are delivered via CDN – no build steps, no configuration.

---

## Getting Started

The project is a single static HTML file. Running it locally is as simple as:

```bash
# Clone or download the file
git clone https://github.com/your-username/omondi-bites.git   # if in a repository
# Or simply save omondi_bites.html on your computer

# Open in your browser
open omondi_bites.html   # macOS
start omondi_bites.html  # Windows
# or double‑click the file
```

No server, no installation – it works instantly.

Note: An active internet connection is required for CDN resources (Tailwind, GSAP, Fonts, Font Awesome). For offline use, download these dependencies locally.

---

## File Structure

```
omondi_bites.html          # Complete frontend (styles, scripts, markup)
```

Everything (CSS, JavaScript, HTML) is self‑contained in this single file.

---

## Customization

### 1. Images
Replace the Unsplash URLs in `src` attributes (hero background, menu cards, chef photo, gallery, etc.) with your own high‑resolution culinary photography.

### 2. Menu Content
Update dish names, descriptions, prices, dietary tags (GF, V, Premium, Signature), and tasting menu details directly in the HTML. The tabs (Starters, Mains, Desserts, Tasting) are powered by the existing structure – maintain the `data-cat` attributes.

### 3. Color Scheme
Tailwind config extends custom gold, wine, cream, and charcoal shades. Modify these in the `<script>` block:

```js
colors: {
  gold: { 400: '#C9A227', ... },
  wine: { 800: '#3D0F0F', ... },
  cream: { 50: '#FFFBF5', ... },
  charcoal: { 900: '#0F0F0F', ... }
}
```

### 4. Reservation Form Backend
Currently the form shows a success toast only. To collect data, add an `action` attribute (e.g., `action="/api/reservations" method="POST"`) and handle submission via JavaScript or standard POST. Modify the `submit` event listener accordingly.

### 5. Social Links
Footer and contact section placeholder `#` hrefs – replace with your actual Instagram, Facebook, Twitter, Yelp, etc., URLs.

### 6. Animations
Adjust GSAP timelines inside `initAnimations()` – change durations, delays, or add new scroll‑triggered effects. The menu tab switching also triggers a custom animation; you can modify the delay or easing there.

---

## Responsive Behaviour

- Desktop: Full custom cursor, multicolumn grid layouts (3–4 columns for menu cards), large typography.
- Tablet / Mobile: Standard cursor (custom disabled), stacked content, off‑canvas menu, touch‑optimised buttons.
- Breakpoints use Tailwind’s defaults (`md`: `768px`, `lg`: `1024px`).

---

## Notes

- The reservation form does not send data to a server – it only shows a toast confirmation. For production, integrate a backend or a form service (e.g., Formspree, Netlify Forms, or a custom API).
- Unsplash images are placeholders; for a live restaurant site, replace them with owned or properly licensed photography.
- The custom cursor automatically hides on touch devices (`@media (max-width: 768px)`).
- The loading screen lasts 2.4 seconds – adjust the timeout in `window.addEventListener('load', ...)` or modify the loading bar keyframes.
- Menu categories are hidden/shown via CSS classes; the initial active category is “Starters”. Ensure each category has the correct `id` (`cat-starters`, `cat-mains`, `cat-desserts`, `cat-tasting`).
- Parallax effect on images uses `yPercent: -8` – tweak the GSAP configuration if the movement is too strong or too subtle.
- Tasting menu cards are not within the same `.menu-category` grid pattern; they are statically defined. If you add more tasting options, maintain the responsive layout.

---

## License

This project is open source and available under the MIT License.  
You are free to use, modify, and distribute it – attribution is appreciated

---

## Credits

- Images: Unsplash
- Icons: Font Awesome
- Animations: GSAP
- Fonts: Google Fonts
- CSS Framework: Tailwind CSS

---

## Contact

For questions, support, or customisation inquiries regarding this template, please open an issue or contact the developer.  
This frontend showcase is designed to be adapted for real‑world fine dining establishments.# Omondi-bites
