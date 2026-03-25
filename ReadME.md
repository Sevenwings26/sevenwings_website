# Sevenwings Ecosystem Website

A complete marketing website for Sevenwings — a company offering backend/AI solutions for businesses (Sevenwings Lab) and premium training programs for engineers (Sevenwings Academy).

## Project Structure

```
sevenwings-website/
├── index.html          # Landing Page (Control Tower)
├── lab.html            # Sevenwings Lab Page (Client Conversion)
├── academy.html        # Sevenwings Academy Page (Student Conversion)
└── README.md           # This file
```

## Pages Overview

### 1. Landing Page (`index.html`)
**Purpose:** Acts as the control tower — directs visitors to the right path based on their needs.

**Sections:**
- Hero with dual CTA: "Hire Us" → Lab | "Join a Program" → Academy
- Credibility strip (tech stack: Python, Django, FastAPI, ML)
- Split view: What We Do (Lab + Academy)
- Proof section with metrics and project screenshots
- Authority close with final CTA

### 2. Sevenwings Lab Page (`lab.html`)
**Purpose:** Client conversion page — feels like "These people solve serious problems."

**Sections:**
- Outcome-based headline
- Pain points (systems that don't scale, poor data utilization, no AI integration, slow cycles)
- Productized solutions (Backend Systems, Data & AI)
- Transparent packages with pricing anchors
- Process timeline (Discovery → Design → Development → Deployment)
- CTA: Book a Free Strategy Call

### 3. Sevenwings Academy Page (`academy.html`)
**Purpose:** Student conversion page — feels like "This will upgrade my career."

**Sections:**
- Hero headline with career transformation message
- Outcomes (build real projects, deploy systems, job-ready portfolio)
- Two program tracks with pricing:
  - Data Analytics Track (from ₦450,000)
  - AI Engineering Track (from ₦640,000)
- Why Sevenwings (differentiation)
- Fellowship hook — top students work on real client projects
- CTA: Apply Now / Join Waitlist

## Design System

All pages share a consistent design language:

| Element | Style |
|---------|-------|
| **Color Palette** | Indigo (#2563eb), Purple (#7c3aed), Gray scale for text |
| **Typography** | Inter (Google Fonts) |
| **Navbar** | Glassmorphism with backdrop blur |
| **Cards** | White background, rounded corners, subtle shadows, hover effects |
| **CTAs** | Gradient buttons (indigo → purple) with hover scaling |
| **Icons** | Font Awesome 6 |

## Technology Stack

- **HTML5** — Semantic structure
- **Tailwind CSS** — Utility-first styling (CDN)
- **Font Awesome 6** — Icons
- **JavaScript** — Mobile menu toggle, smooth scroll with navbar offset

## Key Features

- Responsive design (mobile, tablet, desktop)
- Fixed navbar with glass effect
- Smooth anchor scrolling with offset for fixed header
- Mobile hamburger menu
- Consistent branding across all pages

## Navigation Flow

```
                    ┌─────────────────┐
                    │   index.html    │
                    │  (Landing Page) │
                    └────────┬────────┘
                             │
            ┌────────────────┴────────────────┐
            ▼                                 ▼
    ┌───────────────┐                 ┌───────────────┐
    │   lab.html    │                 │  academy.html │
    │ (Companies)   │                 │ (Individuals) │
    └───────────────┘                 └───────────────┘
```

## Running Locally

1. Clone or download the repository
2. Open any `.html` file directly in a browser
3. No build step or dependencies required

## Customization Notes

- **Pricing:** Update package prices in `lab.html` and `academy.html`
- **Colors:** Modify gradient classes in Tailwind (`from-indigo-600 to-purple-600`)
- **Contact links:** Replace `#` in CTA buttons with actual form/calendar links
- **Metrics/Proof:** Update numbers and project screenshots with real data

## Future Enhancements

- Add form handling for CTA submissions
- Implement actual calendar integration for strategy calls
- Add blog/resources section
- Create case studies page
- Student/alumni testimonials carousel

---

**Sevenwings** — One path for clients, one path for engineers.
