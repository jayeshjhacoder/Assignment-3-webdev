# Lab 3 – Responsive One-Page Portfolio

## Description
A one-page responsive portfolio website for Jayesh Jha, built on the Lab 2 project and upgraded with modern CSS:

- **Flexbox** – header (logo + nav), hero (text left, image right), buttons, footer
- **CSS Grid** – Skills and Projects shown as cards (1 / 2 / 3 columns)
- **Media queries** – mobile-first design
- **Relative units** – `rem`, `em`, `%`, `vh` instead of fixed pixels
- **Animations** – colour-changing "Full Stack Developer" text, fade/slide-in sections, floating profile image
- **Hover effects + transitions/transforms** – nav links, buttons, cards, footer links
- **Sections** – Header, Hero, About, Skills, Projects, Contact, Footer

## Files
- `index.html` – page structure
- `style.css` – all styling, animations and media queries

## How to view responsive behaviour
1. Open `index.html` in Chrome/Edge/Firefox.
2. Press `F12` and turn on Device Toolbar (`Ctrl+Shift+M`), or just resize the window.
3. Breakpoints tested:

| Screen | Width | Behaviour |
|---|---|---|
| Mobile | below 600px | Header stacked, hero text above image, cards in 1 column |
| Large phone | 600px and up | Cards in 2 columns |
| Tablet | 768px and up | Header in one row, hero text left / image right, 2-column cards |
| Desktop | 1024px and up | Cards in 3 columns, larger hero image and headings |
