# Abhishek Goswami — Developer Portfolio

A responsive multi-page personal developer portfolio built with **Next.js 13**, **React 18**, **Tailwind CSS**, and **Framer Motion**, featuring smooth page transitions, animated typography, an interactive skills & education showcase, featured projects, and curated articles.

**Live Demo:** [https://abhishekgoswamiportfolio.vercel.app](https://abhishekgoswamiportfolio.vercel.app)

---

## Pages & Features

- **Home (`/`):** Animated hero headline (`AnimatedText`), profile showcase, downloadable résumé (`Abhishek_Goswami_YoP_2024 resume.pdf`), and `HireMe` badge.
- **About (`/about`):** Personal bio, animated milestone counters (`AnimatedNumbers`), orbital `Skills` section, and `Education` timeline.
- **Projects (`/projects`):** Featured full-stack project card (`FeaturedProject`) and responsive project grid (`Project`) linking to GitHub repositories and live deployments.
- **Articles (`/blogs`):** Featured article cards (`FeaturedBlogs`) and an `All Articles` list (`Blog` / `MovingImage`) with hover image previews.
- **UI & Animations:** Shared `NavBar` and `Footer` layout, `AnimatePresence` route transitions (`Transition`), `Montserrat` Google Font via `next/font/google`, and responsive Tailwind CSS breakpoints.

---

## Tech Stack

- **Framework:** Next.js (`13.5.1`), React (`18.2.0`)
- **Styling:** Tailwind CSS (`3.4.1`), PostCSS, Autoprefixer
- **Animations:** Framer Motion (`10.6.0`)
- **Linting:** ESLint (`8.36.0`, `eslint-config-next`)
- **Hosting:** Vercel

---

## Project Structure

```text
myPortfolio/
├── public/
│   ├── All-Texts/
│   ├── images/
│   └── Abhishek_Goswami_YoP_2024 resume.pdf
├── src/
│   ├── components/
│   │   ├── Hooks/
│   │   ├── AnimatedText.js
│   │   ├── Education.js
│   │   ├── Experience.js
│   │   ├── Footer.js
│   │   ├── HireMe.js
│   │   ├── Icons.js
│   │   ├── Layout.js
│   │   ├── LiIcon.js
│   │   ├── Logo.js
│   │   ├── NavBar.js
│   │   ├── Skills.js
│   │   └── Transition.js
│   ├── pages/
│   │   ├── api/
│   │   ├── _app.js
│   │   ├── _document.js
│   │   ├── about.js
│   │   ├── blogs.js
│   │   ├── index.js
│   │   └── projects.js
│   └── styles/
├── .eslintrc.json
├── .gitignore
├── jsconfig.json
├── next.config.js
├── package.json
├── package-lock.json
├── postcss.config.js
├── README.md
└── tailwind.config.js
```

---

## Getting Started Locally

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- npm

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/TheBinaryNumberSystem/myPortfolio.git
   cd myPortfolio
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

- `npm run dev` — Start the Next.js development server
- `npm run build` — Create an optimized production build
- `npm start` — Run the production server (after `npm run build`)
- `npm run lint` — Run Next.js ESLint checks

---

## Author

**Abhishek Goswami** — [@TheBinaryNumberSystem](https://github.com/TheBinaryNumberSystem)
