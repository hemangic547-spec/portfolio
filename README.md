# Hemangi Nimba Chaudhari — Personal Portfolio Landing Page

Built for **InternCircle — Project 01 | Fullstack Web Development (Personal Portfolio Landing Page)**.

A clean, modern, minimalist, mobile-responsive single-page developer portfolio designed with a **Navy Blue, White, and Lavender** colour palette, semantic HTML5, CSS Flexbox, and CSS Grid.

---

## Project Structure

```text
portfolio-landing-page/
├── index.html                  # Semantic HTML5 markup (6 sections + header/footer)
├── style.css                   # Responsive CSS (Flexbox, Grid, media queries, animations)
├── images/
│   ├── hemangi-profile.jpg     # Optimized profile photograph (720x788, ~49 KB)
│   ├── breast-cancer-ml.svg    # Custom illustration for ML project card
│   └── ai-disaster-management.svg # Custom illustration for AI seminar project card
└── README.md                   # Project overview & GitHub Pages deployment guide
```

---

## Sections Included

1. **Home** — Name, role subtitle, concise summary, CTA buttons, social links, and profile photograph.
2. **About Me** — Introduction and quick profile highlights.
3. **Skills** — Python, C Programming, HTML & CSS, SQL & MySQL, and Machine Learning.
4. **Projects** —
   - *Breast Cancer Prediction Using Machine Learning*
   - *AI for Good – AI in Disaster Management*
5. **Education** — Third-year Bachelor of Engineering in Computer Engineering.
6. **Contact** — Email, LinkedIn, and GitHub cards with large, mobile-friendly tap targets.

---

## PDF Requirements Checklist

- [x] Uses semantic HTML5 elements (`header`, `nav`, `main`, `section`, `article`, `footer`)
- [x] Headings follow strict order (`h1` once, then `h2` sections, then `h3` cards)
- [x] Includes `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [x] CSS Flexbox for navigation bar, action buttons, and footer; CSS Grid for skills, projects, and contact cards
- [x] Uses relative units (`rem`, `%`, `clamp()`, `minmax()`) rather than fixed pixel widths
- [x] Responsive `@media (max-width: 700px)` rules that stack columns and enlarge tap targets
- [x] Smooth scrolling (`scroll-behavior: smooth`), hover effects, subtle animations, and `prefers-reduced-motion` support
- [x] Visible keyboard focus outlines (`:focus-visible`) and a skip-to-content link
- [x] Every image has meaningful `alt` text and is optimized/compressed
- [x] High-contrast WCAG AA/AAA colour pairings using Navy Blue (`#0f2147`), White (`#ffffff`), and Lavender (`#5e4ec7` / `#ebe7ff`)
- [ ] Publish live on GitHub Pages (follow the steps below)

---

## One Design Decision I Am Proud Of

> I built a cohesive **three-colour palette (Navy Blue, White, and Lavender)** using CSS custom properties (`:root`) where every text-background pairing meets **WCAG AA or AAA contrast ratios** (from `5.13:1` for lavender accents on soft lavender surfaces up to `15.80:1` for navy text on white). Pairing that system with responsive CSS Grid (`repeat(auto-fit, minmax(...))`) and a `@media (max-width: 700px)` layout shift ensures the portfolio stays calm, minimalist, and effortless to tap on a `360px` phone as well as a `1280px` desktop — without relying on any heavy CSS frameworks or JavaScript.

---

## Preview Locally

1. Open the `portfolio-landing-page` folder in **VS Code**.
2. Install the **Live Server** extension (if not already installed).
3. Right-click `index.html` and select **Open with Live Server**.
4. Press `F12` in your browser and toggle the device toolbar to test at `360px`, `768px`, and `1280px`.

---

## Publish with GitHub Pages (Step 8)

1. Sign in to GitHub (`https://github.com/hemangic547-spec`) and create a new public repository, e.g. `portfolio`.
2. Open a terminal inside `portfolio-landing-page` and run:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Build personal portfolio landing page"
   git remote add origin https://github.com/hemangic547-spec/portfolio.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, your live portfolio URL will appear at:
   `https://hemangic547-spec.github.io/portfolio/`
6. Open that link on your phone to verify, then submit both the **live URL**, **GitHub repository link**, and your **design decision note** on the InternCircle dashboard.
