# Tech Book Club Landing Page

**Live site: [https://tech-book-club-website.netlify.app/](https://tech-book-club-website.netlify.app/)**

A responsive landing page for a fictional tech book club, built with **Vite**, semantic HTML and plain CSS. It is a solution to the [Frontend Mentor](https://www.frontendmentor.io) premium challenge *Tech book club landing page*.

![Full-page screenshot of the Tech Book Club landing page on desktop](./screenshots/desktop.png)

## The challenge

This project is my solution to the [Tech book club landing page](https://www.frontendmentor.io/challenges/tech-book-club-landing-page-fZQidjHU73) challenge on Frontend Mentor. It is a premium challenge rated **Junior** that tests HTML and CSS skills, and it comes with desktop, tablet and mobile designs.

The goal is to build the landing page and match the design as closely as possible. Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

Suggested extras from the challenge page, such as hover transitions and a toast message on "Subscribe now", are ideas for later improvements.

## Features

- Responsive layout for mobile, tablet and desktop, with breakpoints at 768px and 1200px
- Art-directed hero and section images using `<picture>`, so each screen size loads the right file
- Hover and focus states on every interactive element (buttons, links, social icons)
- Semantic structure: `header`, `main`, `section`, `article`, `figure`, `footer`
- Self-hosted Inter and Martian Mono fonts
- No runtime dependencies. Vite is the only dev dependency

## Sections

1. Hero with headline, call to action and social proof
2. "Read together, grow together" benefits checklist
3. "Not your average book club" with tech logos overlay
4. Four-step reading journey
5. Membership plans: Starter, Pro and Enterprise
6. Testimonial
7. Closing call to action and footer

## Getting started

Requires [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm run dev       # start the dev server at http://localhost:5173
npm run build     # production build in /dist
npm run preview   # serve the production build locally
```

## Project structure

```
├── index.html          # page markup
├── src/
│   ├── main.js         # entry point, imports the stylesheet
│   └── style.css       # all styles, mobile-first
├── public/assets/      # fonts and images
└── screenshots/        # README screenshot
```

## Design notes

- Mobile-first CSS with `min-width` media queries
- A single `--gap` custom property controls vertical spacing between sections at each breakpoint
- Colours and fonts are defined as custom properties in `:root`

## Credits

Challenge, design and assets by [Frontend Mentor](https://www.frontendmentor.io/challenges/tech-book-club-landing-page-fZQidjHU73). The design files are not included in this repository.
