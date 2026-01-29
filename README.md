# Modern Dentist Website

A fully functioning, 5-page responsive website for a dentist with a purple theme.

## Features
- **Clean URLs:** No `.html` extensions in URLs (when served from a web server).
- **Responsive:** Optimized for mobile and desktop.
- **Animations:** Reveal-on-scroll effects.
- **Modern UI:** Built with Inter font and custom SVG icons.

## How to Run Locally

### Option 1: Using Laragon (Recommended)
1. Ensure this folder is inside your `laragon/www/` directory.
2. Laragon will automatically create a virtual host (e.g., `http://website.test`).
3. Open `http://website.test` in your browser.

### Option 2: Using NPM (Fastest Local Server)
1. Open your terminal in this directory.
2. Run `npm start`.
3. The website will open automatically at `http://localhost:3000`.

### Option 3: Double-Click index.html
You can open `index.html` directly in your browser, but some "clean URL" links might behave differently than on a real server. For the best experience, use Option 1 or 2.

## Project Structure
- `index.html`: Home page
- `about/index.html`: About page
- `services/index.html`: Services page
- `contact/index.html`: Contact page
- `blog/index.html`: Blog listing
- `style.css`: Main styling
- `main.js`: Animations and mobile menu logic
