# Project 01 — Personal Portfolio Landing Page

A modern, responsive personal developer portfolio built with semantic HTML5 and CSS3 (Flexbox & Grid).

---

## 🚀 Live Demo & Links
- **Live Site (GitHub Pages):** `https://[your-username].github.io/Project-01-Portfolio/`
- **GitHub Repository:** `https://github.com/[your-username]/Project-01-Portfolio`

---

## 🎨 Design Decision I Am Proud Of
> **Accessibility-First Dark Mode Palette with Fluid Hierarchy:**
> I chose a cohesive high-contrast palette anchored on **Jet Black (`#090B10`)** and **Charcoal (`#111720`)**, highlighted by **Cerulean Blue (`#007BA7`)**, **Bright Blue (`#38B8E2`)**, and high-energy **Neon Rose (`#FF2E74`)**. 
> Beyond the visual aesthetics, I am particularly proud of the accessible touch targets (all links and buttons maintain a minimum of 44px–48px interactive height), distinct `:focus-visible` keyboard rings, and clean layout transitions using CSS Grid `repeat(auto-fit, minmax(...))` which seamlessly adapts across mobile, tablet, and widescreen desktop screens without horizontal overflow or clipping.

---

## 📋 Features & Specifications

- **Semantic HTML5 Structure:** Clean layout utilizing `<header>`, `<nav>`, `<main>`, `<section>` (with targeted `id`s for quick navigation), and `<footer>`.
- **Heading Order:** Strict heading hierarchy starting with exactly one `<h1>` in the intro/hero section, followed by section `<h2>`s and card `<h3>`s.
- **CSS Flexbox & Grid:**
  - **Flexbox:** Navigation bar, button groups, badge tags, and footer.
  - **Grid:** Technical skills layout and project showcase cards.
- **About Section:** Clear introduction with editable placeholders for custom personal bios and avatar illustration.
- **5 Technical Skills:**
  1. HTML5
  2. CSS3 (Flexbox & Grid)
  3. JavaScript (ES6+)
  4. Git & GitHub
  5. Responsive Design
- **2 Project Cards:**
  - Includes responsive mockup images with meaningful `alt` text, tags, one-line summary, live link, and GitHub repository links.
- **Contact & Socials:**
  - Direct `mailto:` contact box.
  - Social media links (GitHub, LinkedIn, Twitter/X, Email).
- **Responsive Navigation Bar:**
  - Desktop: Clean inline flex navigation with subtle neon hover underline animations.
  - Mobile/Tablet (< 768px): Hamburger button toggle with full touch-friendly dropdown.
- **Polish & Accessibility:**
  - Smooth scrolling (`scroll-behavior: smooth`).
  - Hover states on interactive cards, buttons, and links.
  - Visible keyboard focus rings (`:focus-visible` with neon rose accent).
  - Meaningful `alt` text on all images.

---

## 📁 File Structure

```text
Project-01-Portfolio/
├── index.html                  # Semantic HTML5 markup
├── style.css                   # Custom CSS styling (Flexbox, Grid, Responsive)
├── README.md                   # Documentation, design note, and submission info
└── images/
    ├── profile-placeholder.svg # Profile avatar illustration
    ├── project-preview-1.svg   # Project 1 preview card mockup
    └── project-preview-2.svg   # Project 2 preview card mockup
```

---

## ✏️ How to Personalize Your Information

Replace the placeholder text in `index.html` with your own details:
1. `[Your Name]` → Your name in `<title>`, `.logo`, and `<h1>`.
2. `[Add your two-line introduction here...]` → Your personal bio in `<p class="hero-description">`.
3. `[your.email@example.com]` → Your contact email in `<section id="contact">` and `<footer>`.
4. `[your-username]`, `[your-profile]`, `[your-handle]` → Your GitHub, LinkedIn, and Twitter profile handles.
5. `[Project 1/2 Name]` and descriptions → Your custom project details.

---

## 📱 Testing Responsiveness

This portfolio was tested across standard viewports:
- **Mobile (360px):** Single-column layout, compact typography, accessible stacked tap targets (min 44px–48px), hamburger nav toggle.
- **Tablet (768px):** Two-column card wrap, readable margins, smooth responsive scaling.
- **Desktop (1280px+):** Full multi-column grid, sticky navbar with hover states, side-by-side hero presentation.

---

## 🌐 How to Publish on GitHub Pages

1. Initialize git and commit your files:
   ```bash
   git init
   git add .
   git commit -m "feat: complete InternCircle Project 01 portfolio landing page"
   ```
2. Create a new repository on GitHub named `Project-01-Portfolio`.
3. Link the remote and push your code:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/Project-01-Portfolio.git
   git push -u origin main
   ```
4. Turn on GitHub Pages:
   - Go to your repository **Settings** tab.
   - Click on **Pages** in the left sidebar.
   - Under **Build and deployment > Branch**, select `main` and `/ (root)`.
   - Click **Save**.
5. Your live link will be available at:
   `https://<YOUR-GITHUB-USERNAME>.github.io/Project-01-Portfolio/`
