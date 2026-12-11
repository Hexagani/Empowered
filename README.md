# Empowered by Krissy 💜❤️

🔗 **Live Website:** [https://hexagani.github.io/empowered/](https://hexagani.github.io/empowered/)  
🎨 **Designed & Built by:** Hex ([Codename:Chaotix](https://hexagani.github.io/))

An interactive, mobile-first small-business storefront created for **Empowered**—bringing hair care, hand-poured candles, energy bracelets, and upcoming crystal drops together under one cohesive brand experience.

---

### Project Overview
**Empowered** was designed to unify multiple lifestyle and self-care product categories (**Hair, Candles, Bracelets, and Crystals**) into a single, easy-to-navigate storefront without boxing the brand into one niche—especially while crystal necklaces are sold out and awaiting future restock investment.

Visit the live site at **[https://hexagani.github.io/empowered/](https://hexagani.github.io/empowered/)** to explore the interactive catalog, category filters, and order bag flow.

---

### Key Features & UX Decisions
- **Multi-Tab Single-Page Navigation:** Accessible `role="tablist"` switching across **Shop**, **Crystals (Coming Soon)**, **About Us**, **Policies**, and **Contact** with zero page reloads.
- **High-Contrast Visual Layering:** Pairs bold **purple-to-red gradients** and custom inline SVG **zebra-print** trims with dark frosted-glass surfaces (`rgba(16, 8, 26, 0.91)`) so product descriptions, prices, and store policies remain crisp and legible on mobile screens.
- **Animated Brand Wordmark:** GPU-accelerated `@keyframes` gradient animation cycling the **Empowered** title smoothly across royal purple, magenta, and crimson.
- **Interactive Order Bag & Inquiry Pre-Fill:** Shoppers can filter items by category, add products to a slide-over `localStorage` order drawer, and transfer their itemized order summary directly into the contact form in one tap.
- **Crystal Restock VIP Waitlist:** Spotlights core stones (*Rose Quartz, Amethyst, Citrine, Tiger's Eye*) with persistent `localStorage` waitlist signups to capture customer demand before the next inventory drop.

---

### Repository Structure
```text
├── index.html   # Semantic HTML5 layout, accessible tabs, and slide-over order bag
├── style.css  # Mobile-first CSS Grid/Flexbox, purple-to-red theme, SVG zebra accents
├── app.js     # Safe DOM creation (createElement/textContent), tab state, & localStorage bag
└── images/    # Product photography folder
