# Sabrina (Xinran) Bi: Engineering ePortfolio

First-year engineering student at UBC Okanagan (embedded systems, robotics, AI). This is my ePortfolio for APSC 169: an About Me page, a design project entry and a personal reflection.

| Page | File | What it is |
|---|---|---|
| About Me | `index.html` | Scroll-driven 3D fly-through: bio, headshot, why engineering, Beijing → Kelowna journey, projects, experience, recognition, interests, contact |
| Design Project | `project.html` | *Cooling Darwin with Green Infrastructure* (APSC 169, Team 01): three prototypes, data, design evolution, video, reports |
| Reflection | `reflection.html` | What? So what? Now what? and information gap, with a video slot |

## Folder structure

```
.
├── index.html        About Me page (self-contained: images and map data are embedded)
├── project.html      Design project page
├── reflection.html   Reflection page
├── images/           Prototype renders and diagrams used by project.html and reflection.html
├── files/
│   ├── report1.pdf … report5.pdf        The five project reports
│   └── XinranSabrina_Bi_Resume2026.pdf  Resume (linked from the About page)
├── .nojekyll
└── README.md
```

## Publish with GitHub Pages

1. Create a new repository on GitHub and push this folder to it (keep `index.html` at the top level).
2. In the repository go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then save.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

The pages load Three.js, GSAP (About page only) and Google Fonts from CDNs, so they need an internet connection. To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Things to edit

- **Reflection video:** `video/reflection.mp4` (with poster `video/reflection-poster.jpg`) plays directly on `reflection.html` through a `<video>` tag in `#vd`. To swap it, replace the file; to use YouTube instead, set `data-src` on `#vd` to the embed link.
- **Design project video:** set in `project.html` (`#vd`, `data-src`) and the "Watch it on YouTube" link below it.
- **About page text, links, skills, projects:** the `CONFIG` object near the top of the script in `index.html`.
- **Search engines:** `index.html` contains `<meta name="robots" content="noindex, nofollow">` so the site is not indexed. Remove that line if you want it to appear in search results.

## Credits

- Darwin photos on the project page come from Wikimedia Commons (links in the captions).
- Reports, models, renders and diagrams are my team's APSC 169 work.
