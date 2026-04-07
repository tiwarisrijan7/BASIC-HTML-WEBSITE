# BASIC HTML WEBSITE

A multi-page, HTML-only website built with a strong focus on semantic structure, accessibility, and SEO. No CSS or JavaScript is used — the project serves as a clean foundation that can be easily styled later.

## Table of Contents

- [Overview](#overview)
- [Pages](#pages)
- [Project Structure](#project-structure)
- [Semantic Elements Used](#semantic-elements-used)
- [Accessibility Features](#accessibility-features)
- [SEO Features](#seo-features)
- [Getting Started](#getting-started)
- [Future Improvements](#future-improvements)
- [License](#license)

## Overview

This project demonstrates proper use of HTML5 semantics across a four-page website. Every page shares a consistent global structure — header with navigation, main content area, and footer — while each page serves a distinct purpose.

## Pages

### Home (index.html)

The landing page introduces the site with a welcome message and a highlights section featuring a project and an article.

### Projects (projects.html)

A listing of five web development projects. Each project is wrapped in an `<article>` element with a title and description.

### Articles (articles.html)

A listing of five articles covering topics like semantic HTML, CSS architecture, accessibility, performance, and responsive design.

### Contact (contact.html)

A contact form with fields for name, email, and message. Built with proper `<label>` associations, input types, and ARIA attributes for full accessibility.

## Project Structure

```
BASIC-HTML-WEBSITE/
|-- index.html
|-- projects.html
|-- articles.html
|-- contact.html
|-- README.md
```

## Semantic Elements Used

| Element     | Purpose                                      |
| ----------- | -------------------------------------------- |
| `<header>`  | Site-wide header containing title and nav     |
| `<nav>`     | Primary navigation with links to all pages    |
| `<main>`    | Primary content area of each page             |
| `<section>` | Thematic grouping of related content          |
| `<article>` | Self-contained pieces (projects, articles)    |
| `<footer>`  | Site-wide footer with copyright information   |
| `<form>`    | Contact form with labeled, accessible inputs  |

## Accessibility Features

- `aria-label` on navigation and section elements for screen reader context
- `aria-current="page"` on the active navigation link
- `aria-required="true"` on required form fields
- Proper `<label>` elements linked to inputs via `for`/`id` pairs
- Logical heading hierarchy (h1 > h2 > h3) on every page
- Semantic HTML that conveys meaning without relying on visual styling

## SEO Features

- Unique `<title>` tag for each page
- Descriptive `<meta name="description">` per page
- Relevant `<meta name="keywords">` per page
- `<meta name="author">` for authorship attribution
- `<meta name="robots" content="index, follow">` to allow search engine crawling
- Clean heading structure for content indexing

## Getting Started

No build tools or dependencies are required. Simply open any of the HTML files in a web browser:

1. Clone or download this repository.
2. Open `index.html` in your browser.
3. Use the navigation links to move between pages.

```bash
# Clone the repository
git clone https://github.com/your-username/BASIC-HTML-WEBSITE.git

# Open the homepage
open index.html
```

## Future Improvements

- Add an external CSS stylesheet for visual design and responsive layout
- Integrate JavaScript for form validation and interactivity
- Add Open Graph meta tags for social media sharing
- Include a favicon
- Deploy to GitHub Pages or a similar hosting platform

## License

This project is open source and available under the [MIT License](LICENSE).
