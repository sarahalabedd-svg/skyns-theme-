# SKYNS Landing Page — Shopify Theme

A complete Shopify theme built around the SKYNS collagen jelly sticks landing page.

---

## How to deploy to Shopify via GitHub

### 1. Create a GitHub repository
1. Go to [github.com/new](https://github.com/new)
2. Name it something like `skyns-theme`
3. Set it to **Private** (recommended)
4. Click **Create repository**

### 2. Push these files to GitHub
Upload the contents of this folder (not the folder itself) to the root of your repository. Your repo root should look like:

```
assets/
config/
layout/
locales/
sections/
templates/
README.md
```

> ⚠️ **Important:** The folders must be at the **root** of the repo, not inside a subfolder. Shopify will reject a nested structure.

You can do this via:
- **GitHub Desktop** — drag the files in
- **Command line:**
  ```bash
  git init
  git add .
  git commit -m "Initial SKYNS theme"
  git branch -M main
  git remote add origin https://github.com/YOUR-USERNAME/skyns-theme.git
  git push -u origin main
  ```

### 3. Connect to Shopify
1. Shopify Admin → **Online Store → Themes**
2. Click **Add theme → Connect from GitHub**
3. Authorize Shopify to access your GitHub account
4. Select the `skyns-theme` repository and the `main` branch
5. Click **Connect**

### 4. Customise in the Theme Editor
1. Click **Customize** on the newly added theme
2. Select **SKYNS Landing Page** section
3. Upload your product image, hero image, founder photo
4. Connect your Shopify product (for live pricing + add-to-cart)
5. Edit all copy, bullets, FAQ, reviews, etc.
6. Click **Publish** when ready

---

## Theme structure

```
assets/
  theme.css              Base reset styles
config/
  settings_schema.json   Theme-level settings (favicon, etc.)
  settings_data.json     Saved settings values
layout/
  theme.liquid           Main HTML wrapper (all pages use this)
locales/
  en.default.json        English strings
sections/
  skyns-landing.liquid   The full landing page section
templates/
  index.liquid           Home page → loads skyns-landing section
  product.liquid         Minimal product page
  cart.liquid            Minimal cart page
  404.liquid             404 error page
```

---

## Customisable content (via Theme Editor)

Every piece of copy and image is editable in the Shopify Theme Customizer — no code needed:

- Announcement bar text
- Hero headline, subtext, bullets, CTA
- Hero product image
- "Why SKYNS" cards
- Ingredients (name, dose, photo, description)
- Science stats
- Founder story (photo + text)
- Timeline steps (Week 1, Month 1, 3+ Months)
- Trust badges
- Customer reviews
- FAQ questions & answers
- Final CTA heading + subtext

---

## Adding a new section or block
In **Shopify Admin → Online Store → Themes → Customize**, click **Add section** or **Add block** inside the SKYNS Landing Page section.

---

Built with ❤️ for SKYNS.
