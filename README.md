# Harsh Dhanraj — Personal Portfolio Website

A dark-luxury, single-page portfolio website for Harsh Dhanraj — Software Engineer, Prompt Engineer, and FTMO Certified Trader.

---

## Live Preview

Open `index.html` directly in any modern browser, or deploy to a hosting platform (see [Deployment](#deployment)).

---

## Features

- **Cinematic Hero** — Full-bleed personal photo with dark overlay, animated name reveal, and CTA buttons
- **Live Ticker** — Scrolling trading-terminal-style banner showcasing key credentials
- **Animated Price Chart** — Canvas-drawn chart with a live pulsing dot, simulating market movement
- **Scroll Reveal Animations** — Sections fade and rise into view as you scroll
- **Skill Progress Bars** — Animated bars triggered on scroll for dev and trading skills
- **Custom Gold Cursor** — Smooth dual-layer cursor with hover effects
- **FTMO Badge** — Highlighted certification with trading market breakdown
- **Education Timeline** — Vertical timeline from SDSM → Baldwin → UTU
- **Martial Arts Section** — MMA, Krav Maga, Judo & Wrestling showcase
- **Contact Section** — Email, phone, and Instagram links

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, animations, grid, flexbox) |
| Interactivity | Vanilla JavaScript (no dependencies) |
| Fonts | Google Fonts — Cormorant Garamond, Rajdhani, Space Mono |
| Charts | HTML5 Canvas API |

No frameworks. No build tools. No dependencies. Just one file.

---

## Project Structure

```
portfolio/
└── index.html        # Entire site — HTML, CSS, and JS in one file
└── README.md         # This file
```

---

## Sections

| # | Section | Description |
|---|---|---|
| 01 | Hero | Name, titles, photo, CTA |
| 02 | About | Bio, stats (5Y+ markets, FTMO) |
| 03 | Expertise | Software Eng, Prompt Eng, Communication |
| 04 | Trading | FTMO badge, markets, animated chart |
| 05 | Skills | Dev & trading skill bars |
| 06 | Education | UTU, Baldwin, SDSM timeline |
| 07 | Martial Arts | MMA, Krav Maga, Judo & Wrestling |
| 08 | Contact | Email, phone, Instagram |

---

## Deployment

### Option 1 — GitHub Pages (Free)
1. Create a new GitHub repository
2. Upload `index.html` to the root
3. Go to **Settings → Pages → Deploy from branch → main**
4. Your site will be live at `https://yourusername.github.io/repo-name`

### Option 2 — Netlify (Free, Recommended)
1. Go to [netlify.com](https://netlify.com) and sign up
2. Drag and drop the `index.html` file onto the Netlify dashboard
3. Done — live in under 60 seconds with a free URL

### Option 3 — Vercel (Free)
1. Go to [vercel.com](https://vercel.com) and sign up
2. Import the project or drag-drop the file
3. Live instantly with a `vercel.app` subdomain

---

## Customization

| What to change | Where in `index.html` |
|---|---|
| Profile photo | `<img src="...">` in the hero section |
| Name / titles | `.hero-name`, `.hero-title` |
| Bio text | `.about-text` paragraphs |
| Contact details | `.contact-links` section |
| Skill percentages | `style="width:XX%"` on each `.skill-fill` |
| Color scheme | `:root` CSS variables at the top |

### Color Variables
```css
--gold: #c9a84c;        /* Primary accent */
--dark: #080808;        /* Background */
--white: #f0ece4;       /* Text */
--white-dim: #8a8478;   /* Muted text */
```

---

## Contact

| Platform | Details |
|---|---|
| Email | harshdhanraj2004@gmail.com |
| Phone | +91 62023 65405 |
| Instagram | [@harshhh06._](https://instagram.com/harshhh06._) |

---

*Built with precision. Designed for impact.*
