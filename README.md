# Mohamed Bengrira | Professional Portfolio v2.0

<p align="center">
  <strong>Personal & Academic Portfolio</strong><br>
  A multilingual professional portfolio showcasing academic background, technical skills, projects, and areas of expertise.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0-0A84FF?style=for-the-badge" alt="Version 2.0">
  <img src="https://img.shields.io/badge/HTML5-CSS3-JavaScript-orange?style=for-the-badge" alt="Technologies">
  <img src="https://img.shields.io/badge/Languages-Arabic%20%7C%20French%20%7C%20English-16A085?style=for-the-badge" alt="Languages">
  <img src="https://img.shields.io/badge/Hosting-GitHub%20Pages-181717?style=for-the-badge&logo=github" alt="GitHub Pages">
</p>

---

## Overview

**Mohamed Bengrira Portfolio v2.0** is a multilingual personal and academic portfolio designed to present Mohamed Bengrira's educational background, technical skills, professional interests, and graduation project.

The website is built using native web technologies — HTML5, CSS3, and JavaScript — without relying on a frontend framework or requiring a backend server.

The interface supports Arabic, French, and English, including proper right-to-left (RTL) and left-to-right (LTR) layouts.

**Live Website:**  
[Open Mohamed Bengrira Portfolio](https://salah-eddine-program.github.io/mohamed-bengrira-portfolio/)

---

## Key Features

### User Interface & Experience
- Fully responsive layout for desktops, tablets, and smartphones.
- Three-language interface: Arabic, French, and English.
- Persistent language preference using local storage.
- Dark and light themes with saved user preference.
- Reading progress indicator while scrolling.
- Responsive mobile navigation.
- Active section indicator.
- Progressive reveal animations.
- Support for the operating system's reduced-motion preference.
- RTL/LTR layout support.

### Portfolio Sections
The website includes dedicated sections for:

- Personal introduction.
- Technical skills.
- Professional experience.
- Education and academic training.
- Certifications and learning progress.
- Graduation project.
- Technical Lab.
- Languages.
- Contact information.

### Graduation Project
The portfolio presents a visual overview of the graduation project based on **AES-RSA hybrid encryption**.

A dedicated project page provides a general explanation of the encryption concept in Arabic, French, and English.

The explanation distinguishes the general cryptographic principle from implementation details that have not been independently documented.

### Technical Lab
The Technical Lab introduces three proposed practical learning and documentation tracks:

1. **Enterprise Network Design** — Cisco networking and network architecture.
2. **Windows Server Administration** — Active Directory and centralized user management.
3. **Network Monitoring** — Infrastructure monitoring and connectivity observation.

These are clearly identified as proposed lab tracks, not verified completed projects.

### Certifications & Learning
The certifications section presents **CCNA as in preparation**.

No unverified certifications or completed qualifications are claimed.

### Contact & CV
- Direct phone and email links.
- WhatsApp contact link.
- Copy-email functionality.
- Contact form using `mailto:`.
- CV viewing and download in PDF format.
- Locally stored QR code for accessing the website from a mobile device.

The contact form opens the visitor's default email application. It does not transmit or store messages through a backend service.

### SEO & Accessibility
- Basic search-engine optimization.
- Open Graph and social-sharing metadata.
- Structured `Person` data using Schema.org.
- Language-aware page descriptions and social metadata.
- `robots.txt` and `sitemap.xml`.
- Basic accessibility improvements.
- Responsive and reduced-motion-aware interface.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Layout, themes, animations, and responsive design |
| JavaScript | Language switching and interface interactions |
| SVG | Icons and vector graphics |
| JSON-LD | Structured data for search engines |
| GitHub Pages | Static website hosting |

**No frontend framework, database, API keys, or backend server is required.**

---

## Project Structure

```text
mohamed-bengrira-portfolio-main/
│
├── index.html
├── sitemap.xml
├── robots.txt
├── .nojekyll
├── README.md
│
├── projects/
│   └── aes-rsa.html
│
└── assets/
    ├── css/
    │   └── style.css
    │
    ├── js/
    │   └── main.js
    │
    ├── images/
    │   ├── favicon.svg
    │   ├── mohamed-portrait.webp
    │   └── mohamed-original.webp
    │
    └── cv/
        └── CV_Mohamed_Bengrira_ATS.pdf
```

---

## Getting Started

This project is a static website. No package installation, compilation, or build process is required.

### Run Locally

1. Download or clone the repository.
2. Extract the project files if downloaded as an archive.
3. Open `index.html` in a modern web browser.

For a local development environment, you may also use the Live Server extension in Visual Studio Code.

---

## Deployment | GitHub Pages

To publish the website using GitHub Pages:

1. Extract the project archive.
2. Open the target GitHub repository.
3. Upload the **contents** of `mohamed-bengrira-portfolio-main/` directly into the repository root.
4. Make sure `index.html` is located at the root level.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, select **Deploy from a branch**.
7. Choose the `main` branch and the `/(root)` directory.
8. Save the settings and wait for the deployment to finish.

The website will then be available through its GitHub Pages URL.

---

## Customization Guide

The main project files can be edited as follows:

| File | Description |
|---|---|
| `index.html` | Main page structure, navigation, and SEO metadata |
| `assets/js/main.js` | Language translations and interactive functionality |
| `assets/css/style.css` | Colors, themes, layout, animations, and responsive styling |
| `projects/aes-rsa.html` | Graduation project details |
| `assets/images/mohamed-portrait.webp` | Main profile image |
| `assets/images/mohamed-original.webp` | Additional profile image |
| `assets/cv/CV_Mohamed_Bengrira_ATS.pdf` | Downloadable CV |
| `robots.txt` | Search-engine crawling instructions |
| `sitemap.xml` | Website URL discovery for search engines |

### Updating Translations

The Arabic, French, and English content is maintained in the `translations` object inside:

```text
assets/js/main.js
```

Update the corresponding translation entries when modifying the website's text.

### Updating the Design

Modify the CSS variables and component styles in:

```text
assets/css/style.css
```

### Updating SEO Information

The page metadata and structured data are maintained in:

```text
index.html
```

Remember to keep the canonical website URL and sitemap URL consistent if the hosting address changes.

---

## Important Notes & Content Accuracy

To maintain the accuracy and credibility of this portfolio:

- Verify the phone number, email address, and CV information before publishing.
- CCNA is presented as **In Preparation**, not as an earned certification.
- Language proficiency levels are displayed as provided in the project data, without converting them into unsupported percentages.
- Technical Lab entries are proposed learning and documentation tracks, not confirmed completed projects.
- The AES-RSA project page explains the general hybrid-encryption concept. Detailed implementation claims and test results should only be added after reviewing the original graduation project report.
- No additional LinkedIn or GitHub profiles, certifications, professional experience, or achievements have been introduced without verified information.
- The contact form uses `mailto:` and does not provide server-side message delivery or storage.

---

## Version 2.0 — What's New?

This release expands the original portfolio with additional content and navigation capabilities.

| Area | Enhancement |
|---|---|
| Graduation Project | Dedicated AES-RSA project page |
| Technical Lab | Three proposed practical lab tracks |
| Certifications | Certification and preparation section |
| Contact | Improved contact options and email form |
| Mobile Access | Local QR code |
| SEO | Structured Person data and updated metadata |
| Sitemap | Updated sitemap including the project page |
| Localization | Arabic, French, and English support |
| UI/UX | Improved responsive and interactive experience |

---

## Future Development

Possible future improvements include:

- Detailed technical case studies with real implementation screenshots.
- Completed lab reports and network topology diagrams.
- Verified certifications and training records.
- Additional documented academic and personal projects.
- Professional LinkedIn and GitHub profile integration.
- A dedicated project gallery with technical documentation.

These additions should be based on verified projects, actual results, and genuine supporting material.

---

## License & Usage

This repository is a personal portfolio project belonging to **Mohamed Bengrira**.

The website's content, personal information, profile images, and CV should not be reused or redistributed as another person's professional identity.

---

<p align="center">
  <strong>Mohamed Bengrira</strong><br>
  Personal & Academic Portfolio — Version 2.0<br>
  Built with HTML5, CSS3, and JavaScript.
</p>
