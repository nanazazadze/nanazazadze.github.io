# Personal website

A one-page personal website for Nana Zazadze: Georgian and English language teacher, linguist and Erasmus+ youth facilitator. The content comes from her 2025 Europass CV.

## Status

Live at https://nanazazadze.github.io, hosted free on GitHub Pages from the public repository `nanazazadze/nanazazadze.github.io` (branch `main`).

## How to update the live site

Edit the files, then commit and push to `main`. GitHub rebuilds the site within a minute or two.

```bash
git add -A
git commit -m "Describe the change"
git push
```

## How it is organised

| File | What it is |
|---|---|
| `index.html` | All page content: intro, about, what I do, experience, education and training, contact |
| `styles.css` | All styling, including phone and tablet layouts |
| `script.js` | Mobile menu, fade-in on scroll, footer year |
| `images/nana-zazadze.jpg` | Portrait, taken from the CV (250 × 250 px) |
| `favicon.svg` | Browser tab icon |
| `.claude/launch.json` | Local preview server setting for Claude |

## Stack

Plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies. Fonts are system fonts, so nothing is loaded from other sites.

## How to run it

Open `index.html` in a browser, or start a local server from this folder:

```bash
python3 -m http.server 8123
```

Then visit `http://localhost:8123`.

## Content decisions

- Date of birth, gender, street address and phone number from the CV are deliberately left out. Only the city and email address are shown.
- There is no "Download CV" button, because the PDF contains those private details.
- The Albania youth exchange is shown as "2021 – 22", as dated in the CV.
- Spellings corrected from the CV: Suceava, Kachreti, Pärnu, Krujë, United Societies of Balkans.
