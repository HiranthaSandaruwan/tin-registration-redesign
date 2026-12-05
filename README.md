# Get Your TIN: Redesigning TIN Registration in Sri Lanka

An evidence led UX case study and working prototype that redesigns how Sri Lankans register for a Taxpayer Identification Number (TIN) on the Inland Revenue Department website, ird.gov.lk.

**[Try the live demo](https://hiranthasandaruwan.github.io/tin-registration-redesign/)** · **[Figma design file](https://www.figma.com/design/JN0VK1Pq1swLLNbr7OgkCd)** · **[Figma clickable prototype](https://www.figma.com/proto/JN0VK1Pq1swLLNbr7OgkCd?node-id=32-46&starting-point-node-id=32-46&scaling=scale-down-width)** · **[Walkthrough of the current site (video)](docs/media/current_site_walkthrough.mp4)**

![Redesigned home page](docs/screenshots/01_home.png)

> **Student concept.** This is an academic project for IS 2211 UI/UX Design at the University of Colombo School of Computing. It is not affiliated with or endorsed by the Inland Revenue Department. The demo runs entirely in your browser, sends no data anywhere, and uses test data only. Please do not enter real personal details.

---

## The problem

Every Sri Lankan resident aged 18 or over must now register for a TIN, and a TIN certificate is becoming a requirement for everyday services such as opening a bank account. Yet the online service is:

- **Hard to find.** There is no TIN link on the home page. Registration sits three levels deep under e-Services.
- **Hard to understand.** Users choose from 20 official registration types, solve a CAPTCHA, and face one long form with names and addresses in three languages.
- **Silent after you apply.** Applicants get an acknowledgement number and no way to track their application.
- **Unreliable for existing users.** The only online TIN lookup showed "temporarily unavailable" throughout our checks.

## Research

| Method | Scale |
|---|---|
| Online survey | 61 responses |
| Site walkthroughs | 5, on phone and desktop, in Sinhala, Tamil and English |
| Heuristic reviews | 5, using Nielsen's 10 heuristics |
| Public review points | 157, from social media and news, grouped with an affinity map |
| Competitor benchmarks | 3, India e-PAN, Malaysia LHDN and GOV.UK |

Key findings: 35% found it hard to even start, 35% did not know what stage their application was at, and 26% reported technical problems. 85% of respondents were aged 18 to 25, which shaped our primary persona: Nimali, a 21 year old first time applicant who needs a TIN to open a bank account.

## The solution

A task based redesign that keeps the official IRD names and rules while making the journey clear:

- **Find it.** A task based home page with popular tasks and services grouped by need. TIN services are one click away.
- **Understand it.** A one screen introduction explaining who must register, plus a checklist of what to prepare before starting.
- **Complete it.** Five short guided steps with progress, plain language next to official terms, and inline validation with an error summary.
- **Follow it.** A three stage status tracker, notifications, and a My IRD account with a downloadable TIN certificate.
- **New services.** Find my TIN by NIC and SMS code, Get a PIN, and Check application status.

Design decisions were grounded in Nielsen's heuristics and UX laws such as Hick's law, Jakob's law and the aesthetic usability effect, and built to WCAG 2.1 AA: contrast checked colours, 48 px targets, errors shown with an icon and text rather than colour alone, and a visible keyboard focus.

## Results

Moderated think aloud usability tests with 5 participants:

| Task | Success | Average time |
|---|---|---|
| Register for a TIN | 5 of 5 | 115 s |
| Find an existing TIN | 5 of 5 | 52 s |
| Fix form errors | 5 of 5 | 19 s |
| Check application status | 5 of 5 | 22 s |
| Get the TIN certificate | 4 of 5 | 91 s |

**System Usability Scale: 84 out of 100.** On the current website, only 2 of 5 participants could even find where to start registration, with an average ease rating of 1.7 out of 7. On the redesign, all 5 completed the whole registration.

## Screenshots

| | |
|---|---|
| ![TIN services](docs/screenshots/02_tin_services.png) TIN services hub | ![Registration introduction](docs/screenshots/03_registration_intro.png) Introduction and checklist |
| ![Registration type](docs/screenshots/04_registration_type.png) Choose a registration type | ![Step 1](docs/screenshots/05_step1_identity.png) Step 1 of 5, personal information |
| ![Error handling](docs/screenshots/06_error_handling.png) Error summary and field errors | ![Review](docs/screenshots/07_review.png) Review before submitting |
| ![Submitted](docs/screenshots/08_submitted.png) Acknowledgement and next steps | ![Status](docs/screenshots/09_status.png) Three stage status tracker |
| ![Find my TIN](docs/screenshots/10_find_my_tin.png) Find my TIN | ![My account](docs/screenshots/11_my_account.png) My IRD account and certificate |

### Figma prototype

All 40 desktop screens, linked into 13 flows, built on a design system with colour variables and reusable components.

![Figma prototype flows](docs/screenshots/figma_prototype_flows.png)

## Try it yourself

Open the **[live demo](https://hiranthasandaruwan.github.io/tin-registration-redesign/)**. Form fields are already filled with test data, so you can click straight through. If you need it:

| Flow | Test data |
|---|---|
| Register for a TIN | Choose INDIVIDUAL LOCAL. Fields are prefilled |
| Find my TIN | NIC 199512345678, mobile 0771234567, SMS code 123456 |
| Check application status | Acknowledgement number 26112900123 with NIC 200567812345 |
| Sign in | TIN 123456789 and any PIN |

To run it locally, clone the repository and serve the folder:

```bash
git clone https://github.com/HiranthaSandaruwan/tin-registration-redesign.git
cd tin-registration-redesign
python -m http.server 8000
```

Then open http://localhost:8000.

## How the demo is built

- A single `index.html` file with plain HTML, CSS and JavaScript, no framework and no build step.
- A small hash router renders each screen, and `sessionStorage` keeps the user's answers within a tab.
- Client side validation for NIC, date of birth, mobile number, email, postal code and PDF uploads.
- Options outside the project scope, such as company registration, are shown for context but cannot be selected.

## Scope

**In scope:** the home page and service structure, registration as a Sri Lankan individual, Find my TIN, status checking, Get a PIN, sign in and the My IRD account, desktop web in English with a language switch.

**Out of scope:** other IRD services such as tax returns and payments, company and other registration types, processing inside the IRD, a phone layout and full Sinhala and Tamil content.

## Future work

- A larger survey across more age groups, since most of our 61 respondents were aged 18 to 25, plus deeper research such as interviews with first time and older applicants.
- A responsive phone layout, since the current registration form is cut off on mobile.
- Full Sinhala and Tamil content, written and reviewed by native speakers.
- Integration with IRD systems for status tracking, PIN requests and the My IRD account.
- Prefilling name and address from the NIC through the Department for Registration of Persons.
- Card sorting to validate service groups, and testing with older, rural and screen reader users.

## Credits

Group project for IS 2211 UI/UX Design, University of Colombo School of Computing, 2026. Repository maintained by S.A.H.S. Lakshan (Hirantha Sandaruwan).

Map data in the footer © OpenStreetMap contributors. The Lotus Tower photo was supplied by the team.
