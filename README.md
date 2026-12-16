# Grocery List

A fast, mobile-first, installable web app for creating monthly home grocery lists and exporting them as crisp, printable **A4 PDFs** or WhatsApp messages.

**Live App:** [https://msubham06.github.io/GroceryList/](https://msubham06.github.io/GroceryList/)

---

## The Story Behind It

I built this app for my mom.

Every month, she used to sit down with a notebook and write the entire grocery list by hand. As she got older, remembering every single item on the spot—and rewriting the same rice, dal, oil, and household staples month after month—took a lot of time and effort.

**Grocery List** was created to free her from manual paper writing. Instead of starting from a blank page, she can open the app from her phone's home screen, load her regular staples in one tap, visually browse categories like a modern grocery app, adjust pack sizes or weights without typing, and export a clean A4 PDF to send straight to Dad.

What used to take 20–30 minutes of writing now takes a couple of minutes of tapping.

---

## Key Features

- **Familiar, Modern Interface:** Clean Instamart-style layout with a home dashboard, category tile grid, split vertical category rail, and a toggle between **2-column Grid** and **List** views.
- **187+ Pre-Loaded Indian Home Essentials:** Organized across 10 everyday categories (Rice & Flours, Dals & Pulses, Oils/Ghee/Sugar, Spices & Masala, Drinks & Health, Noodles & Snacks, Sauces & Aids, Personal Care, Home & Cleaning, and Puja & Utility).
- **1-Tap Regular Staples & Last Bill:** Quickly load your most common recurring items or browse the items from your previous grocery bill.
- **Smart Quantity & Pack Controls:** No typing required. Pick weights (`100gm` to `10kg`), liquids (`120ml` to `5Ltr`), packet sizes (`Small`, `Medium`, `Big`), or packet/piece counts with inline steppers and a fine-adjust bottom sheet.
- **Custom One-Off Items:** Add anything not in the catalog in seconds.
- **A4 PDF Export & WhatsApp Share:** Preview the final list in either **Simple Numbered** or **Grouped by Category** format, download a crisp A4 PDF with tick boxes for shopping, or share directly to WhatsApp / copy as plain text.
- **60-Day Auto-Cleanup History:** Every downloaded list is saved locally for 60 days so you can reopen, edit, and re-download it if you forget something—or copy it for next month. Lists older than 60 days are removed automatically.
- **Auto-Saved Drafts:** Closing the browser mid-list never loses your selected items.
- **Product Images with Automatic Fallback:** Drop `.jpg` photos into the `images/` folder and they load lazily on every card. Missing images automatically display crisp category icons.
- **Installable PWA:** Add it to an Android or iPhone home screen to launch it full-screen with a smooth opening animation and custom app icon.
- **Zero Backend, 100% Free:** Runs entirely in the browser using `localStorage`—no accounts, no servers, and no tracking.

---

## Use It for Your Own Home

Anyone can fork this repository and customize it for their own family's grocery list:

1. **Fork this repository** on GitHub.
2. **Customize your items:** Open `index.html`, find the `RAW_CATALOG` array, and add, rename, or remove items. Each line follows this format:
   ```js
   ['item-id', 'Display Name', 'category-id', 'type', defaultQty, 'defaultUnit', isStaple, 'pack note', 'search tags', 'defaultSize']
   ```
   - `type`: `'weight'`, `'liquid'`, `'size'`, or `'count'`
   - `isStaple`: `1` (included in 1-tap Regular Staples) or `0`
3. **Add product images (optional):** Place `.jpg` images inside the `images/` folder matching each item's `id` (for example, `images/sugar.jpg`).
4. **Publish with GitHub Pages:**
   - Go to **Settings > Pages**.
   - Under **Build and deployment > Branch**, select `main` and `/ (root)`, then click **Save**.
5. **Install on a phone:** Open your live link in **Chrome** (Android) or **Safari** (iPhone) and tap **Add to Home Screen** (or **Install App**).

---

## Project Structure

```text
GroceryList/
├── index.html          # Complete single-file web app (HTML, CSS, JS)
├── manifest.json       # PWA configuration for home-screen install
├── logo.png            # App logo (navbar, favicon, iPhone icon)
├── icon-192.png        # Android PWA icon (192x192)
├── icon-512.png        # Android PWA icon (512x512)
├── images/             # Optional product photos (<item-id>.jpg)
└── README.md           # Project documentation
```

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** (zero build tools)
- **Tailwind CSS** (via CDN)
- **jsPDF & jsPDF-AutoTable** (client-side A4 PDF generation)
- **LocalStorage** (drafts, view preference, and 60-day history)
