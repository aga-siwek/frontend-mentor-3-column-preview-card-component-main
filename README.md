<div align="center">

# 🚗 3-Column Preview Card Component

**A responsive car-rental preview card built from a design, using HTML and CSS only.**

A solution to the [3-column preview card component challenge](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-) on Frontend Mentor.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Mobile--first-0b7a75?style=for-the-badge)
![BEM](https://img.shields.io/badge/Naming-BEM-e28625?style=for-the-badge)
![No frameworks](https://img.shields.io/badge/Frameworks-none-004241?style=for-the-badge)

<img src="screenshots/desktop.png" alt="Desktop view: three cards side by side, Sedans in orange, SUVs in teal and Luxury in dark cyan" width="900">

</div>

---

## 📑 Table of contents

- [Overview](#-overview)
- [Screenshots](#-screenshots)
- [Tech stack](#-tech-stack)
- [What I built and how](#-what-i-built-and-how)
- [What I learned](#-what-i-learned)
- [Project structure](#-project-structure)
- [Run it locally](#-run-it-locally)
- [Next steps](#-next-steps)
- [Author](#-author)

---

## 🔎 Overview

The goal was to turn a static design into a working component that looks right on every screen size. Each card presents one car category (**Sedans**, **SUVs**, **Luxury**) with an icon, a heading, a short description and a **Learn More** button.

**Users can:**

- ✅ see a layout that adapts to their device's screen size
- ✅ see hover states on the buttons (desktop)

**Key facts:**

| | |
|---|---|
| ⏱️ Type | Frontend Mentor challenge, newbie level |
| 🧱 Technologies | Semantic HTML5 and modern CSS3, no JavaScript, no frameworks |
| 📐 Approach | Mobile-first, one breakpoint at `968px` (60.5rem) |
| 🎨 Design system | Colours and type kept in CSS custom properties |

---

## 📸 Screenshots

| 🖥️ Desktop · 1920×1080 (16:9) |
|:---:|
| <img src="screenshots/desktop.png" alt="Desktop view" width="800"> |

| 📱 Tablet · 768×1024 (3:4) | 📱 Mobile · 390×844 (19.5:9) |
|:---:|:---:|
| <img src="screenshots/tablet.png" alt="Tablet view" width="360"> | <img src="screenshots/mobile.png" alt="Mobile view" width="220"> |

<details>
<summary><b>Full-page captures (tablet and mobile)</b></summary>
<br>

On narrower screens the cards stack vertically, so the page scrolls:

| Tablet, full page | Mobile, full page |
|:---:|:---:|
| <img src="screenshots/tablet-full.png" alt="Tablet full page" width="360"> | <img src="screenshots/mobile-full.png" alt="Mobile full page" width="220"> |

</details>

---

## 🛠️ Tech stack

| Area | Tools and techniques |
|---|---|
| **Markup** | Semantic HTML5 (`<main>`, headings, buttons), `lang` attribute, viewport meta tag |
| **Styling** | CSS3, custom properties (`--color-primary-1` …), `calc()` for px→rem conversion |
| **Layout** | Flexbox (inside each card) and CSS Grid (`place-items: center` for the page, a three-column grid on desktop) |
| **Responsiveness** | Mobile-first approach, `@media (min-width: 60.5rem)` |
| **Methodology** | BEM naming (`.cards__header-text`, `.cards__button--primary-color-1`) |
| **Reset** | [modern-normalize](https://github.com/sindresorhus/modern-normalize) for consistent styles across browsers |
| **Typography** | Google Fonts: *Big Shoulders Display* (headings) and *Lexend Deca* (body) |
| **Workflow** | Git with small, focused commits |

---

## 🧩 What I built and how

### 1. Mobile-first layout

The base styles target phones: the cards stack in one column, with rounded corners only at the top of the first card and the bottom of the last one, so together they read as a single block.

### 2. Desktop layout with CSS Grid

At `60.5rem` the container becomes a three-column grid. The corner radius moves to the outer left and right edges, and `justify-content: space-between` keeps every button aligned at the bottom, whatever the length of the text.

```css
@media (min-width: calc(968rem/16)) {
    .cards {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        max-width: calc(920rem/16);
    }
}
```

### 3. Design tokens in custom properties

All colours from the style guide live in one place, so changing the theme means editing a single block:

```css
:root {
    --color-primary-1: hsl(31, 77%, 52%);   /* bright orange */
    --color-primary-2: hsl(184, 100%, 22%); /* dark cyan */
    --color-primary-3: hsl(179, 100%, 13%); /* very dark cyan */
    --color-neutral-1: hsla(0, 0%, 100%, 0.75);
    --color-neutral-2: hsl(0, 0%, 95%);
}
```

### 4. Pixel values as accessible `rem` units

The design gives sizes in pixels. I convert them with `calc(px/16 rem)`, for example `calc(40rem/16)`. The values stay easy to check against the design and still scale with the user's browser font size.

### 5. Interactive button states

On hover the button inverts its colours: it takes the card's colour as background, gets light text and an outline. Each card keeps its own colour.

### 6. Pixel-perfect polishing

The commit history shows the iterative work on spacing, margins and backgrounds needed to match the design closely.

---

## 💡 What I learned

- **Mobile-first really is simpler.** Starting from one column and adding a grid at a breakpoint needed far less code than overriding a desktop layout.
- **BEM keeps CSS predictable.** With flat, descriptive class names, specificity never got in the way.
- **Grid and Flexbox work together.** Grid places the cards; Flexbox organises the content inside each card.
- **Custom properties are a mini design system.** Even a small project benefits from naming colours once and reusing them.

---

## 📁 Project structure

```
.
├── index.html            # markup of the component
├── css/
│   ├── normalize.css     # modern-normalize v3.0.1
│   └── styles.css        # all component styles (BEM, mobile-first)
├── assets/
│   └── images/           # SVG icons and favicon
└── screenshots/          # captures used in this README
```

---

## 🚀 Run it locally

No build step and no dependencies:

```bash
git clone https://github.com/aga-siwek/frontend-mentor-3-column-preview-card-component-main.git
cd frontend-mentor-3-column-preview-card-component-main
```

Then open `index.html` in a browser, or serve the folder, for example with the VS Code **Live Server** extension.

---

## 🔭 Next steps

Ideas I would add in the next iteration:

- [ ] `:focus-visible` styles on the buttons, so keyboard users get the same feedback as mouse users
- [ ] hover and focus states on tablet as well, not only desktop
- [ ] one `<h1>` per page and `<h2>` for the card titles; each card as an `<article>`
- [ ] merge the two Google Fonts `<link>` tags into one request with only the fonts in use
- [ ] fix the favicon path and remove the reference to the missing `fonts.css`
- [ ] deploy on GitHub Pages with a live demo link

---

## 👩‍💻 Author

**Aga Siwek**

- GitHub: [@aga-siwek](https://github.com/aga-siwek)

<div align="center">

---

Challenge by [Frontend Mentor](https://www.frontendmentor.io). Design © Frontend Mentor.

⭐ If you like this project, feel free to leave a star!

</div>
