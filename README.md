# Sloe Fit - Shopify Theme

A modern, fitness-focused Shopify Theme 2.0 store built for Sloe Fit brand. This theme features a dark, high-contrast design with neon green accents, optimized for supplements and fitness products.

## Features

- **Shopify Theme 2.0 Architecture**: Fully modular with sections and blocks
- **Modern Design System**: Dark theme with neon green (#00FF00) primary color
- **Responsive Layout**: Mobile-first design that looks great on all devices
- **Customizable Sections**: All sections are editable through the Shopify theme editor
- **Performance Optimized**: Clean code with minimal dependencies

## Design Tokens

### Colors
- **Primary**: #00FF00 (Neon Green)
- **Secondary**: #FFFFFF (White)
- **Accent**: #32CD32 (Lime Green)
- **Background Default**: #000000 (Black)
- **Background Card**: #121212 (Dark Gray)
- **Background Border**: #222222 (Medium Gray)
- **Text Headings**: #FFFFFF (White)
- **Text Body**: #FAFAFA (Off White)

### Typography
- **Font Family**: Inter (Google Fonts)
- **Font Weights**: 400 (Regular), 700 (Bold)

### Layout
- **Max Container Width**: 1200px
- **Page Padding**: 24px

## Installation

### Method 1: Upload to Shopify

1. **Compress the theme folder** into a ZIP file
2. **Go to your Shopify Admin** → Online Store → Themes
3. Click **"Add theme"** → **"Upload ZIP file"**
4. Select your theme ZIP file and upload
5. Once uploaded, click **"Customize"** to start editing

### Method 2: Using Shopify CLI (Recommended for Development)

1. **Install Shopify CLI** (if not already installed):
   ```bash
   npm install -g @shopify/cli @shopify/theme
   ```

2. **Navigate to theme directory**:
   ```bash
   cd path/to/sloe-fit-theme
   ```

3. **Connect to your store**:
   ```bash
   shopify theme dev
   ```

4. **Push to Shopify**:
   ```bash
   shopify theme push
   ```

## Theme Structure

```
sloe-fit-theme/
├── assets/
│   └── theme.css                 # Main stylesheet with design tokens
├── config/
│   ├── settings_schema.json      # Theme settings configuration
│   └── settings_data.json        # Default theme settings
├── layout/
│   └── theme.liquid              # Main layout template
├── locales/
│   └── en.default.json           # English translations
├── sections/
│   ├── announcement-bar.liquid   # Announcement bar section
│   ├── header.liquid             # Header with navigation
│   ├── hero.liquid               # Hero section
│   ├── featured-collection-app.liquid  # App feature section
│   ├── featured-products.liquid  # Product showcase
│   ├── brand-story.liquid        # Brand story section
│   ├── newsletter.liquid         # Email signup
│   ├── footer.liquid             # Footer section
│   ├── main-product.liquid       # Product page template
│   ├── main-collection.liquid    # Collection page template
│   ├── main-cart.liquid          # Cart page template
│   ├── main-page.liquid          # Standard page template
│   └── main-404.liquid           # 404 error page
├── templates/
│   ├── index.json                # Homepage template
│   ├── product.json              # Product page template
│   ├── collection.json           # Collection page template
│   ├── cart.json                 # Cart page template
│   ├── page.json                 # Page template
│   └── 404.json                  # 404 template
└── README.md                     # This file
```

## Customization

### Editing Colors

1. Go to **Shopify Admin** → **Online Store** → **Themes**
2. Click **"Customize"** on your active theme
3. Click **"Theme settings"** (usually in the left sidebar)
4. Navigate to **"Colors"** section
5. Adjust colors as needed

### Editing Homepage Sections

1. In the theme editor, select the homepage
2. Each section can be:
   - **Reordered**: Drag and drop sections
   - **Hidden**: Click the eye icon
   - **Edited**: Click on the section and edit settings in the right panel
   - **Removed**: Click the three dots → Remove section
   - **Added**: Click "Add section" button

### Available Homepage Sections

- **Hero Section**: Main headline and CTA
- **Featured Collection - App**: Showcase your app or service
- **Featured Products**: Display products from a collection
- **Brand Story Snippet**: Tell your brand story
- **Email Newsletter Signup**: Collect email addresses

### Creating Navigation Menus

1. Go to **Shopify Admin** → **Online Store** → **Navigation**
2. Create or edit these menus:
   - **main-menu**: Used in the header
   - **footer**: Used in the Quick Links section
3. The header automatically pulls from the selected menu

## Required Setup

### 1. Add Products
- Go to **Products** → **Add product**
- Add at least 2 products to showcase on the homepage

### 2. Create Collections
- Go to **Products** → **Collections** → **Create collection**
- Add products to your collections

### 3. Configure Homepage
- Go to the theme customizer
- Edit the "Featured Products" section
- Select which collection to display

### 4. Set Up Navigation
- Create a main menu with links to:
  - Shop (link to /collections/all)
  - The App (link to /pages/app)
  - About Us (link to /pages/about)
  - Contact Us (link to /pages/contact)

### 5. Create Pages
Create these pages in **Online Store** → **Pages**:
- **About** (handle: about)
- **App** (handle: app)
- **Contact** (handle: contact)

### 6. Configure Announcement Bar
- In theme settings → Sections → Announcement Bar
- Edit the announcement text
- Toggle visibility on/off

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. **Optimize Images**: Use Shopify's built-in image optimization
2. **Lazy Loading**: Images automatically lazy load
3. **Minimal JavaScript**: Theme uses minimal JS for better performance
4. **Modern CSS**: Uses CSS variables for better performance

## Support & Documentation

### Shopify Resources
- [Shopify Theme Documentation](https://shopify.dev/themes)
- [Liquid Documentation](https://shopify.dev/api/liquid)
- [Theme Architecture](https://shopify.dev/themes/architecture)

### Theme Customization
For advanced customization, edit the files directly or use the Shopify CLI for a development workflow.

## Credits

- **Design**: Sloe Fit Brand
- **Typography**: [Inter by Rasmus Andersson](https://fonts.google.com/specimen/Inter)
- **Built with**: Shopify Theme 2.0 standards

## Version

**Version**: 1.0.0  
**Last Updated**: November 2024  
**Shopify Theme Version**: 2.0

---

Made with ⚡ for Sloe Fit

