# Pankaj Kumar - Portfolio

Personal portfolio website of **Pankaj Kumar**, a frontend developer. Built with plain HTML, CSS and JavaScript, with no frameworks and no build step.

Live site: `https://<your-username>.github.io/<repo-name>/`

## Pages

- `index.html` - animated landing page: name, role, one-line tagline and a *Get Started* button
- `Home.html` - the full portfolio: header with navigation, hero, About, feature cards, Skills, Projects, Contact and footer

## Features

- Custom cursor (dot + ring) that grows on links
- Cards lift slightly on hover, nav links light up so you can see which one opens
- All text types itself in as you scroll to it
- Hero tagline keeps typing and changing
- 4 icon feature cards, skills ticker, project cards with GitHub links
- Contact section with email, GitHub, LinkedIn and a message form
- Responsive layout with media queries, fade-in on scroll, hover effects on buttons and links
- Accessibility: skip link, focus styles, reduced-motion support (typing and cursor effects switch off)

## Run locally

1. Download or clone this repository
2. Keep `index.html` and `Home.html` in the same folder
3. Open `index.html` in a browser

## Deploy on GitHub Pages

1. Create a public repository and upload all files
2. Open **Settings -> Pages**
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

## Customization

- Email: `MAIL` constant at the bottom of `Home.html` (currently pankajarya9728@gmail.com)
- Projects: the `pr` array in `Home.html` (title, description, tags, repo name under github.com/AgriVertex)
- About text and facts: the `#about` section in `Home.html`
- Colors: CSS variables at the top of each file

## Structure

```text
portfolio/
├── index.html
├── Home.html
└── README.md
```

## Author

**Pankaj Kumar** - Frontend Developer
