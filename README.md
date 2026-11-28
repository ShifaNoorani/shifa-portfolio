# Shifa Noorani | Professional IT Portfolio

A responsive personal portfolio website for **Shifa Noorani**, a BS Software Engineering student at the University of Sindh, Jamshoro. It presents my profile, skills, projects, a project case study, education, certifications, achievements, CV and contact details.

Built for the *Parallel and Distributed Computing* additional learning activity (Department of Software Engineering, University of Sindh).

- **Live website:** _add your Vercel / Netlify URL here_
- **Repository:** https://github.com/ShifaNoorani/ _add this repository's name here_

## Features

- Light and dark themes with a toggle (saved in the browser, falls back to the system preference)
- Fully responsive layout with a mobile menu
- Project cards and detail pop-ups generated from a single `PROJECTS` array
- View and download buttons for the CV (PDF)
- Contact section with a `mailto:` link and a form that opens the visitor's email app
- Accessibility: skip link, semantic landmarks, keyboard focus styles, alt text, reduced-motion support

## Tech stack

Plain **HTML, CSS and JavaScript**. No build step, no dependencies. Typefaces (Literata, IBM Plex Sans) load from Google Fonts.

## Project structure

```
.
├── index.html               # the whole site: markup, styles and scripts
├── Shifa-Noorani-CV.pdf     # CV used by the View / Download buttons
├── assets/
│   ├── profile-monogram.jpg # avatar currently shown in the hero
│   └── profile-photo.jpg    # original avatar (kept for reference)
└── README.md
```

## Run locally

No installation is needed.

1. Clone the repository: `git clone https://github.com/ShifaNoorani/<repository-name>.git`
2. Open `index.html` in a browser.

Or serve it locally:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Editing content

Everything lives in `index.html`:

- **Projects:** edit the `PROJECTS` array near the bottom. Set `shot` to a screenshot path (for example `assets/uni.png`) to replace the preview graphic, and `demo` to a live URL to add a "View Live" button.
- **CV:** replace `Shifa-Noorani-CV.pdf` (keep the same file name, or change `CV_URL`).
- **Email:** change the `EMAIL` variable and the `mailto:` links.
- **Colours:** change the CSS variables at the top of the `<style>` block (`:root` for dark, `:root[data-theme=light]` for light).

## Deployment

**Vercel:** Add New → Project → Import the GitHub repository → Framework Preset: *Other* → leave build command empty and output directory as the root → Deploy.

**Netlify:** Add new site → Import an existing project → GitHub → choose the repository → leave the build command empty and set the publish directory to `.` → Deploy.

Every push to the main branch redeploys the site automatically.

## Credits

Design and content by Shifa Noorani. Typefaces: [Literata](https://fonts.google.com/specimen/Literata) and [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) (SIL Open Font License) via Google Fonts.
