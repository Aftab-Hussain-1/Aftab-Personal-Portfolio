# Aftab-Personal-Portfolio
# Live Link: https://aftab-personal-portfolio.vercel.app/

A modern, responsive personal portfolio website for **Aftab Hussain**, a Cyber Security & Front-End Developer from Lahore, Pakistan.

Built as **Week 01 – Task 01** of the **System Bytes Web Development Internship**.

![Home section](screenshots/01-desktop-dark-home.png)

---

## About the project

This portfolio presents my skills, experience, education, certificates and projects in one clean, easy-to-navigate page. The design uses a "Midnight Emerald + Gold" palette in dark mode and a warm cream + emerald palette in light mode, with consistent fonts, spacing and card styles throughout.

## Features

- Fixed navigation bar with active-link highlighting
- Dark/light theme toggle (remembers your choice)
- Smooth scrolling between sections
- Hover effects on the profile photo, skill cards, project cards and certificates
- Clean skill progress bars with percentage labels
- Downloadable CV button
- Back-to-top button
- Contact form with validation (opens the visitor's email app)
- Fully responsive: desktop, tablet and mobile (hamburger menu)
- Accessible markup: semantic HTML5, alt text, ARIA labels and keyboard focus styles

## Sections

| # | Section | What it contains |
|---|---------|------------------|
| 1 | **Home** | Name, designation, intro, "Explore My Work" and "Download CV" buttons, profile photo |
| 2 | **About** | Short bio, interests, career goals, why technology, languages |
| 3 | **Education** | BS Digital Forensics & Cyber Security, ICS Computer Science |
| 4 | **Experience** | Internship and work timeline |
| 5 | **Skills** | 8 skill cards with progress bars |
| 6 | **Certificates** | 8 certifications and credentials |
| 7 | **Projects** | 3 project cards with images and descriptions |
| 8 | **Contact** | Email, phone, location, GitHub, LinkedIn and a contact form |

## Technologies used

- **HTML5**: semantic page structure
- **CSS3**: custom properties (design tokens), Flexbox, Grid, media queries
- **JavaScript (vanilla)**: theme toggle, mobile menu, active nav link, back-to-top, form handling
- **Google Fonts**: Sora and DM Sans

No frameworks or build tools are required.

## Folder structure

```
Week-01-Personal-Portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── cv/
│   │   └── Aftab_Hussain_CV.docx
│   └── images/
│       ├── aftab-photo.jpg
│       ├── project-phishing.svg
│       ├── project-tickets.svg
│       └── project-students.svg
├── screenshots/
└── README.md
```

## How to run locally

1. Download or clone this repository:
   ```bash
   git clone https://github.com/Aftab-Hussain-1/Week-01-Personal-Portfolio.git
   ```
2. Open the project folder.
3. Double-click `index.html` to open it in your browser.

No installation or server is needed. An internet connection is only used to load the Google Fonts.

## Customization

- **Colors:** edit the variables at the top of `css/style.css` (`:root`, `[data-theme="dark"]` and `[data-theme="light"]`).
- **Skills:** change the label and the `--level` value in the skill cards in `index.html`.
- **Photo:** replace `assets/images/aftab-photo.jpg` with your own image.
- **CV:** replace the file in `assets/cv/` and keep the same name, or update the link in `index.html`.
- **Project links:** update the "View on GitHub" links with each repository's URL.

## Screenshots

| Dark theme | Light theme |
|------------|-------------|
| ![Dark](screenshots/02-desktop-dark-full.png) | ![Light](screenshots/03-desktop-light-full.png) |

| Mobile home | Mobile menu | Photo hover |
|-------------|-------------|-------------|
| ![Mobile](screenshots/04-mobile-dark-home.png) | ![Menu](screenshots/05-mobile-menu.png) | ![Hover](screenshots/06-avatar-hover.png) |

## Assignment checklist

- [x] Home, About, Skills, Projects, Education and Contact sections
- [x] At least 5 skills with visual indicators
- [x] At least 3 project cards with images
- [x] Email, GitHub, LinkedIn and a contact form
- [x] Consistent fonts, spacing and a clean navigation bar
- [x] Bonus: dark/light theme, smooth scrolling, hover effects, CV download, back-to-top

## Author

**Aftab Hussain**
Cyber Security & Front-End Developer

- Email: [syedaftabhussainshah55@gmail.com](mailto:syedaftabhussainshah55@gmail.com)
- GitHub: [github.com/Aftab-Hussain-1](https://github.com/Aftab-Hussain-1)
- LinkedIn: [linkedin.com/in/aftab-hussain-1ab5bb304](https://linkedin.com/in/aftab-hussain-1ab5bb304)

---

*System Bytes – Turning Ideas Into Digital Solutions.*
