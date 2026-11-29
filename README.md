# Nexus Computing Society — University Tech Portal

A 15-page responsive university computing society portal built for **Software Engineering (Section SE-D, Group 09)**, allowing students to browse technical societies, join wings, register for hackathons and workshops, track membership status, and stay updated with campus announcements.

- **Section & Group:** SE-D — Group 09
- **Theme:** University Society Portal (Browse societies, join one, follow events and announcements)
- **Live Website:** [https://zaidazam1.github.io/SE-D_Group09_Nexus-Computing-Society/]

- **GitHub Repository:** [https://github.com/ZaidAzam1/SE-D_Group09_Nexus-Computing-Society] 

- **User Feedback Google Form:** [https://docs.google.com/forms/d/e/1FAIpQLSei780yih1Hv6HQsMrc6c1LWftXtXP930MnjO6W5TpBJGTIrA/viewform]

- **Prototype & Feedback Report:** [`docs/Prototype_and_Feedback_Report.pdf`]

---

## Team Members & Page Allocation

| Member Name | Roll Number | Pages Built (3 per member) | Key Features & Deliverables |
| :--- | :--- | :--- | :--- |
| **Muhammad Zaid Azam** (Lead) | `26I-3198` | `pages/join-society.html`, `pages/membership-status.html`, `pages/my-societies.html` | Join a Society workflow, live membership status tracking, joined societies dashboard, GitHub Pages deployment |
| **Hassan Ali** | `26I-3298` | `index.html`, `pages/directory.html`, `pages/society-details.html` | Home hero & live event countdown, society directory cards, dynamic society wing details |
| **Ayesha Khan** | `26I-3165` | `pages/events.html`, `pages/event-details.html`, `pages/event-registration.html` | Events listing & filtering, event schedules/details, individual & team event registration with pass generation |
| **Ayesha Ajaz Ahmad** | `26I-3174` | `pages/login.html`, `pages/dashboard.html`, `pages/profile.html` | Student portal login & account creation, demo login, member dashboard, editable student profile |
| **Eman Fatima** | `26I-3277` | `pages/announcements.html`, `pages/gallery.html`, `pages/contact.html` | Campus announcements feed, interactive event gallery, validated Contact & Support form |

---

## Feature Matrix

| Feature | Category | Page(s) | Built By |
| :--- | :--- | :--- | :--- |
| Live Hackathon Countdown & Hero Overview | Data & Display | `index.html` | Hassan Ali |
| Society Directory & Wing Details | Data & Display / Interaction | `pages/directory.html`, `pages/society-details.html` | Hassan Ali |
| Events Listing, Filtering & Schedule Details | Data & Display / Interaction | `pages/events.html`, `pages/event-details.html` | Ayesha Khan |
| Event & Team Registration Form | Forms & Input / Validation | `pages/event-registration.html` | Ayesha Khan |
| Student Authentication & Demo Login | State & Memory / Forms | `pages/login.html`, `pages/dashboard.html` | Ayesha Ajaz Ahmad |
| Editable Student Profile & Skills | State & Memory / Interaction | `pages/profile.html` | Ayesha Ajaz Ahmad |
| Join a Society & Duplicate Check | Logic & Calculation / State | `pages/join-society.html` | Muhammad Zaid Azam |
| Membership Status & My Societies Tracker | State & Memory / Data | `pages/membership-status.html`, `pages/my-societies.html` | Muhammad Zaid Azam |
| Announcements, Gallery & Contact Form | Data & Display / Forms | `pages/announcements.html`, `pages/gallery.html`, `pages/contact.html` | Eman Fatima |

---

## Repository Structure

```text
SE-D_Group09_Nexus-Computing-Society/
├── index.html
├── README.md
├── css/
├── js/
├── images/
├── pages/
│   ├── announcements.html
│   ├── contact.html
│   ├── dashboard.html
│   ├── directory.html
│   ├── event-details.html
│   ├── event-registration.html
│   ├── events.html
│   ├── gallery.html
│   ├── join-society.html
│   ├── login.html
│   ├── membership-status.html
│   ├── my-societies.html
│   ├── profile.html
│   └── society-details.html
└── docs/
    ├── Prototype_and_Feedback_Report.pdf
    └── ai-logs/
        ├── 26i3198/
        ├── 26i3298/
        ├── 26i3165/
        ├── 26i3174/
        └── 26i3277/# SE-D_Group09_Nexus-Computing-Society