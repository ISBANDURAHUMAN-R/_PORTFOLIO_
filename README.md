## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO/actions/workflows/ci.yml"><img src="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">   <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">   <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
CODSOFT_taskno_PORTFOLIO/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── .gitignore
├── achievements.html
├── contact.html
├── experience.html
├── index.html
├── LICENSE
├── netlify.toml
├── OPTIMIZATION_NOTES.md
├── projects.html
├── README.md
├── resume.pdf
├── script.js
├── skills.html
├── style.css
├── vercel.json
└── (*.pdf, *.svg, *.webp, *.png, *.jpg assets)
```
```

❖ Key Features

- Modular multi-page structure separating Home, Projects, Skills, Experience, Achievements, and Contact sections.
- Comprehensive technical skills matrix displaying proficiencies in AI, Python, web development, and databases.
- Featured project showcase providing architectural summaries, technology tags, and direct repository links.
- Downloadable resume and certificate assets alongside responsive mobile navigation and theme styling.

➵ Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO.git
   cd CODSOFT_taskno_PORTFOLIO
   ```
2. Open `index.html` directly in a browser or serve locally:
   ```bash
   python -m http.server 8000
   ```

⬢ Technologies Used

- **Markup:** Semantic HTML5
- **Styling:** CSS3 (Design Tokens, CSS Grid, Responsive Media Queries)
- **Scripting:** Vanilla JavaScript
- **Deployment Config:** Netlify (`netlify.toml`), Vercel (`vercel.json`)

➴ System Architecture

```mermaid
graph TD
    subgraph Navigation["Multi-Page Static\nSite"]
        Index["index.html<br/>Hero\n& Overview"]
        Projects["projects.html<br/>Rep\nositories"]
        Skills["skills.html<br/>Full-\nStack & AI"]
        Experience["experience.html<br/>C\nareer Timeline"]
        Achievements["achievements.html<br/\n>Certifications"]
        Contact["contact.html<br/>Soci\nal Channels"]
    end

    subgraph ClientCore["Interactive Client"]
        NavRouter["Navigation\nRouter<br/>& Active\nLink"]
        ThemeEngine["Theme Switcher\n&<br/>Preference\nStore"]
        ScrollObserver["Intersection\nObserver<br/>& Reveal\nFX"]
        FormHandler["Client Validation\n&<br/>Contact\nDispatcher"]
    end

    subgraph StylesheetLayer["CSS3 Design System"]
        Tokens["Design\nTokens:<br/>Colors &\nFonts"]
        Grid["CSS Grid\nLayout<br/>System"]
        Responsive["Media\nQuery<br/>Breakpoints"]
    end

    Index & Projects & Skills & Experience & Achievements & Contact --> NavRouter
    Index & Projects & Skills & Experience & Achievements & Contact --> ThemeEngine
    Index & Projects & Skills & Experience & Achievements & Contact --> ScrollObserver
    Contact --> FormHandler
    Tokens --> Grid --> Responsive
```

```mermaid
flowchart TD
    Visit["Open\nindex.html<br/>or\nSubpage"] --> Style["Apply\nstyle.css<br/>Tokens\n& Grid"]
    Style --> Script["Init\nscript.js<br/>Theme &\nNav State"]
    Script --> Observe["Run Scroll\nReveal<br/>& Active\nLinks"]
    Observe --> Interact["Browse Pages\nor<br/>Submit Contact"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO.git
   cd CODSOFT_taskno_PORTFOLIO
   ```
2. Open `index.html` directly in a browser or serve locally:
   ```bash
   python -m http.server 8000
   ```

※ Developer

**Isbandu Rahuman R.**

## About The Project

This repository contains a multi-page personal developer portfolio built with semantic HTML5, CSS3, and JavaScript during the CodSoft Web Development Internship. It organizes technical projects, programming skills, academic background, certifications, and contact channels into an accessible web experience.

## System Architecture

```mermaid
graph TD
    subgraph Navigation["Multi-Page Static Site"]
        Index["index.html<br/>Hero & Overview"]
        Projects["projects.html<br/>Repositories"]
        Skills["skills.html<br/>Full-Stack & AI"]
        Experience["experience.html<br/>Career Timeline"]
        Achievements["achievements.html<br/>Certifications"]
        Contact["contact.html<br/>Social Channels"]
    end

    subgraph ClientCore["Interactive Client"]
        NavRouter["Navigation Router<br/>& Active Link"]
        ThemeEngine["Theme Switcher &<br/>Preference Store"]
        ScrollObserver["Intersection Observer<br/>& Reveal FX"]
        FormHandler["Client Validation &<br/>Contact Dispatcher"]
    end

    subgraph StylesheetLayer["CSS3 Design System"]
        Tokens["Design Tokens:<br/>Colors & Fonts"]
        Grid["CSS Grid Layout<br/>System"]
        Responsive["Media Query<br/>Breakpoints"]
    end

    Index & Projects & Skills & Experience & Achievements & Contact --> NavRouter
    Index & Projects & Skills & Experience & Achievements & Contact --> ThemeEngine
    Index & Projects & Skills & Experience & Achievements & Contact --> ScrollObserver
    Contact --> FormHandler
    Tokens --> Grid --> Responsive
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Visit["Open index.html<br/>or Subpage"] --> Style["Apply style.css<br/>Tokens & Grid"]
    Style --> Script["Init script.js<br/>Theme & Nav State"]
    Script --> Observe["Run Scroll Reveal<br/>& Active Links"]
    Observe --> Interact["Browse Pages or<br/>Submit Contact"]
```

## Usage

Open `http://localhost:8000` in your web browser and navigate across `index.html`, `projects.html`, `skills.html`, `experience.html`, `achievements.html`, and `contact.html`.

## Testing

No automated test suite is configured in this repository; pages and responsive behavior are verified manually in a browser and via `.github/workflows/ci.yml`.

## Future Improvements

- Migrate contact form submission to a serverless API endpoint with spam protection.
- Add automated link-checking and Lighthouse CI audits.
- Add dark/light theme toggle persistence across all subpages if expanded.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, and submit a pull request with your updates.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [https://github.com/ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

