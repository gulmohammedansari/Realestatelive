# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static real estate listing website for **ISMAIL REAL ESTATE** (ismailrealestate.in), a property broker in Mumbra, Mumbai. The site consists of:

- **index.html** - Public-facing website with property listings, filtering, detail overlays, and agent profile
- **admin.html** - Password-protected admin panel for adding/editing/deleting listings
- **CNAME** - GitHub Pages domain configuration

The site uses vanilla JavaScript (no build tools or frameworks) and connects to a Google Apps Script backend for data persistence.

## Architecture

### Frontend-Only Stack
- Pure HTML/CSS/JavaScript (no build process, no npm, no dependencies)
- Single-page application behavior via view toggling (home/profile views)
- All UI components hand-coded with inline SVG icons
- Neumorphic design system for admin panel; brass/ivory/ink color palette for public site

### Data Flow
```
index.html (public) ──┐
                      ├──> Google Apps Script Web App (API_BASE_URL)
admin.html (private) ─┘        ↓
                           Google Sheets backend
```

**API_BASE_URL**: `https://script.google.com/macros/s/AKfycbyzj-C0sgo35iRPOmigOawRjRvRrw_gRnq08vjWym_A39WoqmTtYOn0wSxwdXOqlWLC/exec`

The Apps Script handles:
- `?action=listings` - GET: fetch all listings
- `?action=inquiry` - POST: submit property inquiry form
- `?action=login` - POST: admin authentication
- `?action=addListing` - POST: add new listing (requires auth)
- `?action=updateListing` - POST: update existing listing (requires auth)
- `?action=deleteListing` - POST: remove listing (requires auth)
- `?action=uploadImage` - POST: upload image to Google Drive, returns public URL

### Mock Data Toggle
Both HTML files have a `USE_MOCK_DATA` flag:
- `true` - uses hardcoded MOCK_LISTINGS array (for offline development)
- `false` - fetches from Google Apps Script backend

When developing features that don't require live data, set `USE_MOCK_DATA = true` to work offline.

## Key Configuration Points

### Brand/Agent Information (index.html)
Lines 329-351 define `BRAND`, `AGENT`, and `CREDENTIALS` objects. Update these to change:
- Business name, city, tagline
- Agent name, title, contact details (phone, WhatsApp, email)
- Social media links (Instagram, Facebook)
- Professional credentials displayed on About page

### Admin Credentials
Admin authentication is handled server-side by the Apps Script. Username/password are NOT stored in the HTML files. Session credentials are stored in `sessionStorage` for the browser tab's lifetime.

### Design System Variables
Both files use CSS custom properties (`:root` block at top of `<style>`):
- Public site: `--ink`, `--brass`, `--ivory`, `--stone` for dark/luxe aesthetic
- Admin panel: `--neu`, `--neu-light`, `--neu-dark` for neumorphic shadows

## Development Workflow

### Testing the Public Site
1. Open `index.html` in a browser
2. No server required - works as static HTML
3. Toggle `USE_MOCK_DATA = true` to test without backend

### Testing the Admin Panel
1. Open `admin.html` in a browser
2. Login requires valid credentials from the Apps Script backend
3. Image uploads go to Google Drive and require authentication

### Deploying
This is a GitHub Pages site. Push to the `main` branch to deploy:
```bash
git add .
git commit -m "Update listings UI"
git push origin main
```

The site is served at the domain configured in `CNAME`.

## Common Development Tasks

### Adding a New Filter Type
1. Update the filter pills rendering in `renderStaticShell()` (index.html:598-606)
2. Add filter state to the `filters` object (line 573)
3. Update `getFilteredListings()` logic (lines 632-644)

### Modifying the Listing Card Layout
- Card HTML structure: `cardHTML()` function (lines 646-671)
- Card grid styles: `.ledger-grid` and `.ledger-card` (lines 78-97)
- Responsive breakpoints: `@media` queries (lines 172-194)

### Changing the Property Detail Overlay
- Overlay rendering: `renderOverlay()` function (lines 713-793)
- Gallery navigation: event handlers on lines 777-792
- Inquiry form: `renderInquiryForm()` function (lines 795-840)

### Admin Panel Changes
Admin UI is in `admin.html`:
- Login screen: `#admin-lock` div (lines 160-176)
- Dashboard: `#admin-dashboard` div (lines 179-288)
- Form wire-up: `wireAdminForm()` function (lines 619-699)
- Image upload with client-side resize: `uploadImageFile()` (lines 376-397)

## Data Schema

Each listing object has this structure:
```javascript
{
  id: "l1",                    // unique identifier
  code: "APX-014",             // display code
  title: "Riverside Villa",
  type: "Residential|Commercial",
  category: "Villa|Apartment|Office|Retail|Land|etc",
  status: "Available|Under Offer|Sold",
  price: 42000000,             // rupees
  location: "Area, City",
  sqft: 3800,
  beds: 4,                     // residential only
  baths: 4,                    // residential only
  config: "Grade-A · Floor 11", // commercial only
  year: 2021,                  // optional
  image: "https://...",        // main photo URL
  gallery: ["https://..."],    // array of photo URLs
  description: "...",          // paragraph
  amenities: ["24x7 Security", "..."] // array of strings
}
```

## File Structure
```
/
├── index.html          # Public site (listings + agent profile)
├── admin.html          # Admin panel (add/edit/delete listings)
├── index_Old Live.html # Backup/archive (do not modify)
└── CNAME               # GitHub Pages domain config
```

## Browser Compatibility Notes
- Uses modern ES6+ JavaScript (async/await, arrow functions, template literals)
- CSS Grid and Flexbox for layout
- No polyfills included - targets evergreen browsers only
- Backdrop-filter used for nav blur effect (graceful degradation in older browsers)

## Gotchas

1. **Cache-busting**: Listing fetches append `?_=${Date.now()}` to prevent stale cached responses after adding new listings
2. **CORS workaround**: Apps Script POST requests use `Content-Type: text/plain` (not `application/json`) to avoid preflight OPTIONS requests
3. **Image optimization**: Admin panel resizes/compresses images client-side before upload (max 1600px, 82% JPEG quality) to avoid hitting Apps Script POST size limits
4. **Session storage**: Admin credentials persist in `sessionStorage` (tab-scoped), not `localStorage`, for security
5. **15-second timeout**: All API calls use `AbortController` with 15s timeout to prevent hanging on network issues
6. **No XSS**: All dynamic content uses `escapeHtml()` helper before inserting into DOM
