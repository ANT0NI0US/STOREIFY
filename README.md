# STOREIFY

An e-commerce furniture storefront: home page built around Framer Motion animations and a product carousel, a shop page with advanced filters (category, price, search), product details, cart, checkout, favorites, and order history. Paired with a companion [Admin Dashboard](https://github.com/ANT0NI0US/STOREIFY-Admin-Dashboard) that manages the same Firebase/Redux data.

**Live:** https://storeify-website.vercel.app/

## Installation

```bash
git clone https://github.com/ANT0NI0US/STOREIFY.git
cd STOREIFY
npm install
```

Configure Firebase: add your own project credentials to `.env` (see `firebase.config.ts` for the expected keys).

```bash
npm run dev     # start the dev server
npm run build   # build for production
```

## Usage

- **Home** — Browse featured products, offers, and new arrivals.
- **Shop** — Explore and filter products by category, price, and search; view detailed product descriptions.
- **Cart** — Manage selected items, adjust quantities, and proceed to checkout.
- **Favorites** — Save and organize favorite products for easy access.
- **Orders** — Track purchase history and view order details.
- **About** — Storeify's mission, vision, and services (shipping, payments, support, returns).
- **Contact** — Send real inquiries through an EmailJS-powered contact form.

## Features

- Browse products with filters and categories.
- Add items to the cart with custom quantities.
- Mark favorite products and manage a wishlist.
- Full checkout flow with validated forms.
- View order details and status updates.
- Email/password authentication (Sign Up, Login, Logout) via Firebase.
- Responsive design, dark mode toggle.
- Global state management with Redux Toolkit.
- Dynamic navigation with protected routes.

## Stack

- [React](https://reactjs.org/) + [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/) v4
- [Redux Toolkit](https://redux.js.org/) for global state
- [Firebase](https://firebase.google.com/) for auth and data
- [Framer Motion](https://www.framer.com/motion/) for animation
- [React Hook Form](https://react-hook-form.com/) + [react-select](https://react-select.com/) for forms
- [react-multi-carousel](https://www.npmjs.com/package/react-multi-carousel) for the product carousel
- [EmailJS](https://www.emailjs.com/) for the contact form
- [react-hot-toast](https://react-hot-toast.com/docs) for notifications

## Project Structure

```
src/
  pages/            # Route-level pages
  components/       # Feature components (home, shop, cart, checkout, favorites, orders, about, contact, auth)
  layout/           # Navbar and footer
  store/            # Redux store, slices, and RTK Query services
  navigation/       # Routing and protected routes
  providers/        # Context providers
```

## Gallery

![Home](https://i.ibb.co/nQz14y2/Storeify.webp)

![Shop](https://i.ibb.co/G0T6xtx/Shop.png)

![Orders](https://i.ibb.co/wgz7v8J/Orders.png)

![About](https://i.ibb.co/WKtXwMM/About.png)

![Contact](https://i.ibb.co/gdjXkvc/Contact.png)

![Cart](https://i.ibb.co/HNNRJRF/Cart.png)

![Favourites](https://i.ibb.co/tcNwHvz/Favourites.png)

![Check-out](https://i.ibb.co/HNyGSTN/Check-out.png)

## Author

Built by [Antonious Nasr Kamel](https://github.com/ANT0NI0US) — [LinkedIn](https://www.linkedin.com/in/antonious-nasr/) — [Portfolio](https://antonious-nasr-kamel-portfolio.vercel.app/).
