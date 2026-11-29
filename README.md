<p align="center">
  <img src="images/screenshot.png" alt="VIP Guest House Website Preview" width="800">
</p>


# VIP Guest House — Official Website

A clean, responsive, single-file landing page built with **HTML5** and **Bootstrap 5.3** for **VIP Guest House**. Designed for fast loading and easy deployment, all custom styling is written inline within `index.html` with zero external CSS or custom JavaScript dependencies.

## Features

- **Single-File Architecture:** Complete markup and inline CSS contained within `index.html` using the official Bootstrap 5.3 CDN.
- **Responsive Navigation:** Sticky top navigation bar with smooth anchor links (`Home`, `Rooms`, `Meeting Room`, `Contact`) and a mobile collapse menu.
- **Hero Showcase:** Full-width banner introducing the guest house with clear calls to action.
- **Room Catalog & Rates:** Responsive card grid displaying five room categories with nightly rates in PKR:
  - Standard Single Room (`PKR 6,000 / night`)
  - Twin Room (`PKR 8,000 / night`)
  - Deluxe Double Room (`PKR 9,000 / night`)
  - Deluxe Quadruple Room (`PKR 12,000 / night`)
  - Deluxe King Suite (`PKR 15,000 / night`)
- **Meeting & Events Section:** Dedicated showcase for the 50+ capacity conference and training room.
- **Contact & Location Panel:** Direct phone, WhatsApp, email details, and an external Google listing link for directions.

## Project Structure

```text
vip-guest-house/
├── index.html               # Main single-file website (HTML + Bootstrap 5.3 + inline CSS)
├── images/
│   └── meeting-room.jpg     # Photo displayed in the Meeting Room section
└── README.md                # Project documentation
```

## Getting Started

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/your-username/vip-guest-house.git
   ```
2. **Add your meeting room photo:** Place your image at `images/meeting-room.jpg` so it renders properly in the Meeting Room section.
3. **Open locally:** Double-click `index.html` to view the site in any web browser—no build tools or local server required.

## Deployment (GitHub Pages)

Because this project uses a single static `index.html` file, you can host it for free using **GitHub Pages**:

1. Push your files (`index.html`, `images/`, and `README.md`) to your GitHub repository.
2. Go to your repository **Settings** → **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your `main` branch and `/ (root)` folder, and click **Save**.

## Built With

- [Bootstrap 5.3.3](https://getbootstrap.com/) — Responsive grid, navbar, cards, and utility classes
- [Google Fonts](https://fonts.google.com/) — *Playfair Display* (headings) and *DM Sans* (body copy)

## License

© 2026 VIP Guest House. All rights reserved.
