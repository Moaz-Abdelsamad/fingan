# فنجان — Fingan

An Arabic-first (RTL) storefront for a fictional coffee and bakery brand: four pages, 24 products, category filtering and scroll animations, built with plain HTML and CSS and no framework or build step.

I built this while I was in college as a self-training project, to practise front-end layout, right-to-left typography and responsive design outside of coursework.

![Home page](screenshots/home.jpg)

## Pages

| File | Page | What's on it |
| --- | --- | --- |
| `index.html` | الرئيسية | Hero, a preview of the shop grid, brand values and a call to action |
| `products.html` | المنتجات | All 24 products with a category filter |
| `about.html` | من نحن | Brand story, values and vision cards, a 2016–2020 timeline, the team and partners |
| `contact.html` | تواصل معنا | Contact form layout, business hours, address, embedded map and footer |

<table>
<tr>
<td><img src="screenshots/products.jpg" alt="Products page"></td>
<td><img src="screenshots/about.jpg" alt="About page"></td>
</tr>
<tr>
<td><img src="screenshots/contact.jpg" alt="Contact page"></td>
<td></td>
</tr>
</table>

## Features

- **Four linked pages**, all in Arabic with `dir="rtl"` and the Cairo typeface.
- **24 products** across four categories (قهوة، بن، مخبوزات، مشروبات) with an instant client-side filter that runs without a page reload.
- **Responsive layout**: a burger menu under 768px, and grids that reflow from three columns to one.
- **Scroll animations** with AOS, staggered per card so the grid builds as you scroll.
- **Story timeline** on the About page, alternating left and right around a centre line.
- **Embedded Google map** and opening hours on the Contact page.

## Tech stack

| Area | Used |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3, hand-written, no framework |
| Behaviour | Vanilla JavaScript, inline in the pages, no build step |
| Animations | [AOS](https://michalsnik.github.io/aos/) 2.3.1 |
| Fonts | Google Fonts (Cairo, Comfortaa, Grandstander, Inter) |
| Icons | Font Awesome 6 |

## Project structure

```
.
├── index.html
├── products.html
├── about.html
├── contact.html
├── css/
│   ├── global.css      shared header, footer, buttons, keyframes
│   ├── style.css       home page
│   ├── product.css     products page
│   ├── about.css       about page
│   └── contact.css     contact page
├── assets/
│   ├── products/       24 product photos
│   └── *.jpg, *.png    hero, team, partners, logo
└── screenshots/        README images
```

## Run it locally

No install and no build step. Either open `index.html` directly in a browser, or serve the folder so relative paths behave exactly as they would online:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## What it doesn't do yet

I'd rather list these than let them be discovered:

- The **add-to-cart** buttons are interface only. There is no cart, no checkout and no persistence.
- The **contact form** has no backend, so submitting it does not send a message.
- The **policy, FAQ and social links** in the footer are placeholders.
- Product prices and stock are hard-coded in the HTML.

## Note on the content

Fingan is a fictional brand made up for this project. The products, prices, team members, partner logos, address, phone number and email are all invented, and the images are placeholders. Nothing here represents a real business.
