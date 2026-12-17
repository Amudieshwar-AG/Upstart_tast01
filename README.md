# Abi HomeBakes — Responsive Landing Page

A responsive, single-page landing website for **Abi HomeBakes**, a small home bakery selling freshly prepared cakes, brownies, cupcakes, and homemade treats.

## Project Structure

```plaintext
homebake-studio/
│
├── index.html
├── style.css
├── assets/
│   ├── hero-cake.jpg
│   ├── chocolate-cake.jpg
│   ├── red-velvet.jpg
│   ├── brownies.jpg
│   └── cupcakes.jpg
│
└── README.md
```

## How to Run Locally

Because this is a static HTML and CSS project with no build step or dependencies, you can run it in either of two ways:

1. **Open directly in your browser:**
   Double-click `index.html` (or drag it into Chrome, Firefox, Edge, or Safari).

2. **Serve with a local static server (recommended):**
   ```bash
   cd homebake-studio
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

## What Was Built

- **5-Section Single-Page Layout:**
  1. **Navbar:** Bakery name (`Abi HomeBakes`) and anchor links (`Home`, `Menu`, `About`, `Contact`).
  2. **Hero:** Bakery introduction, headline, order/menu call-to-action buttons, and a featured cake photograph.
  3. **Our Menu:** Four product cards (**Chocolate Truffle Cake**, **Red Velvet Cake**, **Fudgy Brownies**, and **Vanilla Cupcakes**) with photography, descriptions, and starting prices, plus a note on seasonal homemade cookies.
  4. **About Us:** Highlights homemade small-batch baking, fresh ingredients, and custom celebration orders.
  5. **Footer:** Sample contact details, pickup hours, social links, and copyright notice.

- **Design System:**
  - Warm Cream background (`#FBF6F0`), Burgundy primary (`#702F3B`), Muted Wine secondary (`#995765`), Antique Gold accent (`#C6A36A`), White cards (`#FFFFFF`), and Dark Charcoal text (`#30272A`).
  - **Playfair Display** for headings/brand and **Poppins** for body copy via Google Fonts.

- **Responsive Behaviour:**
  - **Desktop:** Single-row horizontal navbar, two-column hero, and 4 product cards in one row.
  - **Mobile (`375px`):** Compact two-tier header (brand + centered navigation row) to avoid crowding or wrapping issues, vertically stacked hero, 2 product cards per row, constrained `object-fit: cover` images, and zero horizontal overflow (`overflow-x: clip` + `min-width: 0` on grid/flex items).

## Key Design Decisions

- **Pure HTML & CSS (No JavaScript):** Keeping navigation and layout 100% HTML/CSS avoids unnecessary complexity while ensuring instant loading and zero runtime failures.
- **2-Column Product Grid at 375px:** Sized card padding and typography specifically for `375px` viewports so two product cards sit comfortably side by side without squeezing text or causing horizontal scrolling (falling back to 1 column below `340px`).
- **Scope Discipline:** Excluded cart, checkout, login, and backend features to keep the site focused as a clean, fast bakery landing page.
