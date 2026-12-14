# Shivanshu Kumar Srivastava — Portfolio

A responsive, single-page portfolio for showcasing Shivanshu's data analysis, MIS reporting, business intelligence, and machine-learning experience.

## Features

- Responsive layout for desktop, tablet, and mobile screens
- Profile, experience, projects, skills, education, and certifications sections
- Links to project repositories, certificates, LinkedIn, GitHub, and LeetCode
- Email and phone contact links
- Custom CSS illustrations for project cards; no JavaScript or build step required

## Run locally

Open `index.html` in a browser, or start a local web server from the project folder:

```powershell
py -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

In VS Code, you can also open the folder and use the Live Server extension to preview the site.

## Project structure

```text
.
├── index.html
├── README.md
├── assets/
│   └── css/
│       └── portfolio.css
└── images/
    └── shivanshu.png
```

## Customize

- **Profile photo:** Replace `images/shivanshu.png` with your image, keeping the same filename, or update the image path in `index.html`.
- **Content and links:** Edit the relevant sections in `index.html`.
- **Colors and layout:** Adjust the CSS variables near the top of `assets/css/portfolio.css`.
- **Typography:** The page uses DM Sans and Manrope from Google Fonts, with system-font fallbacks if they are unavailable.

## Deployment

This is a static website. It can be hosted on GitHub Pages, Azure Static Web Apps, or any static web host. No compilation or dependency installation is needed.
