# QR Pro Studio

**QR Pro Studio** is a production-grade, 100% offline-capable vector and print QR code generator delivered as a single self-contained HTML file. Built for designers, print shops, developers, marketers, and operations teams, it combines a standards-compliant ISO/IEC 18004 QR encoder, deep brand customization, real-time scan reliability auditing, automated decode verification, high-DPI raster/PDF/ZIP export, and multi-QR print sheet layouts—all running locally in the browser with **zero external CDNs, zero backend servers, zero tracking, and zero expiring redirect links**.

## Table of Contents

 1. [What Is QR Pro Studio?](https://www.google.com/search?q=%23what-is-qr-pro-studio)

 2. [How It Works (Internal Architecture)](https://www.google.com/search?q=%23how-it-works-internal-architecture)

 3. [Complete Feature Reference](https://www.google.com/search?q=%23complete-feature-reference)

    * [Content & Payload Types (19)](https://www.google.com/search?q=%23content--payload-types-19)

    * [Design, Geometry & Brand Customization](https://www.google.com/search?q=%23design-geometry--brand-customization)

    * [Center Logo & 48 Built-In Vector Icons](https://www.google.com/search?q=%23center-logo--48-built-in-vector-icons)

    * [Print Engineering, Export Formats & Sheet Layouts](https://www.google.com/search?q=%23print-engineering-export-formats--sheet-layouts)

    * [Scan Reliability Audit & Automated Decode Verification](https://www.google.com/search?q=%23scan-reliability-audit--automated-decode-verification)

    * [Batch CSV / JSON Generation & ZIP Export](https://www.google.com/search?q=%23batch-csv--json-generation--zip-export)

    * [Workflow, Presets, History & Shareable Links](https://www.google.com/search?q=%23workflow-presets-history--shareable-links)

 4. [Why It's Different From Other QR Code Makers](https://www.google.com/search?q=%23why-its-different-from-other-qr-code-makers)

 5. [Key Advantages](https://www.google.com/search?q=%23key-advantages)

 6. [Batch Import Format Guide](https://www.google.com/search?q=%23batch-import-format-guide)

 7. [Keyboard Shortcuts](https://www.google.com/search?q=%23keyboard-shortcuts)

 8. [Security, Privacy & Data Integrity](https://www.google.com/search?q=%23security-privacy--data-integrity)

 9. [Browser Compatibility & Offline Behavior](https://www.google.com/search?q=%23browser-compatibility--offline-behavior)

10. [Project Structure](https://www.google.com/search?q=%23project-structure)

11. [Deployment Guide (GitHub → Vercel & Static Hosts)](https://www.google.com/search?q=%23deployment-guide-github--vercel--static-hosts)

## What Is QR Pro Studio?

Most online QR code generators are either stripped-down hobby tools with basic black squares, or SaaS platforms that trap users behind recurring subscriptions, watermarks, low-resolution exports, and "dynamic" redirect URLs that break the moment a subscription lapses.

**QR Pro Studio** puts a complete print-and-vector QR workstation into a single static web application:

* **Direct Static Encoding**: Every QR code encodes your exact payload directly (URL, WiFi credentials, vCard, UPI/PayPal payment link, calendar event, etc.). Once printed, your QR codes work forever.

* **True Zero-Dependency Runtime**: All CSS, UI icons, QR encoding, ZIP archiving, and PDF generation live inline inside `index.html`. Nothing is fetched from external CDNs at runtime.

* **Print-First Precision**: Size codes in physical units (`in`, `cm`, `mm`, or `px`), control quiet-zone margins, export lossless SVG or up to `1200 DPI` rasters, add trim/crop marks to multi-QR A4/Letter sheets, and verify scanability before printing.

## How It Works (Internal Architecture)

QR Pro Studio is engineered around four self-contained, zero-dependency JavaScript subsystems inside `index.html`:

### 1. Pure-JavaScript ISO/IEC 18004 QR Encoder (`QRCore`)

* **Full Version & ECC Coverage**: Automatically selects the smallest valid QR matrix from **Version 1 (`21×21`) through Version 40 (`177×177`)** across all four ISO error-correction levels:

  * `L` — \~7% codeword recovery (lowest density)

  * `M` — \~15% codeword recovery

  * `Q` — \~25% codeword recovery

  * `H` — \~30% codeword recovery (recommended when embedding logos or decorative styles)

* **UTF-8 Byte Mode**: Encodes arbitrary Unicode text via `TextEncoder`, preserving international characters, emojis, and structured formats (`VCARD`, `VEVENT`, `WIFI`).

* **GF(256) Reed-Solomon Math**: Computes exact generator polynomials and error-correction remainders over Galois Field GF(256) with primitive polynomial `0x11d`, splits data into short/long blocks per ISO Table 9, and interleaves data and EC codewords.

* **Optimal Mask Selection**: Evaluates all **8 ISO mask patterns** using penalty scoring (adjacent runs, `2×2` blocks, and dark/light module balance), then writes BCH(15,5) format information and BCH(18,6) version information (for Version 7+).

### 2. Resolution-Independent Vector SVG Compositor

* Computes a unified `1000×1000` coordinate system that dynamically reserves safe bands for outer frames, top/bottom frame captions, quiet-zone margins, and centered logo padding—preventing frame text from clipping or invading the quiet zone.

* Renders custom data modules (including neighbor-aware connected styles like **Fluid/Connected**, **Vertical Bars**, **Horizontal Bars**, and **Stripe/Ribbon**), custom finder eye frames (including inward-pointing **Teardrop** geometry), custom eyeballs, linear/radial SVG gradients with unique per-render gradient IDs (preventing ID collisions in batch sheets), and base64-embedded center logos.

### 3. Real-Time Scan Reliability & Canvas Decode Verifier

* **Heuristic Pre-Flight Audit**: Continuously computes WCAG relative-luminance contrast ratios across foreground, gradient stops, custom eye colors, and background; measures exact quiet-zone thickness in modules (flagging anything under the ISO-recommended `4.0` modules); checks logo area coverage and ECC pairing; and flags high-density matrices (`89×89` and `121×121+`).

* **1-Click Automated Decode Verification (`Verify Decode`)**: Rasterizes the final styled SVG (including custom modules, gradients, eye colors, and center logo) onto an offscreen `600×600` canvas, samples every non-function module center against the expected matrix to estimate damaged codewords relative to the Reed-Solomon recovery budget, and—in browsers supporting the native `BarcodeDetector` API—runs an independent OS-level QR decode check to confirm a byte-for-byte payload match.

### 4. Native Binary Exporters (`ZipBuilder` & `buildPdfFromJpeg`)

* **Client-Side ZIP Writer (`ZipBuilder`)**: Builds valid `.zip` archives (Store method with IEEE 802.3 CRC-32 checksums, Local File Headers, Central Directory, and EOCD record) directly in memory for batch SVG and PNG downloads.

* **Client-Side PDF Writer (`buildPdfFromJpeg`)**: Constructs valid single-page `%PDF-1.4` documents with exact physical MediaBox dimensions in points (`inches × 72`), embedded JPEG `/DCTDecode` image streams, and exact `xref` byte offsets—with automatic fallback to browser print if needed.

## Complete Feature Reference

### Content & Payload Types (19)

| Category | Payload Types | Output Standard / Format | 
| ----- | ----- | ----- | 
| **Core (8)** | **URL**, **Text**, **WiFi**, **vCard**, **Email**, **Phone**, **SMS**, **WhatsApp** | `https://`, plain UTF-8, `WIFI:S:...;T:...;P:...;;`, `VCARD 3.0`, `mailto:`, `tel:`, `smsto:`, `https://wa.me/` | 
| **Extended (11)** | **Geo**, **Map**, **Event**, **Payment**, **Crypto**, **Social**, **App**, **Meeting**, **Coupon**, **Review**, **Raw** | `geo:lat,lng`, Google Maps Search/Directions, `VEVENT`, URL / `upi://pay` / `paypal.me`, `coin:address?amount=`, 22 social platforms, app/meeting/review URLs, structured `COUPON`, exact raw payload | 

Additional content utilities:

* **13 Quick-Start Templates**: Pre-configured realistic templates for Website Link, WiFi Access Card, Business Contact, Event Invitation, Support Email, Social Profile, Map Location, Payment Link, App Download, Meeting Link, Coupon Offer, Review Link, and Plain Text.

* **Upload QR Image to Clone**: Upload any existing PNG, JPG, or WebP QR image to decode its payload via `BarcodeDetector` and immediately load it into the editor for restyling.

* **Strict Per-Field Validation**: Validates required fields, `http://`/`https://` URLs, email syntax, minimum phone digit counts, latitude/longitude bounds (`-90..90`, `-180..180`), event end-after-start chronology, UPI ID format, 3-letter currency codes, and numeric amounts—focusing the offending input and switching to the Content tab automatically if export is triggered with invalid input.

### Design, Geometry & Brand Customization

* **17 Data Module Styles**: `Square (Classic)`, `Gapped Tile`, `Dots / Circle`, `Micro-Dot`, `Rounded`, `Extra Rounded`, `Fluid / Connected`, `Vertical Bars`, `Horizontal Bars`, `Stripe / Ribbon`, `Hexagon`, `Octagon / Beveled`, `Classy Diamond`, `Leaf / Teardrop`, `Cross / Plus`, `4-Point Star`, `Heart`.

* **14 Corner Eye Frame Styles**: `Square Frame`, `Double Square`, `Soft Squircle`, `Rounded Frame`, `Circle Frame`, `Double Circle`, `Leaf / Diagonal`, `Inverted Leaf`, `Teardrop` (automatically oriented inward toward the QR center for all three corners), `Shield / Arch`, `Octagon / Chamfered`, `Open Brackets`, `Dashed Ring`, `Dotted Ring`.

* **14 Corner Eyeball Styles**: `Square Eyeball`, `Rounded Square`, `Circle Eyeball`, `Small Dot`, `Hollow Ring`, `Diamond Eyeball`, `Leaf / Diagonal`, `Inverted Leaf`, `Teardrop`, `Hexagon`, `Octagon`, `Cross / Plus`, `4-Point Star`, `Heart`.

* **19 Outer Printable Frame Styles**: `None`, `Simple Border`, `Double Hairline`, `Rounded Card`, `Badge Frame`, `Viewfinder Corners`, `"SCAN ME" Pill Banner`, `Top Header Bar`, `Bottom Footer Bar`, `Polaroid Card`, `Speech Bubble (Bottom)`, `Speech Bubble (Top)`, `Phone Frame`, `Retail Hang Tag`, `Postage Stamp`, `Offset Shadow Card`, `Coupon Dashed`, `Ticket Stub`, `Poster Card`.

* **Frame Typography**: Independent controls for **Top Caption**, **Bottom Caption**, **Caption Font** (`Sans-Serif`, `Serif`, `Monospace`, `Rounded Display`), **Caption Size** (`18px–44px`), **Border Width** (`1px–20px`), **Frame Color**, and **Caption Color**.

* **Color System**:

  * Synced color pickers + hex inputs for **Foreground**, **Background**, **Eye Frame**, **Eyeball**, **Gradient End**, **Frame Border**, and **Caption Text**.

  * **5 Quick High-Contrast Swatches** (Classic Black, Deep Cobalt, Forest Green, Burgundy, Charcoal).

  * **Transparent Background** toggle paired with a live CSS transparency checkerboard preview.

  * **Independent Corner Eye Colors** toggle for two- and three-tone brand QR codes.

  * **Foreground Gradients**: Linear (custom `0°–360°` angle) or Radial.

### Center Logo & 48 Built-In Vector Icons

* **48 Built-In Vector Center Icons**: Ready-to-embed crisp SVG icons with live **Icon Tint** color customization:

  * *Communication & Web*: WiFi, Link, Phone, Email, Message, Globe, Share / Paper Plane, Subscribe Bell, Website Laptop, Mobile App, Download, QR Badge.

  * *Commerce & Hospitality*: Storefront, Shopping Bag, Shop Cart, Payment Card, Price Tag, Discount %, Coupon Gift, Restaurant Utensils, Menu Coffee, Delivery Truck, Parcel Package, Instant Pay Zap.

  * *Places, Events & Travel*: Map Pin, Directions Compass, Travel Plane, Calendar Event, Event Ticket, Hours Clock, Home, Office Building.

  * *Business, Media & Badges*: Contact User, Business Briefcase, Document, Catalog Book, Video Play, Music, Podcast Mic, Support Headphones, Photo Camera, Star, Heart, Verified Check, Secure Lock, Official Shield, Award / Review, Eco / Organic Leaf.

* **Custom Logo Upload**: Drag-and-drop or browse for `SVG`, `PNG`, or `JPG` files (up to `5 MB`), keyboard-accessible dropzone (`Enter`/`Space`), automatic switch to ECC `H`, **Logo Size** slider (`5%–35%` with `>30%` scan-risk alert), **Padding** slider (`0–15px`), and **Clear Modules Behind Logo** background mask toggle.

### Print Engineering, Export Formats & Sheet Layouts

* **Physical Sizing**: Define exact square dimensions in **Inches (`in`)**, **Centimeters (`cm`)**, **Millimeters (`mm`)**, or **Pixels (`px`)** alongside independent quiet-zone margin units.

* **Resolution Control**: Export rasters at `72`, `150`, `300`, `600`, or `1200 DPI` with automatic `8192×8192 px` canvas safety clamping (and clear guidance to use Vector SVG for billboard/large-format scale).

* **Standardized Export Filenames**: Automatically formats downloads as `QR_<DATATYPE>_<DDMMYY>_<SESSIONID>.<ext>` (e.g., `QR_WIFI_091226_4821.svg`) so print jobs stay organized.

* **Supported Exports**:

  * **Vector SVG** (lossless, self-contained, Illustrator/Inkscape/Figma ready)

  * **PNG** (supports transparency)

  * **JPG** (solid background, `94%` quality)

  * **WebP** (modern web delivery, supports transparency)

  * **PDF** (exact physical inch page dimensions, generated client-side)

  * **Base64 SVG** (1-click clipboard copy with `execCommand` fallback)

  * **Single-QR Print** (isolated `@media print` view with zero UI chrome)

  * **Printable Sheet Layout**: Configure **A4 (`210×297 mm`)** or **Letter (`8.5×11 in`)**, grid density (`1×1`, `2×2`, `3×3`, `4×6`), page margin (`0–40 mm`), cell gap (`0–20 mm`), custom under-QR label, optional raw payload text, and **Print Trim / Crop Marks** on every cell.

### Scan Reliability Audit & Automated Decode Verification

* Live **0–100 Scan Reliability Score** with status pill (`Scan safe`, `Test print`, `Scan risk`, `Input error`).

* Real-time telemetry readout for **Contrast Ratio**, **Quiet Zone (modules)**, **Logo Coverage (%)**, and **Matrix Density**.

* **Verify Decode** button runs rendered-canvas pixel sampling + ECC headroom estimation + native `BarcodeDetector` verification (where supported).

* **Live Camera Scan Validator** modal lets you point a webcam or phone camera at your screen or physical test print to confirm real-world scanability.

### Batch CSV / JSON Generation & ZIP Export

* Import `.csv` (RFC-4180 quoted-field parser) or `.json` files with up to **250 records** per batch, or click **Load Sample (4 items)** to test immediately.

* Every row is validated individually with inline status indicators; clicking any row previews it live in the right-hand dock using your current brand styling.

* Export validated batches as:

  * **Download ZIP (SVGs)** — individual named `.svg` files in one `.zip` archive

  * **Download ZIP (PNGs)** — individual named `.png` files in one `.zip` archive

  * **Download SVG Sheet** — combined multi-page printable vector sheet

  * **Export Batch JSON** — normalized batch record export

  * **Print Batch Sheet** — multi-page paginated print layout using your Printable Sheet settings and crop marks

### Workflow, Presets, History & Shareable Links

* **Undo / Redo**: 40-step in-memory history stack accessible from the header buttons or keyboard shortcuts.

* **Saved Brand Presets (`localStorage`)**: Save named visual configurations (modules, eyes, colors, frames, typography, print specs, center icon) and reapply them to any payload in one click.

* **Recent QR History (`localStorage`)**: Automatically logs your last 20 exported/applied payloads for instant recall.

* **Shareable URL Hash Presets**: Click **Share** to serialize your current studio configuration (excluding large uploaded raster logos) into a `#state=...` URL hash and copy it—opening the link restores the exact design with zero server storage.

* **Settings JSON Import / Export**: Full state backup and transfer across machines.

* **Theme & Confirmation Safety**: Persistent Light/Dark mode and an in-page **Reset Confirmation Modal** so you never accidentally lose work.

## Why It's Different From Other QR Code Makers

| Aspect | Typical Commercial QR Platforms | Open-Source / Simple Generators | QR Pro Studio | 
| ----- | ----- | ----- | ----- | 
| **Static vs. Dynamic Trap** | Often default to tracked redirect URLs that expire when a free trial ends. | Static codes, usually plain black-and-white. | Pure static payloads that **never expire**, paired with commercial-grade styling. | 
| **Privacy & Compliance** | Sends WiFi passwords, vCards, payment IDs, and batch lists to remote servers. | Varies; often loads third-party analytics or CDN scripts. | **100% client-side, zero network calls**—sensitive data never leaves the browser. | 
| **Offline Capability** | Requires internet connection and account login. | Breaks if CDN scripts (`qrcode`, `tailwindcss`, `jspdf`, `fontawesome`) are unreachable. | **Zero external dependencies**—works offline as a local `.html` file or installed PWA. | 
| **Print Shop Readiness** | Pixel-only PNGs; vector SVG/PDF/high-DPI often paywalled. | Usually basic PNG/SVG without physical sizing or sheet imposition. | True `in`/`cm`/`mm` sizing, up to `1200 DPI`, vector SVG, physical PDF, A4/Letter sheets, and **trim/crop marks**. | 
| **Scan Verification** | Rarely warns when gradients, low contrast, or oversized logos break scanning. | No scan reliability diagnostics. | Real-time **Scan Reliability Audit** + 1-click **Verify Decode** + live camera validator. | 
| **Batch Generation** | Commonly restricted to paid enterprise tiers. | Usually single-QR only. | Built-in CSV/JSON batch engine with **individual SVG/PNG ZIP** and multi-page print sheets. | 

## Key Advantages

1. **Zero Recurring Costs & Zero Vendor Lock-In**: Host it free on Vercel, GitHub Pages, Cloudflare Pages, Netlify, or shared cPanel hosting—or run it straight from a local folder.

2. **Zero Build Pipeline Maintenance**: No `package.json`, no bundler breakage, no `node_modules` vulnerabilities, and no framework upgrades to chase.

3. **Hardened Client-Side Security**: Strict regex validation (`^data:image/(png|jpeg|svg\+xml);base64,[A-Za-z0-9+/=]+$`) on uploaded logos and imported JSON settings prevents SVG attribute injection and XSS; all captions and batch labels are HTML-escaped.

4. **Accessible & Keyboard-Friendly**: Semantic ARIA tabs (`tablist`/`tab`/`tabpanel`), `aria-pressed` type selectors, explicit `<label for>` bindings, keyboard-activatable dropzones, modal focus restoration, `Escape`-to-close dialogs, and `prefers-reduced-motion` support.

5. **Instant First-Load Performance**: No external font downloads, no icon font flashes, and no runtime CSS framework JIT compilation.

## Batch Import Format Guide

### CSV Example

```
name,type,url,ssid,password,encryption,email,subject,code,title
Homepage,url,https://example.com,,,,,,,
Guest_WiFi,wifi,,Studio-Guest,welcome2026,WPA,,,,
Support_Desk,email,,,,,support@example.com,Help,,
Promo_Code,coupon,,,,,,,SAVE20,20% Off

```

### JSON Example

```
[
  { "name": "Homepage", "type": "url", "url": "https://example.com" },
  { "name": "Guest_WiFi", "type": "wifi", "ssid": "Studio-Guest", "password": "welcome2026", "encryption": "WPA" },
  { "name": "Support_Desk", "type": "email", "email": "support@example.com", "subject": "Help" },
  { "name": "Promo_Code", "type": "coupon", "code": "SAVE20", "title": "20% Off" }
]

```

Supported generic fallback columns: `value`, `payload`, or `content` (automatically mapped to the primary field of the row's `type`, or encoded as `raw`).

## Keyboard Shortcuts

| Shortcut | Action | 
| ----- | ----- | 
| `Ctrl + Z` / `Cmd + Z` | Undo last design or content change | 
| `Ctrl + Y` / `Ctrl + Shift + Z` / `Cmd + Shift + Z` | Redo change | 
| `Escape` | Close active modal (Camera Scanner, Printable Sheet, Reset Confirmation) | 
| `Enter` / `Space` (on Logo Dropzone) | Open file browser to upload custom logo | 

## Security, Privacy & Data Integrity

* **Zero Telemetry**: No analytics, no cookies, no outbound `fetch`/`XHR` calls.

* **Local-Only Persistence**: Theme preference, Saved Brand Presets, and Recent QR History are stored exclusively in browser `localStorage` (safely wrapped in `try/catch` for private-browsing environments).

* **Input & Import Sanitization**: Imported JSON settings files are validated against strict type whitelists, numeric bounds, hex color regexes, and base64 image data-URI regexes before touching the DOM or SVG renderer.

* **No `alert()` / `confirm()` / `prompt()`**: All confirmations and notifications use accessible in-page modals and live-region toasts.

## Browser Compatibility & Offline Behavior

* **Core Studio (QR Generation, All Styles, SVG/PNG/JPG/WebP/PDF/ZIP Export, Print Sheets, Presets, Undo/Redo)**: Works in all modern desktop and mobile browsers (Chrome, Edge, Safari, Firefox) **100% offline**.

* **Native `BarcodeDetector` Features (Upload QR Image to Clone, Live Camera Scan Validator, OS-Level Decode Cross-Check)**: Supported natively in Chrome, Edge, Android Chrome, and Safari 17+. In browsers without `BarcodeDetector` (such as Firefox desktop), **Verify Decode** still performs full canvas pixel-sampling and Reed-Solomon ECC budget verification, and camera/image upload controls display a clear compatibility notice.

* **PWA Offline Caching**: When deployed over HTTPS (e.g., Vercel), `sw.js` caches the app shell (`index.html`, `manifest.webmanifest`, and icons) using a **network-first strategy for HTML** (ensuring deployments update immediately when online) with seamless offline fallback.

## Project Structure

```
.
├── index.html            # Complete self-contained application (HTML, CSS, QRCore, ZipBuilder, PDF writer, UI)
├── vercel.json           # Vercel static headers (security headers, camera=(self), cache rules)
├── sw.js                 # Network-first HTML / cache-first icon Service Worker for PWA offline mode
├── manifest.webmanifest  # Installable Progressive Web App manifest
├── icon.svg              # Vector application icon
├── icon-192.png          # Maskable PWA icon (192×192)
├── icon-512.png          # Maskable PWA icon (512×512)
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation

```

## Deployment Guide (GitHub → Vercel & Static Hosts)

### Option 1: Deploy to Vercel via GitHub (Recommended)

1. Create a new GitHub repository and push all files from the project root.

2. Sign in to [Vercel](https://vercel.com) and click **Add New Project**.

3. Import your GitHub repository.

4. Keep **Framework Preset** set to **Other**, and leave **Build Command** and **Output Directory** blank (Vercel serves the repository root directly using `vercel.json`).

5. Click **Deploy**. Your site will be live over HTTPS with PWA installability and camera scanner permissions (`Permissions-Policy: camera=(self)`) enabled automatically.

### Option 2: Local Offline Use

Double-click `index.html` to open it directly in any browser—no local server, build step, or internet connection required. *(Note: PWA installation and Service Worker registration require HTTPS or `http://localhost`.)*