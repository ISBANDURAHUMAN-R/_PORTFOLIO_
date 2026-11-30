# ◈ PERSONAL PORTFOLIO — Developer Portfolio Website

<p align="center">
  <img src="assets/banner.png" alt="Personal Portfolio Banner" width="100%">
</p>

<p align="center">
  A multi-page developer portfolio showcasing projects, technical skills, academic background, achievements, and contact information.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Responsive-Design-blue" alt="Responsive Design">
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

---

## ✴︎ About

This repository contains a multi-page personal developer portfolio built with semantic HTML5, CSS3, and JavaScript during the CodSoft Web Development Internship.

It organizes technical projects, programming skills, academic background, achievements, and contact channels into an accessible and responsive web experience.

## ❖ Key Features

- **Multi-Page Navigation:** Separate pages for Home, Projects, Skills, Experience, Achievements, and Contact.
- **Technical Skills Matrix:** Displays proficiencies in AI, Python, web development, and databases.
- **Project Showcase:** Presents featured projects with architectural summaries, technology tags, and direct repository links.
- **Responsive Navigation:** Mobile-friendly navigation with CSS styling.
- **Interactive Theme Controls:** Theme switching and preference storage.
- **Scroll Animations:** Intersection Observer-based reveal effects.
- **Contact Handling:** Client-side form validation and contact dispatching.

## ➴ System Architecture

```mermaid
flowchart TD
    subgraph SITE["Multi-Page Static Website"]
        A["Home - index.html"]
        B["Projects - projects.html"]
        C["Skills - skills.html"]
        D["Experience - experience.html"]
        E["Achievements - achievements.html"]
        F["Contact - contact.html"]
    end

    subgraph JS["Interactive Client Engine"]
        G["Navigation Controller"]
        H["Theme Switcher & Preference Store"]
        I["Intersection Observer & Reveal Effects"]
        J["Client Validation & Contact Dispatcher"]
    end

    subgraph CSS["CSS3 Design System"]
        K["Design Tokens - Colors & Typography"]
        L["CSS Grid Layout"]
        M["Responsive Media Queries"]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G

    SITE --> H
    SITE --> I
    F --> J

    K --> L
    L --> M
```

## ⬢ Technologies Used

- HTML5
- CSS3
- JavaScript

## ⟡ Requirements

- Modern web browser

## ▲ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PORTFOLIO.git
```

### 2. Navigate to the Project

```bash
cd CODSOFT_taskno_PORTFOLIO
```

### 3. Launch the Local Server

```bash
python -m http.server 8000
```

### 4. Open in Browser

Visit:

`http://localhost:8000`

Alternatively, open `index.html` directly in a modern web browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

A multi-page personal portfolio built to showcase development projects, technical skills, and professional experience.
