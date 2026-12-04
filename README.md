<div align="center">

![Shoprom Animated Banner](screenshots/banner.svg)

<br />

[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![React Router](https://img.shields.io/badge/React_Router-7.1-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Author](https://img.shields.io/badge/Author-Visrpariya%20Krish-6EC1F5?style=for-the-badge)](#%E2%80%8D-author)

<p align="center">
  <strong>🛒 A modern, responsive multi-category wholesale e-commerce storefront built with React, Vite, and React Router.</strong>
</p>

[✨ Features](#-features) •
[🎬 Project Demo Video](#-project-demo-video) •
[🗺️ Pages & Routes](#%EF%B8%8F-pages--routes) •
[🛠️ Tech Stack](#%EF%B8%8F-tech-stack) •
[📁 Project Structure](#-project-structure) •
[📸 Output Screenshots](#-output-screenshots) •
[🚀 Getting Started](#-getting-started) •
[👨‍💻 Author](#-author)

</div>

---

## 🌟 Overview

**Shoprom** is a full-featured e-commerce web application designed around a clean wholesale marketplace experience. It brings together 13 product collections, interactive catalog filtering and sorting, product quick-view modals, slide-over cart and wishlist drawers, multi-currency pricing, persistent client-side user accounts, a blog with live comments, and an About Us showcase.

---

## 🎬 Project Demo Video

Watch the complete walkthrough and demo of the **Shoprom** project:

[![Watch Full Project Demo Video](https://img.shields.io/badge/▶%20Watch%20Full%20Project%20Video-Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1FFeWCJlMNq-NOe8Lq0jFULpWjfZ0jXqf/view?usp=drive_link)

🔗 **Video Link:** [https://drive.google.com/file/d/1FFeWCJlMNq-NOe8Lq0jFULpWjfZ0jXqf/view?usp=drive_link](https://drive.google.com/file/d/1FFeWCJlMNq-NOe8Lq0jFULpWjfZ0jXqf/view?usp=drive_link)

---

## ✨ Features

| Category | Highlights |
| :--- | :--- |
| 🏠 **Home Storefront** | Auto-advancing 6-slide hero banner (*"We Ship Over 45 Million Products Worldwide"*), category directory cards, **Today's Deals**, **Best Sellers**, **Most-Viewed Items**, gift collage, promo banners, and a 12-brand showcase. |
| 🗂️ **Collections & Catalog** | Dedicated **Collections Directory** (`/collection`) for all 13 collections plus a filterable **Catalog** (`/collection?category=all`) and **Sale** (`/collection?category=sale`) experience. |
| 🎛️ **Smart Filters & Views** | Filter by **Category**, **Size** (`L`, `XL`, `XXL`), **Color** (`Black`, `Red`, `Green`, `Beige`, `Blue`), and **Search Query** (`?q=...`), with removable filter chips, **Grid / List** toggle, sorting, items-per-page control, and pagination. |
| 🔍 **Quick View Modal** | Preview product vendor, category/type, compare-at pricing, choose size & color variants, adjust quantity, and add straight to Cart or Wishlist. |
| 🛍️ **Cart & Wishlist Drawers** | Slide-over **My Cart** drawer with live header badge count, quantity controls, subtotal calculation, and simulated checkout (`Proceed to Checkout`), plus a **Wishlist** drawer with one-click move-to-cart. |
| 💱 **Multi-Currency Switcher** | Instant currency conversion across the storefront in **USD (`$`)**, **EUR (`€`)**, and **GBP (`£`)**. |
| 👤 **User Account & Orders** | Registration, login, and session persistence via `localStorage` (`shoprom_users_v1`, `shoprom_current_user_v1`) with **My Profile**, **My Orders**, **My Addresses**, and **Password** tabs. |
| 📝 **Blog & Comments** | Store articles with category links, tag filtering, full post reader (`/blog/:slug`), and interactive comment posting reflected in the sidebar **Blog Comments** list. |
| ℹ️ **About & UX Polish** | Company story, **Store events** highlights, **Our team** cards, customer **Testimonials**, sticky header on scroll, newsletter subscription bar, and smooth scroll-to-top button. |

---

## 🗺️ Pages & Routes

| Route | Page | Description |
| :--- | :--- | :--- |
| `/` | 🏠 **Home** | Hero slider, categories, deals, gift collage, best sellers, most-viewed items, and brands |
| `/collection` | 🗂️ **Collections** | Directory grid displaying all 13 collections with product counts |
| `/collections` | 🗂️ **Collections** | Alias route for the collections directory |
| `/collection?category=all` | 📦 **Catalog** | Complete product catalog with sidebar filters, sorting, and grid/list views |
| `/collection?category=sale` | 🏷️ **Sale** | Filtered discounted items displaying compare-at strikethrough pricing |
| `/collection?q=<query>` | 🔎 **Search** | Instant keyword filtering across product titles, types, and tags |
| `/blog` | 📰 **Blog** | Article listing with categories, tags, and live sidebar comments |
| `/blog/:slug` | 📖 **Blog Detail** | Full article view with interactive comment submission |
| `/about` | 🏢 **About Us** | Store mission, highlight blocks, team profiles, and testimonials |
| `/account` | 👤 **My Account** | Login/Register authentication and account management dashboard |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| ⚛️ **UI Library** | React `^19.0.0`, React DOM `^19.0.0` |
| 🧭 **Routing** | React Router DOM `^7.1.5` |
| ⚡ **Build Tool** | Vite `^6.2.0` (`@vitejs/plugin-react`) |
| 📘 **Languages** | TypeScript `~5.7.2` & JavaScript/JSX |
| 🧠 **State & Persistence** | React Context API (`StoreContext`) + Browser `localStorage` |
| 🎨 **Styling & Typography** | Custom CSS (`src/assets/styles.css`) + Google Fonts (`Montserrat`) |
| 🧹 **Linting** | ESLint `^9.21.0` with React Hooks & Refresh plugins |

---

## 📁 Project Structure

```text
shoprom website/
├── 📂 public/
│   └── 📂 images/                # Local blog & team photos (blog-1..3.jpg, team-1..4.jpg)
├── 📂 screenshots/               # Output screenshots & animated SVG assets for README
│   ├── 🎬 banner.svg             # Animated hero SVG banner
│   ├── 🌊 footer-wave.svg        # Animated footer SVG wave
│   ├── 🖼️ home.jpg
│   ├── 🖼️ collections.jpg
│   ├── 🖼️ catalog.jpg
│   ├── 🖼️ sale.jpg
│   ├── 🖼️ blog.jpg
│   ├── 🖼️ about.jpg
│   ├── 🖼️ account.png
│   └── 🖼️ account-dashboard.png
├── 📂 src/
│   ├── 📂 assets/
│   │   ├── ProductCard.jsx       # Product card with Add to Cart, Quick View & Wishlist actions
│   │   ├── ProductCarousel.jsx   # Reusable horizontal product carousel
│   │   ├── StoreContext.jsx      # Global state (cart, wishlist, currency, auth, orders)
│   │   ├── StoreModals.jsx       # Slide-over Cart, Wishlist & Quick View modal
│   │   ├── shopData.js           # Store catalog, collections, slides, brands & blog data
│   │   └── styles.css            # Global responsive storefront styles
│   ├── 📂 components/
│   │   ├── Brand.jsx             # Shop by brand logo grid
│   │   ├── Category.jsx          # Homepage category directory blocks
│   │   ├── Dealstoday.jsx        # Today's Deals carousel
│   │   ├── Footer.jsx            # Newsletter bar, footer links & scroll-to-top button
│   │   ├── Gift.jsx              # Find the perfect gift collage
│   │   ├── Header.jsx            # Top bar, search, currency selector, cart & sticky nav
│   │   ├── Herosection.jsx       # Auto-playing hero slider
│   │   ├── Mostview.jsx          # Most-viewed items carousel
│   │   └── Seller.jsx            # Best sellers carousel & promo banners
│   ├── 📂 pages/
│   │   ├── About.jsx             # About Us page
│   │   ├── Account.jsx           # Auth & customer account dashboard
│   │   ├── Blog.jsx              # Blog listing, post detail & comments
│   │   ├── Collection.jsx        # Collections directory & filterable catalog/sale pages
│   │   └── Home.jsx              # Home storefront layout
│   ├── App.tsx                   # Route definitions & modal mount
│   └── main.tsx                  # React root entry point
├── index.html                    # HTML template with Montserrat Google Font
├── package.json                  # Project dependencies & scripts
└── vite.config.ts                # Vite configuration
```

---

## 📸 Output Screenshots

### 1. 👤 Account / Login & Registration Page
![Shoprom Account Login & Registration Page](screenshots/account.png)

### 2. ✅ My Account Dashboard (After Account Creation / Login)
![Shoprom My Account Dashboard](screenshots/account-dashboard.png)

### 3. 🏠 Home Page
![Shoprom Home Page](screenshots/home.jpg)

### 4. 🗂️ Collections Directory
![Shoprom Collections Page](screenshots/collections.jpg)

### 5. 📦 Product Catalog & Filters
![Shoprom Catalog Page](screenshots/catalog.jpg)

### 6. 🏷️ Sale Page
![Shoprom Sale Page](screenshots/sale.jpg)

### 7. 📰 Blog Page
![Shoprom Blog Page](screenshots/blog.jpg)

### 8. 🏢 About Us Page
![Shoprom About Us Page](screenshots/about.jpg)

---

## 🚀 Getting Started

### 📋 Prerequisites

- **Node.js** `v18+` recommended
- **npm** (included with Node.js)

### ⚙️ Installation & Local Run

1. **Navigate to the project directory:**
   ```bash
   cd "shoprom website"
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:** Visit the local URL printed in the terminal (default: `http://localhost:5173`).

---

## 📜 Available Scripts

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | ⚡ Start the Vite development server with Hot Module Replacement |
| `npm run build` | 📦 Run TypeScript check (`tsc -b`) and build production bundle to `dist/` |
| `npm run preview` | 👀 Preview the production `dist/` build locally |
| `npm run lint` | 🧹 Run ESLint checks across the codebase |

---

## 👨‍💻 Author

<div align="center">

### **Visrpariya Krish** *(visrpariya krish)*

🛒 Designer & Developer of the **Shoprom Wholesale E-Commerce Website**

<br />


</div>
