# Suresh Kakee — Personal Portfolio Website

A responsive static portfolio website customised for **Suresh Kakee**, Assistant Manager – Accounts (BI & Costing). It uses plain HTML, CSS and JavaScript, so it can be hosted free on GitHub Pages.

## 1. Project structure

```text
Suresh_Kakee_Portfolio/
├── index.html                 # All website content and section structure
├── css/
│   └── style.css              # Corporate-blue theme, layout and responsive rules
├── js/
│   └── main.js                # Mobile navigation, project filters and year
├── assets/
│   ├── profile-placeholder.svg# Replace with your professional photograph
│   └── favicon.svg            # Browser tab icon
└── README.md                  # Setup, editing and publishing guide
```

## 2. Relationship to the uploaded template

The supplied ZIP was a multi-file portfolio template with `index.html`, `css/`, `js/`, `images/`, `fonts/`, `lib/` and `scss/`. This customised edition follows its single-page portfolio approach (hero, about, skills, career/resume, projects and contact), but uses a smaller dependency-free implementation. The white/corporate-blue visual system and responsive layout are newly authored for this portfolio. The original third-party library bundle is not required for this edition.

## 3. Run locally on Windows

### Option A — simplest
1. Extract `Suresh_Kakee_Portfolio.zip`.
2. Open the `Suresh_Kakee_Portfolio` folder.
3. Double-click `index.html`. It opens in your browser.

### Option B — Visual Studio Code
1. Install Visual Studio Code: https://code.visualstudio.com/
2. Open the extracted folder using **File → Open Folder**.
3. Install the **Live Server** extension.
4. Right-click `index.html` → **Open with Live Server**.
5. The browser will open a local address similar to `http://127.0.0.1:5500/`.

No Node.js, npm, Python, database or backend is needed.

## 4. Files and what to edit

### `index.html` — content
Contains the navigation and all page sections:
- Home / Hero: name, designation, summary and calls to action.
- About: career summary and profile facts.
- Expertise: Accounts & R2R, Costing, BI and Automation.
- Career: current role, experience summary and B.Com education.
- Projects: six illustrative case-study cards.
- Approach: four-step working method.
- Contact: placeholders for email, LinkedIn and GitHub.

Use VS Code search (`Ctrl+F`) to find the current text and replace it. Keep the HTML tags intact.

### `css/style.css` — design
The colour variables are at the top:
- `--navy`: main corporate navy.
- `--blue`: primary blue.
- `--blue2`: accent blue.
- `--ink`: main text.
- `--muted`: secondary text.
- `--pale`: light blue background.

Edit these values to adjust the colour palette. Responsive rules are at the bottom under `@media`.

### `js/main.js` — interactions
- Opens/closes the mobile navigation.
- Closes the mobile navigation after a menu link is selected.
- Filters project cards by All, Finance, Costing and BI & Automation.
- Sets the current year in the footer.

### `assets/profile-placeholder.svg`
Replace this placeholder with your own image. Recommended:
1. Save a professional headshot as `profile.jpg` inside `assets/`.
2. In `index.html`, change `src="assets/profile-placeholder.svg"` to `src="assets/profile.jpg"`.
3. Use a clear, well-lit, professional photograph. A square image around 800 × 800 pixels is suitable.

## 5. Personal details to complete before publishing

Update the following:
- Full professional summary and preferred public designation.
- Employer history: employer, designation, dates and responsibilities.
- Earlier roles and career dates (not supplied in the project brief).
- Education details and institution/year if desired.
- Verified achievements, awards and certifications.
- Real project screenshots and outcomes, only if permitted to disclose.
- Email, LinkedIn and GitHub details in the Contact section.
- Resume PDF, if you want a download button.

The site currently avoids inventing email addresses, social URLs, earlier employers, dates, certifications or quantified achievements.

## 6. Project cards — important accuracy note

The six project cards are **capability-based case-study frameworks**. Each card expands to show the business challenge, solution approach, key deliverables, technology and expected business value:

1. Financial MIS Dashboard
2. SAP B1 Sales & Freight Reporting
3. Vendor Outstanding & Ageing
4. Product Costing & Profitability Analysis
5. Excel & Power Query Automation
6. Automated Financial Reporting Pipeline

These descriptions are not a claim that every solution is a completed public deployment or a measured achievement. Before presenting a case study as completed work, confirm your exact contribution and project status, then add only approved evidence and verified outcomes. Do not publish employer data, customer/vendor details, credentials, internal SQL, confidential reports or private financial information.

## 7. Publish free using GitHub Pages

1. Create or sign in to GitHub: https://github.com/
2. Create a **public** repository named `yourusername.github.io` (replace `yourusername` with your GitHub username).
3. Upload the contents of this project folder to the repository root. `index.html` must be at the root.
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for deployment. Your site address will be `https://yourusername.github.io/`.

Official guide: https://docs.github.com/en/pages/quickstart

For a repository with a different name, the address is normally `https://yourusername.github.io/repository-name/`. If using a project site, check relative asset paths and the Pages settings.

## 8. Pre-publication checklist

- [ ] Replace profile placeholder with your photo.
- [ ] Confirm designation and experience wording.
- [ ] Verify employer, job dates and education.
- [ ] Add real contact/social links.
- [ ] Replace illustrative project descriptions with accurate examples.
- [ ] Remove confidential data from all screenshots.
- [ ] Test every navigation link and project filter.
- [ ] Test desktop and mobile layouts.
- [ ] Add a reviewed PDF resume if required.
- [ ] Publish and open the live site on a phone.

## 9. Troubleshooting

**Styles do not load:** confirm `css/style.css` exists and the folder name is lowercase `css`.

**JavaScript does not work:** confirm `js/main.js` exists and open browser developer tools for errors.

**Image does not appear:** confirm the image filename and `src` path match exactly. GitHub Pages paths are case-sensitive.

**GitHub Pages shows 404:** confirm `index.html` is in the repository root, Pages is enabled for the correct branch/folder, and deployment has completed.

---
Prepared as a starter portfolio. Verify all personal and professional claims before making the website public.
