# AURA — Curated Lifestyle & Online Shopping Storefront

## Problem Statement
Modern online shoppers often face cluttered interfaces, slow page reloads, and disjointed cart or wishlist experiences when browsing lifestyle goods across multiple categories. **AURA** solves this by delivering a fast, responsive, zero-dependency storefront in a single self-contained file—combining real-time search, variant customization, wishlist management, and an end-to-end checkout flow with instant visual feedback.

---

## Features
- **Sticky Navigation & Live Search**:
  - Instant keyword filtering across product titles, categories, and descriptions on both desktop and mobile viewports.
  - Interactive category pills (*All*, *Electronics*, *Fashion*, *Home & Living*, *Accessories*) paired with price and popularity sorting.
  - Real-time animated badge counters for the Wishlist and Shopping Bag.
- **Curated Product Catalog & Quick View Modal**:
  - Responsive 10-item product grid displaying discount/status badges, star ratings, and one-click wishlist toggles.
  - Interactive **Quick View Modal** featuring product descriptions, dynamic variant selectors (color swatches, sizing, finishes, switch types, scents), and quantity controls.
- **Slide-Over Shopping Bag**:
  - Live-updating **Free Shipping Progress Bar** showing how much more is needed to unlock free delivery.
  - Quantity `+` / `-` steppers and instant item removal.
  - Built-in promo code engine supporting `SAVE10` for an automatic 10% subtotal discount.
  - Real-time calculation of subtotals, discounts, estimated tax, and shipping charges.
- **Wishlist Drawer**:
  - Dedicated slide-over drawer to review saved favorites and move items directly into the shopping bag with a single click.
- **Checkout & Order Confirmation Flow**:
  - Complete shipping and payment form inside the cart drawer with validation and an instant order confirmation summary.

---

## Tech Stack
- **Frontend**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS (via CDN) & Custom CSS transitions
- **Icons & Typography**: Lucide / Inline SVG Icons & Inter / Plus Jakarta Sans Google Fonts

---live

https://online-shopping-app-ruddy.vercel.app
## How to Run Locally

1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/aura-storefront.git
   cd aura-storefront
