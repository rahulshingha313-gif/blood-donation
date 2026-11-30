<div align="center">

# BloodNet Bangladesh

### Every Drop. Connected.

A nationwide blood donation and hospital blood-stock platform that connects **recipients**, **voluntary donors** and **hospital blood banks** in one location-aware network.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Website-B8173A?style=for-the-badge)](https://bejewelled-daffodil-62c3aa.netlify.app/)

![Status](https://img.shields.io/badge/Status-Segment%201%20Prototype-560B1F?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Hosted on Netlify](https://img.shields.io/badge/Hosted%20on-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

</div>

---

**Live website:** [https://bejewelled-daffodil-62c3aa.netlify.app/](https://bejewelled-daffodil-62c3aa.netlify.app/)

> **Disclaimer:** All donor, hospital and blood-request data in this prototype is **fictional sample data**. Nothing here represents a real person, hospital, stock level or request.

## Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Pages](#pages)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Planned Database](#planned-database-segment-2)
- [Privacy](#privacy)
- [Roadmap](#roadmap)
- [Team](#team)

## About the Project

In an emergency, finding blood in Bangladesh often means scattered Facebook posts, endless phone calls and personal contacts. **BloodNet** replaces that with a single place where anyone can:

- Find donors down to their **own local area**
- See who is **actually available** right now
- Check **hospital blood stock** along with how recent the record is
- Post and track **emergency requests**

## Features

| Feature | Description |
|---|---|
| **Location-aware search** | District, Upazila and Local Area cascading filters |
| **Blood-group matching** | Quick selection for A+, A-, B+, B-, O+, O-, AB+, AB- |
| **Smart availability** | Calculated from the last donation date plus a 3-month cooldown |
| **Hospital blood banks** | Units per group with IN STOCK / LOW / OUT status and last-verified date |
| **Emergency portal** | Post requests, sorted by Critical, Urgent, then Planned |
| **Donor registration** | Validated form with a live cooldown preview |
| **Privacy-first contacts** | Contact details are masked until an explicit action |
| **Fully responsive** | Works from phone to desktop, with keyboard and screen-reader support |

## Pages

| Route | Page |
|---|---|
| `#/home` | Search console, live requests, how it works |
| `#/donors` | Area-wise donor directory with filters |
| `#/donor/<id>` | Donor profile modal |
| `#/hospitals` | Hospital blood-stock directory |
| `#/emergency` | Emergency request form and active board |
| `#/register` | Donor registration |
| `#/contact` | Help Center |

## Getting Started

No build step and no dependencies.

**Option 1: Use the live site**

Open [https://bejewelled-daffodil-62c3aa.netlify.app/](https://bejewelled-daffodil-62c3aa.netlify.app/)

**Option 2: Open locally**

```
Open index.html in your browser
```

**Option 3: Local server**

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`

**Option 4: Clone from GitHub**

```bash
git clone https://github.com/<your-username>/bloodnet-bangladesh.git
cd bloodnet-bangladesh
```

## Project Structure

```
bloodnet-bangladesh/
├── index.html      # markup for all pages and the SVG icon sprite
├── bloodnet.css    # design tokens and component styles
├── data.js         # prototype dataset (shaped like future DB tables)
├── app.js          # router, filters, validation, modals, rendering
└── README.md
```

## How It Works

**Derived, never stored.** Only raw facts (a date, a unit count) are kept, so a future backend can plug in without changing the UI.

| Rule | Logic |
|---|---|
| **Donor availability** | `last donation + 3 months <= today` means Available |
| **Stock status** | `0` is OUT, `1-3` is LOW, `4+` is IN STOCK |

> The three-month cooldown is **proposed project logic, not medical clearance**. Final donor eligibility must be confirmed by qualified healthcare professionals.

**Prototype clock:** `BloodNet.meta.today` is pinned to `2026-08-28` so all sample dates stay consistent. Change that one value in `data.js` to move the whole prototype.

## Planned Database (Segment 2)

| Prototype collection | Future tables |
|---|---|
| `locations` | districts, upazilas, areas |
| `donors` | users, donor_profiles, donation_history |
| `hospitals` | hospitals, blood_stock |
| `requests` | emergency_requests, request_history |

**Planned stack:** MySQL or MongoDB with an API layer.

## Privacy

Contact details are masked in the directory and released only from a donor profile after an explicit action. In a live system, this release would depend on sign-in and the donor's own consent settings, and would be logged.

## Roadmap

- [x] **Segment 1:** proposal, interface design and user flow
- [x] Live deployment on Netlify
- [ ] **Segment 2:** backend, database and authentication
- [ ] Real-time hospital stock updates
- [ ] SMS and notification alerts to matching donors
- [ ] Bangla language support

## Team

**Group 6 | Internet Programming**
**Instructor:** Avishek Chowdhury

| Member |
|---|
| Ummay Salma |
| Muhchiou Sadia |
| Maska Jannat Anjila |

---

<div align="center">

**Every Drop. Connected.**

</div>
