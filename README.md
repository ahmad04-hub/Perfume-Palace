# Perfume Palace

A multi-page perfume e-commerce **front end**, built with HTML, CSS, Bootstrap and JavaScript, and deployed automatically to GitHub Pages with GitHub Actions.

**Live demo:** https://ahmad04-hub.github.io/Perfume-Palace/

![Perfume Palace homepage](docs/homepage.jpg)

## Features

- **16 pages:** homepage, men's and women's collections, perfumes, mini sizes, gift sets, travel sizes, contact, about us, login/sign-up and checkout
- **Product catalog with size-based pricing:** each product opens a detail modal where the price updates with the selected bottle size
- **Shopping cart:** add and remove items, running total, slide-in cart sidebar and an "added to cart" confirmation
- **Login / sign-up toggle** and a **checkout page** with credit card, PayPal and bank transfer options (UI only)
- **Responsive layout** with Bootstrap 5: navigation, image carousels and product grids that adapt to mobile screens
- **CI/CD:** every push to `main` deploys the site to GitHub Pages through a GitHub Actions workflow (`.github/workflows/static.yml`)

## Tech stack

HTML5 · CSS3 · JavaScript (ES6) · Bootstrap 5 · jQuery · GitHub Actions · GitHub Pages

## Project structure

```
├── homepage.html / .css / .js     # landing page, carousel, best sellers
├── men.html, women.html           # collection pages
├── perfume-*, mini-*, giftset-*   # category pages
├── travel.html                    # travel sizes
├── contact.html, aboutUs.html
├── login.html, payment.html       # auth and checkout UI
├── images/                        # product and banner images
└── .github/workflows/static.yml   # GitHub Pages deployment
```

## Run locally

No build step is needed. Clone the repo and open `homepage.html` in a browser, or serve the folder:

```bash
git clone https://github.com/ahmad04-hub/Perfume-Palace.git
cd Perfume-Palace
python -m http.server 8000   # then open http://localhost:8000
```

## Notes

This is a front-end portfolio project: there is no backend, so login, cart contents and payments are not stored or processed. Brand names and product images are used for demonstration only.

## Author

**Ahmad Saeedy** · [LinkedIn](https://www.linkedin.com/in/ahmad-saeedy) · [GitHub](https://github.com/ahmad04-hub)
