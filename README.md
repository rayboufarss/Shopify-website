# StyleHub - E-Commerce Website

A modern, responsive e-commerce website for selling shirts and hoodies, similar to Amazon or Brands for Less.

## Features

- 🏠 **Home Page** - Hero section with featured products
- 🛍️ **Product Listing** - Browse all products with category filters and sorting
- 📦 **Product Details** - Detailed product pages with size, color, and quantity selection
- 🛒 **Shopping Cart** - Add, remove, and update quantities with persistent storage
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- 🎨 **Modern UI** - Beautiful design with Tailwind CSS

## Getting Started

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Technologies Used

- **React** - UI library
- **React Router** - Client-side routing
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework

## Project Structure

```
website/
├── src/
│   ├── components/     # Reusable components (Navbar, Footer)
│   ├── pages/          # Page components (Home, Products, ProductDetail, Cart)
│   ├── data/           # Product data
│   ├── App.jsx         # Main app component with routing
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── index.html
├── package.json
└── vite.config.js
```

## Features in Detail

### Product Catalog
- 8 sample products (shirts and hoodies)
- Category filtering (All, Shirts, Hoodies)
- Sorting options (Featured, Price, Rating)
- Product ratings and reviews

### Shopping Cart
- Add products with size and color selection
- Update quantities
- Remove items
- Persistent storage using localStorage
- Order summary with subtotal, shipping, and tax

### Responsive Design
- Mobile-first approach
- Hamburger menu for mobile navigation
- Grid layouts that adapt to screen size

Enjoy your new e-commerce website! 🎉


