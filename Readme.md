# Portfolio Website

A responsive Arabic (RTL) portfolio website for a front-end developer, built with plain HTML, Tailwind CSS and vanilla JavaScript. No build step or dependencies are needed to run it.

## Features

- **Dark / light mode** toggle
- **Settings sidebar** to switch the site font (Tajawal, Cairo, Alexandria) and choose from 6 theme colors, with a reset button
- **Portfolio gallery** with filter buttons (All, Web, E-commerce, App, Design)
- **Testimonials carousel** with next/previous buttons and indicators, adapting the number of visible cards to the screen size
- **Scroll spy** that highlights the current section in the navigation bar
- **Scroll-to-top** button that appears after the hero section
- **Sections:** Hero, Statistics, About, Skills, Portfolio, Experience, Testimonials, Contact
- Fully responsive layout with accessible labels and ARIA attributes

## Built With

- HTML5
- [Tailwind CSS](https://tailwindcss.com) v4 (precompiled into `css/style.css`)
- Vanilla JavaScript (ES6)
- [Font Awesome 7](https://fontawesome.com) icons (loaded from cdnjs)
- [Google Fonts](https://fonts.google.com): Tajawal, Cairo and Alexandria

## Getting Started

No installation is required.

1. Clone or download the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `index.html` in your browser.

Or serve it locally, for example with the VS Code **Live Server** extension or:

```bash
npx serve .
```

An internet connection is needed to load the icons and fonts from their CDNs.

## Project Structure

```
Assignment-10/
├── index.html        # Page markup for all sections
├── css/
│   └── style.css     # Compiled Tailwind CSS
├── js/
│   └── index.js      # Theme, fonts, filters, carousel, scroll behavior
└── imgs/             # Hero image, project thumbnails, avatars, favicon
```

## Customization

- **Content:** edit the text, project cards and testimonials directly in `index.html`.
- **Contact details:** replace the placeholder email (`mustafa@example.com`) and phone number (`+201012345678`) in `index.html` with your own.
- **Theme colors:** edit the `themeColorsList` array at the top of `js/index.js`.
- **Images:** replace the files in `imgs/` with your own, keeping the same file names or updating the paths in `index.html`.

## Deployment

The site is fully static, so it can be hosted for free on:

- **GitHub Pages:** go to *Settings → Pages*, choose the `main` branch and the root folder, then save.
- **Vercel / Netlify:** import the repository and deploy with the default settings. No build command is needed.

## Notes

- The contact form is front-end only. It has no backend, so submitting it does not send a message yet. Connect it to a service such as Formspree or EmailJS to make it work.
- Theme, font and color choices are not saved between visits.

## Author

**Mostafa Ashraf**, front-end developer.

## License

This project is for educational and portfolio purposes.