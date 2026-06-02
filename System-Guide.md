---
title: System Manual
---
**Treasure Time** is a web application designed to help Drexel students compare and choose dining and housing plans based on their budget and lifestyle preferences. The site combines informational pages, a recommendation calculator, and a feedback form into one platform.

### Main Features

* Housing information and dorm guides
* Dining plan and location information
* Budget-based recommendation calculator
* User feedback survey system

**Live Site:** https://ci-102-project.kesug.com/?i=1\
**Repository:** Drexel CCI GitLab (`main` = production branch)

---

# Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | HTML5 |
| Styling | CSS3 (`web.css`) |
| Frontend Logic | Vanilla JavaScript (`web.js`) |
| Backend | PHP |
| Data Storage | Flat text file + browser localStorage |
| Hosting | Kesug |
| Version Control | GitLab |

---

# Project Structure

The project uses a **simple flat-file structure** with no framework or build system.

`/├── index.html          # Landing page├── dining.html         # Dining information├── housing.html        # Housing information├── calculator.html     # User input form├── results.html        # Recommendation results├── survey.html         # Feedback form├── web.css             # Global styles├── web.js              # Calculator logic├── feedback_form.txt   # Survey response storage│├── Images/             # Site images/assets├── Dining pages/       # Individual dining pages└── Housing pages/      # Individual dorm pages`

---

# Core Features

## 1. Dining Information

The dining section provides:

* Overview of Drexel dining plans
* Clickable dining location cards
* Individual location pages
* Embedded maps and menu information for locations

---

## 2. Housing Information

The housing section includes:

* On-campus housing overview
* Housing styles and options
* Detailed dormitory guide
* Individual residence hall pages with additional details

---

## 3. Recommendation Calculator

The calculator is the main interactive feature of the site.

Users provide:

* Total term budget
* Weekly spending allowance
* Cooking frequency
* Other expenses (books, travel, etc.)

After submission:

1. User inputs are processed in `web.js`
2. Recommendations are generated
3. Results are stored in `localStorage`
4. User is redirected to `results.html`

---

## 4. Survey System

The feedback page allows users to submit comments about:

* Housing
* Dining
* Website usability
* General experience

Submissions are written to `feedback_form.txt` using PHP.

---

# Calculator Logic

The recommendation engine runs entirely in **client-side JavaScript** (`web.js`).

## Inputs

The calculator reads four values:

`totalBudgetweeklyAllowancecookingFrequencyotherExpenses`

## Budget Calculation

The calculator estimates available housing/dining money:

`weeksPerTerm = 10spendingMoney = weeklyAllowance * weeksPerTermmoneyLeft =  totalBudget -  otherExpenses -  spendingMoney`

If the remaining budget is zero or negative, calculation stops and an error is shown.

---

## Recommendation Logic

Recommendations are generated in three stages:

### Step 1 — Affordable Housing Filter

Only dorms within the user's remaining budget are considered.

### Step 2 — Cooking Preference Matching

Users who cook frequently (`10+ meals/week`) are prioritized toward **suite-style housing** because of kitchenette access.

If no suite option fits the budget, the calculator falls back to other affordable housing.

### Step 3 — Scoring & Ranking

Valid housing + dining combinations are scored based on:

* Cooking behavior vs dining plan type
* Budget efficiency
* Remaining budget usage

The highest-ranked combinations are returned to the user (up to 3 recommendations).

---

# Data Storage

## Survey Responses

Survey submissions are stored server-side in:

`feedback_form.txt`

Responses are appended sequentially.

No database is used.

---

## Calculator Results

Calculator outputs are stored temporarily in browser storage:

`localStorage["calculatorResult"]`

No calculator data is sent to the server.

---

## Static Assets

Images and media files are stored inside:

`Images/`

---

# Local Setup & Development

## Prerequisites

Install:

* PHP
* Git
* VS Code (recommended)

---

## Clone Repository

`git clone https://gitlab.cci.drexel.edu/cid/2526/ws1023/64/ge4/ci-102-project.git`

---

## Run Locally

Use PHP's built-in development server:

`php -S localhost:8000`

Then open:

`http://localhost:8000`

---

# Testing & Contribution Workflow

## Testing

The project currently uses **manual testing only**.

Recommended tools:

* Chrome DevTools
* Local PHP server testing

Before committing:

* Test all modified functionality
* Use clear commit messages
* Keep commits focused on a single change/function when possible.

---

## Contributing

Basic workflow:

`Clone → Develop → Test → Commit → Push`

Deployment is handled by the maintainer on a **monthly release schedule**, so merged changes may not appear immediately.

---

# Known Limitations

Current project limitations include:

* No authentication/login system
* Flat-file storage instead of a database
* Client-side calculator logic
* Minimal input validation
* Dependence on browser `localStorage`
* Hardcoded housing and dining datasets
* Monthly deployment cycle delays updates

---

# Maintenance Guide

## Updating Housing or Dining Data

Housing and dining plans are hardcoded inside:

`web.js`

Update the relevant arrays and redeploy the application.

---

## Viewing Survey Responses

Survey data can be viewed directly in:

`feedback_form.txt`

There is currently no admin dashboard.

---

## Deployment Notes

Production deployments occur **once per month**.

Urgent fixes require contacting the project maintainer for an out-of-cycle deployment request.

---

## Repository Access

Repository access requires a **Drexel CCI account**.

External collaborators must request access through Drexel support.