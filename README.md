<!-- project-profile:20261227:start -->
<p align="center"><img src="docs/project-profile.svg" alt="Paradise Nursery: Browse plants. Build a cart." width="100%" /></p>

<div align="center">

**A React shopping-cart practice project for the course’s plant-store scenario.**

[Course demo](https://moatazsmohamed.github.io/e-plantShopping/) · [Upstream exercise](https://github.com/ibm-developer-skills-network/e-plantShopping) · [Project source](src/)

</div>

## Project profile

IBM Full-Stack JavaScript Developer certificate coursework, forked from the IBM developer skills network. The repository documents the learner implementation, not an independent commercial brand.

- Landing screen and categorized plant cards
- Redux Toolkit cart state and quantity controls
- Item totals and cart-count synchronization
- React, Vite, Redux and CSS

**Repository status:** Course demonstration / upstream fork; no live checkout or commercial activity claimed.

<!-- project-profile:20261227:end -->

---

# e-plantShopping

**Paradise Nursery** shopping application - final project for the IBM Full-Stack JavaScript Developer
professional certificate (course: *Developing Front-End Apps with React*).

## Project overview

Paradise Nursery is an online houseplant shop built with React. The application has three views:

- **Landing page** - company welcome message, About Us section and a *Get Started* button.
- **Product listing page** - houseplants grouped into five categories (air purifying, aromatic
  fragrant, insect repellent, medicinal and low maintenance), each card showing a thumbnail, name,
  description, price and an *Add to Cart* button that becomes disabled once the plant is added.
- **Shopping cart page** - every plant type in the cart with its thumbnail, unit price, quantity
  controls (+ / -), per-item total, a delete button, the total number of plants and the total cart
  amount, plus *Continue Shopping* and *Checkout* buttons.

The navbar is shared by the product listing and cart pages and shows a cart icon with a badge that
is updated dynamically from the Redux store.

## Tech stack

- React 18 (function components and hooks)
- Vite
- Redux Toolkit + React Redux
- CSS

## Getting started

```bash
npm install
npm run dev      # development server
npm run build    # production build
npm run preview  # preview the production build
```

## Deployment

The application is deployed to GitHub Pages with the `gh-pages` package:

```bash
npm run deploy
```

Live site: https://moatazsmohamed.github.io/e-plantShopping/

## Review checklist

Run `npm run lint` and `npm run build`, then use `npm run preview`. Check product navigation, cart quantities, item removal and total calculations on desktop and mobile. The [GitHub Pages demo](https://moatazsmohamed.github.io/e-plantShopping/) is a course demonstration, not a live commerce service.
