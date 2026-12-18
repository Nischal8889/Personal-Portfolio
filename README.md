# Nischal Shrestha

Personal portfolio for a computer science student at Weber State University. The page has an introduction, education, skills, projects, and contact links. A control in the header switches the color theme between Auto, Light, and Dark. The choice is saved in the browser.

Live site: https://personal-portfolio-nischal8889.vercel.app

## Run it

From this folder:

```bash
npm install
npm run dev
```

`npm install` is only needed the first time. Open the address the terminal prints. Leave that command running, edit a file, save, and the page updates.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the local site. |
| `npm run build` | Builds the site into `dist`. |
| `npm run preview` | Serves the built site locally. |

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The shell. React draws the page inside `<div id="root">`. |
| `src/main.tsx` | Starts React. |
| `src/App.tsx` | The introduction and contact section. |
| `src/components/` | Header, education, skills, projects, and the theme control. |
| `style.css` | The look of the page. |
| `public/` | Files served as-is, such as the resume PDF. |

## Stack

Vite, React, TypeScript, and [Lucide](https://lucide.dev/) icons.
