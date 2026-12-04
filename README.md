<div align="center">

# Niranjan Shinde — Portfolio

**Data Analyst · Data Scientist · ML Engineer** — Pune, India

[![Live site](https://img.shields.io/badge/Live-niranjan--shinde--portfolio.vercel.app-101014?style=for-the-badge&logo=vercel&logoColor=white)](https://niranjan-shinde-portfolio.vercel.app)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-niranjan--shinde7-2D81FF?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/niranjan-shinde7)
[![GitHub](https://img.shields.io/badge/GitHub-iamniranjan7-101014?style=flat-square&logo=github&logoColor=white)](https://github.com/iamniranjan7)
[![Kaggle](https://img.shields.io/badge/Kaggle-niranjan0705-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/niranjan0705)
[![Email](https://img.shields.io/badge/Email-niranjanshinde0599%40gmail.com-E8204F?style=flat-square&logo=gmail&logoColor=white)](mailto:niranjanshinde0599@gmail.com)

<img src="Screenshots/home.png" alt="Portfolio home page" width="100%"/>

</div>

## About

This is my personal portfolio: a single-page site that shows my data science and machine learning projects, skills, certifications and live GitHub activity.

It is built with plain HTML, CSS and JavaScript, with no framework and no build step, and it is deployed on Vercel. The design takes its cues from the editorial, open-source-product style of [ArtCraft](https://getartcraft.com/): paper-and-ink colours, thin grid lines, numbered sections, and a separate accent colour for each section.

## Features

- **Notebook-style hero.** A Jupyter-like window showing the house price model pipeline and its R² 0.91+ result.
- **Live GitHub activity.** Recent pushes, repository counts, languages and recently updated repos, fetched from the GitHub API in the browser. If the API can't be reached, the page shows a fallback message instead.
- **Filterable projects.** Project cards can be filtered by machine learning, data analysis, healthcare and finance.
- **Certificates.** Each certificate links straight to its PDF in [`Certifications/`](Certifications).
- **Light and dark mode.** The site follows the system setting by default, and a toggle in the navigation remembers your choice.
- **Responsive layout.** Works from wide desktop screens down to phones, with a collapsible mobile menu.
- **Accessible motion.** Scroll animations are turned off for anyone who has "reduce motion" enabled.

## Screenshots

| Light | Dark |
| :---: | :---: |
| <img src="Screenshots/home.png" alt="Home, light mode"/> | <img src="Screenshots/home-dark.png" alt="Home, dark mode"/> |

<details>
<summary><b>Section by section</b></summary>

#### Skills
<img src="Screenshots/skills.png" alt="Skills section" width="100%"/>

#### Projects
<img src="Screenshots/projects.png" alt="Projects section" width="100%"/>

#### Credentials
<img src="Screenshots/credentials.png" alt="Credentials section" width="100%"/>

#### Live GitHub activity
<img src="Screenshots/activity.png" alt="GitHub activity section" width="100%"/>

#### Journey
<img src="Screenshots/journey.png" alt="Journey section" width="100%"/>

#### Contact
<img src="Screenshots/contact.png" alt="Contact section" width="100%"/>

#### Mobile
<img src="Screenshots/mobile.png" alt="Mobile view" width="320"/>

</details>

## Featured projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [House Price Prediction](https://github.com/iamniranjan7/house-price-prediction-advanced-ml) | Advanced regression on the Ames Housing dataset (79 features), reaching **R² 0.91+** with tuned gradient boosting | Python, XGBoost, Scikit-Learn, GridSearchCV |
| [Student Performance & Salary Analysis](https://github.com/iamniranjan7/student-performance-salary-analysis) | EDA linking academic performance and demographics to career and salary outcomes | Python, Pandas, Seaborn, Matplotlib |
| [Home Loan Default Prediction](https://github.com/iamniranjan7/Home-Loan-Default-Prediction) | Binary classifier for borrower default risk, handling class imbalance with SMOTE | Python, Scikit-Learn, Random Forest, Logistic Regression |
| Skin Disease Classification | Multi-class classifier for 6 skin diseases from 34 clinical features, comparing 8 models | Python, Scikit-Learn, Random Forest, XGBoost |

## Built with

| | |
| :--- | :--- |
| **Markup and styling** | HTML5, CSS (custom properties, grid, `color-mix`) |
| **Scripting** | Vanilla JavaScript, GitHub REST API |
| **Fonts** | [Archivo](https://fonts.google.com/specimen/Archivo), [Geist Mono](https://fonts.google.com/specimen/Geist+Mono) and [Inter](https://fonts.google.com/specimen/Inter) from Google Fonts |
| **Hosting** | [Vercel](https://vercel.com), which deploys automatically from `main` |

## Project structure

```
Niranjan-Shinde-Portfolio/
├── index.html          # The whole site: markup, styles and scripts
├── Certifications/     # Certificate PDFs linked from the Credentials section
├── Screenshots/        # Images used in this README
└── README.md
```

## Run it locally

You don't need to install anything. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/iamniranjan7/Niranjan-Shinde-Portfolio.git
cd Niranjan-Shinde-Portfolio
open index.html        # macOS. On Windows use: start index.html
```

To serve it over HTTP instead, run `python -m http.server 8000` and visit `http://localhost:8000`.

## Deployment

The site is deployed on Vercel as a static site, with no build command and no output directory to set.

- Every push to `main` updates the [live site](https://niranjan-shinde-portfolio.vercel.app).
- Every pull request gets its own preview link from Vercel, so changes can be checked before they go live.

## Customising

If you'd like to use this as a starting point for your own portfolio:

- **GitHub feed:** change `GH_USER` near the top of the `<script>` in `index.html` to your username.
- **Colours:** the base colours are the CSS variables in `:root` (light) and `[data-theme="dark"]` (dark). Each section picks its accent with a class such as `k-blue`, `k-purple` or `k-green`. Swap the class to recolour a section.
- **Content:** every section is a `<section id="…">` in `index.html`. Edit the text directly.

Please replace my personal details, projects and certificates with your own.

## Contact

I'm open to Data Analyst, Data Scientist and ML Engineer roles, as well as freelance projects and collaborations.

- **Email:** [niranjanshinde0599@gmail.com](mailto:niranjanshinde0599@gmail.com)
- **LinkedIn:** [in/niranjan-shinde7](https://linkedin.com/in/niranjan-shinde7)
- **Kaggle:** [niranjan0705](https://www.kaggle.com/niranjan0705)

---

<div align="center">
<sub>© Niranjan Shinde · Design inspired by <a href="https://getartcraft.com/">ArtCraft</a></sub>
</div>
