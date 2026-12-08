# Empowered# Empowered by Krissy 💜❤️

**Live Site:** [https://hexagani.github.io/empowered/](https://hexagani.github.io/Empowered/)  
**Designed & Built by:** Hex ([Codename:Chaotix](https://hexagani.github.io/))

A mobile-first, interactive small-business storefront built for **Empowered**—bringing hair care, hand-poured candles, energy bracelets, and upcoming crystal drops under one unified brand experience.

---

### The UX & Brand Challenge
The client needed an umbrella brand identity capable of housing multiple product lines (**Hair, Candles, Bracelets, and Crystals**) without boxing the store into a single niche—especially while crystal necklaces were sold out and awaiting future restock investment. The aesthetic needed to blend bold **purple-to-red gradients** and **zebra-print accents** while keeping product descriptions, prices, and policies effortless to read on mobile devices.

### Key Features & Design Decisions
- **Multi-Tab Single-Page Navigation:** Accessible `role="tablist"` switching across **Shop**, **Crystals (Coming Soon)**, **About Us**, **Policies**, and **Contact** without page reloads.
- **High-Contrast Visual Layering:** Uses custom inline SVG zebra-print ribbons and card trims paired with dark frosted-glass surfaces (`rgba(16, 8, 26, 0.91)`) so bold patterns never compete with text legibility.
- **Animated Color-Shifting Brand Lockup:** Smooth GPU-accelerated `@keyframes` gradient animation cycling the **Empowered** wordmark across royal purple, magenta, and crimson.
- **Interactive Order Bag & Auto-Filled Inquiry Flow:** Shoppers can filter items by category, add products to a slide-over `localStorage` order drawer, and transfer their itemized cart directly into the contact inquiry form in one tap.
- **Crystal Restock VIP Waitlist:** Highlights core stones (*Rose Quartz, Amethyst, Citrine, Tiger's Eye*) with persistent `localStorage` waitlist signups to capture demand ahead of the next inventory drop.

---

### Project Structure
```text
├── index.html   # Semantic HTML5 layout, accessible tabs, and slide-over bag drawer
├── style.css  # Mobile-first CSS Grid/Flexbox, purple-to-red theme, SVG zebra patterns
├── app.js     # Safe DOM rendering (createElement/textContent), tab state, & localStorage bag
└── images/    # Product photography folder
