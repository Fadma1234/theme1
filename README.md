# theme1 — Shopify Featured Collection Section

A custom Shopify theme section that displays a featured product collection with a fully configurable schema. Built with Liquid, compatible with any Online Store 2.0 theme (including Dawn).

---

## Live Preview

> **Deploy to see your live link:**
> 1. Push this repo to GitHub (see setup below)
> 2. Go to your Shopify Admin → **Online Store → Themes**
> 3. Click **Customize** on your active theme
> 4. Your live store URL will be in the format:
>    `https://your-store-name.myshopify.com`

---

## Features

- Picks any collection via the Theme Editor — no code changes needed
- Configurable heading, subheading, product count (2–12), and column layout (2–4 columns)
- Sale badge showing % discount, calculated automatically from compare-at price
- Sold out badge when product is unavailable
- Vendor / brand name toggle
- Quick add to cart — falls back to "Choose options" for multi-variant products
- "View all" link to the full collection page
- Responsive grid: 4 cols → 2 cols → 1 col on mobile
- Lazy-loaded images with correct aspect ratio attributes
- Empty state when no collection is selected
- Section-scoped CSS — only loads on pages where the section is present

---

## File Structure

```
theme1/
├── sections/
│   └── featured-collection.liquid   # Section template + schema
├── assets/
│   └── section-featured.css         # Section styles
└── README.md
```

---

## Schema Settings

| Setting ID | Type | Description |
|---|---|---|
| `subheading` | text | Small label above the heading |
| `title` | text | Main section heading |
| `collection` | collection | Collection picker in Theme Editor |
| `product_count` | range (2–12) | Number of products to display |
| `columns` | range (2–4) | Columns per row on desktop |
| `show_view_all` | checkbox | Show/hide "View all" link |
| `show_vendor` | checkbox | Show/hide vendor name |
| `show_quick_add` | checkbox | Show/hide quick add button |

---

## Setup

### Prerequisites

- [Node.js](https://nodejs.org) v18+
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli)
- A Shopify store (free dev store works)

### Install Shopify CLI

```bash
npm install -g @shopify/cli
```

### Pull your existing theme

```bash
shopify theme pull
```

### Add the section files

Copy `sections/featured-collection.liquid` and `assets/section-featured.css` into your theme folder.

### Run locally

```bash
shopify theme dev
```

This gives you a live preview URL (e.g. `http://127.0.0.1:9292`) with hot reload.

### Push to your store

```bash
shopify theme push
```

---

## Adding to a Page Template

Open `templates/index.json` (or any template) and add the section:

```json
{
  "sections": {
    "featured-collection": {
      "type": "featured-collection",
      "settings": {}
    }
  },
  "order": ["featured-collection"]
}
```

---

## Translations

Add these keys to `locales/en.default.json`:

```json
{
  "sections": {
    "featured_collection": {
      "view_all": "View all {{ title }}",
      "empty": "No products found."
    }
  }
}
```

---

## Git Workflow

```bash
# First time
git init
git add .
git commit -m "Add featured collection section"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main

# Every update after that
git add .
git commit -m "Your message"
git push
shopify theme push
```

---

## Dawn Theme Note

Dawn already ships a `featured-collection` section. To avoid conflicts, rename this file to `custom-featured-collection.liquid` and reference it as `"type": "custom-featured-collection"` in your template JSON.

---

## Built With

- [Shopify Liquid](https://shopify.dev/docs/api/liquid) — templating language
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) — local development
- [Dawn](https://github.com/Shopify/dawn) — reference theme
