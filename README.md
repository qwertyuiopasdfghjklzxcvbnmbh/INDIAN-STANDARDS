# INDIAN STANDARDS 🇮🇳

**"What are the chances of finding your ideal match in India?"**

A complete, mobile-first Indian demographic probability calculator built with **React + TypeScript + Vite + Tailwind CSS + Lucide Icons + Framer Motion**, powered exclusively by verified Indian datasets (Census of India, MoHFW Population Projections 2011–2036, NFHS-5, MoSPI PLFS, AISHE, and CBDT), and pre-configured for zero-cost **GitHub Pages** hosting.

---

## Project Structure

```text
indian-standards/
├── .github/workflows/deploy.yml   # Automatic GitHub Pages CI/CD deployment
├── public/
│   ├── data/                      # 10 verified Indian CSV datasets + JSON + documentation
│   ├── images/hero-illustration.svg
│   ├── 404.html                   # SPA fallback for GitHub Pages
│   └── favicon.ico
├── src/
│   ├── calculator/statsEngine.ts  # India-only joint-distribution engine (ages 18–70)
│   ├── components/                # Navbar, Hero, Calculator, Sliders, FilterCard, Results, Footer
│   ├── data/indianData.ts         # Verified Indian demographic parameters & source links
│   ├── hooks/useCalculatorState.ts# Filter state, hash routing, URL share encoding, dark/light theme
│   ├── pages/                     # Stats, Methodology, Data Sources, About, Privacy
│   ├── styles/index.css           # Reference #2C4050 / #34495E / #55D8F5 theme
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
├── vite.config.ts                 # Configured with base: './' for GitHub Pages
├── .gitignore
└── LICENSE
```

---

## 1. Local Installation & Development

Prerequisites: **Node.js 18+** (or 20+) and **npm**.

```bash
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

To test the production build locally:

```bash
npm run build
npm run preview
```

---

## 2. Upload to GitHub & Deploy on GitHub Pages (Recommended: GitHub Actions)

1. Create a new public repository on GitHub named **`indian-standards`** (do not initialize with a README).
2. Inside the unzipped `indian-standards/` folder, run:

```bash
git init
git add .
git commit -m "Initial commit: Indian Standards Calculator"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/indian-standards.git
git push -u origin main
```

3. On GitHub, open your repository → **Settings** → **Pages**:
   - Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included `.github/workflows/deploy.yml` workflow will automatically run `npm install`, `npm run build`, and publish `dist/` to:
   - `https://<YOUR-USERNAME>.github.io/indian-standards/`

### Alternative: Manual `gh-pages` Branch Deployment

```bash
npm install
npm run deploy
```

Then select the **`gh-pages`** branch under **Settings → Pages**.

---

## 3. Data Transparency & Verified Indian Sources

- **MoHFW Population Projections (2011–2036)**: 2026 projected population (142.59 Cr), sex ratio, and broad age shares.
- **Census of India 2011**: Table C-14 (5-year age cohorts), Table C-02 (marital status), State-wise & Rural-Urban populations.
- **NFHS-5 (2019–21)**: Adult BMI, obesity (BMI ≥ 30.0: 4.0% men, 6.4% women), regional adult heights, and schooling.
- **MoSPI PLFS (2023–24 & CY2024/CY2025)**: LFPR, WPR, individual monthly earnings, and education attainment.
- **AISHE (2021–22 & 2022–23)** & **CBDT ITR Statistics**: Higher education enrolment/GER and individual tax-filer anchors.
- Traits not measured by official Indian surveys (**Grooming / Facial Hair**, **Athletic / Broad Build** somatotypes) are explicitly marked **Data unavailable** and excluded from numerical calculations.
