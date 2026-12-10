# Crew360 — Website Design Brief (For Enterprise & Schedule a Demo)

> **Purpose:** Handoff brief and interactive visual reference for **Chris** following yesterday's meeting.  
> **Companion Previews:** Open [`for-enterprise.html`](./for-enterprise.html) and [`schedule-a-demo.html`](./schedule-a-demo.html) in any browser to inspect the interactive layout, responsive behaviour, and component hierarchy.

---

## 1. Business Objective & Funnel

The two new pages position Crew360 not only as a wellbeing platform for individual seafarers, but as an **enterprise wellbeing solution** for shipping companies, fleet operators, and crew management companies:

```
Crew360 Website  ──▶  For Enterprise  ──▶  Schedule a Demo  ──▶  Sales Meeting  ──▶  Enterprise Customer  ──▶  Seafarers
(Discovery)           (Business value)     (Qualified lead)     (Demo & commercial)  (Purchases licences)     (Premium access)
```

This aligns with Crew360's **B2B2C model**: the company pays, the seafarer benefits, and Crew360 manages the digital infrastructure.

---

## 2. Website Navigation

Integrate both pages into the top-level website navigation:

`Crew360` · `Home` · `About Us` · `For Seafarers` · **`For Enterprise`** · `Contact` · **`Schedule a Demo`** *(Primary CTA button)*

---

## 3. Brand Tokens & Visual Direction

Match the existing Crew360 Enterprise & Mobile design language (`crew360-enterprise/src/index.css`):

| Token | Value | Usage |
|---|---|---|
| Navy | `#0b1f3a` | Hero backgrounds, primary dark text, footer |
| Navy Mid | `#1c3a63` | Secondary dark surfaces, gradient stops |
| Primary Blue | `#3080ea` | Primary CTAs, active nav states, accents |
| Primary Hover | `#1d66c5` | Button hover states |
| Primary Light | `#cee3ff` | Soft badges, highlight pills |
| Surface | `#ffffff` | Cards, form containers |
| Neutral 50 | `#f5f7fa` | Alternating section backgrounds |
| Display Font | `Manrope` (600–800) | Headings (`h1`, `h2`, `.font-display`) |
| Body Font | `Poppins` (400–600) | Body copy, labels, form controls |

**Visual rules:**
- Use **authentic maritime workforce photography** rather than generic corporate or healthcare stock imagery.
- Appeal to shipping executives, HR managers, crewing managers, and fleet managers.
- Ensure both pages are **fully responsive** (desktop two-column / multi-card grids stacking cleanly on mobile).
- **Do not publish fixed enterprise pricing** — direct prospects to contact Crew360 for tailored quotations.
- **Do not use fabricated testimonials, customer logos, or performance statistics.**

> [!NOTE]
> **Illustrative vs. Confirmed Content**  
> The proposed 30-minute demo framing, form fields, page headlines, and navigation structure are suggested defaults rather than final locked decisions. Sample dashboard figures (`12` vessels, `240` seafarers, etc.) are illustrative — replace with final product screenshots and brand assets, and clearly label any features still under development before launch.

---

## 4. Page 1: For Enterprise

**Objective:** Help maritime organisations understand how Crew360 supports their crew, manages workforce wellbeing, and delivers premium wellbeing benefits across their fleets.

### Section 1 — Hero
- **Visual direction:** Authentic maritime workforce photography (or dark maritime gradient overlay on vessel/crew imagery).
- **Headline:** **Empower Your Crew. Strengthen Your Fleet.**
- **Body:** Give your seafarers access to professional wellbeing support, mental health resources and digital tools designed for life at sea, all through one enterprise platform.
- **CTAs:** `Schedule a Demo` (primary -> Schedule a Demo page) · `Explore Solutions` (secondary -> scrolls to Enterprise Dashboard / Solutions)

### Section 2 — Who We Serve
Communicate that Crew360 Enterprise is designed for:
- Shipping companies
- Crew management companies
- Ship and fleet managers
- Offshore companies

### Section 3 — Why Crew360 for Your Organisation?
Six illustrated cards with simple icons and short descriptions:
1. **Crew wellbeing** — Support the mental and emotional wellbeing of seafarers.
2. **Fleet management** — Manage crew wellbeing subscriptions across multiple vessels.
3. **Professional support** — Connect seafarers with qualified wellbeing professionals.
4. **Wellbeing insights** — Understand anonymised workforce wellbeing trends.
5. **Crew retention** — Build a workplace culture that prioritises people.
6. **Designed for life at sea** — Wellbeing resources designed with limited connectivity in mind.

### Section 4 — Enterprise Dashboard & Mobile App Preview
Show a visual representation of the **Crew360 Enterprise** dashboard alongside the **Seafarer Mobile App**.

- **Illustrative sample data** *(replace with real product screenshots/assets)*:
  - Total vessels: `12`
  - Enrolled seafarers: `240`
  - Active premium licences: `218`
  - Contracts expiring soon: `22`
  - Fleet overview:
    - `MV Ocean Star`: `24 / 25 licences`
    - `MV Atlantic Grace`: `20 / 24 licences`
    - `MV Horizon`: `28 / 30 licences`
  - Platform engagement (Active users): `Jul: 62` · `Aug: 95` · `Sep: 88` · `Oct: 142` · `Nov: 186` · `Dec: 210`
- **Accompanying feature highlights:**
  - Centralised fleet and vessel management
  - Seafarer onboarding and management
  - Premium licence allocation
  - Employment contract countdown and automatic licence expiration
  - Anonymised wellbeing and engagement analytics
  - Enterprise subscription management

### Section 5 — How It Works
- **01 — Register your organisation:** Create your Crew360 enterprise account.
- **02 — Set up your fleet:** Add vessels and assign seafarers.
- **03 — Activate premium licences:** Give your seafarers access to premium features for their contract duration.
- **04 — Empower your crew:** Seafarers access their benefits through the Crew360 mobile app.
- **05 — Measure impact:** Monitor aggregate engagement and wellbeing trends.

### Section 6 — Privacy & Confidentiality
- **Headline:** **Their wellbeing. Their privacy. Your peace of mind.**
- **Key message:** Reassure both companies and seafarers that personal therapy conversations, private journals, and individual mental health information are **never accessible to employers**. Organisations only receive appropriate administrative information and anonymised, aggregated insights.

### Section 7 — Recognition & Trust
Feature verified credibility markers only (no fabricated logos or quotes):
- **Maritime Rising Star Award**
- **NIMASA NBEAP Accelerator Program**

### Section 8 — Frequently Asked Questions
Accordion / expandable FAQ covering:
1. How does enterprise licensing work?
2. Can we manage multiple vessels?
3. What happens when a seafarer's contract expires?
4. Can existing Crew360 users receive company-sponsored premium access?
5. Can employers access private wellbeing information?
6. How does Crew360 work with limited internet connectivity?
7. How much does an enterprise subscription cost? *(Directs to tailored quotation via Schedule a Demo)*

### Section 9 — Final Call to Action
- **Headline:** **A healthier crew. A stronger maritime workforce.**
- **Body:** Discover how Crew360 can support your organisation and the people who keep your fleet moving.
- **CTA:** `Schedule a Demo`

---

## 5. Page 2: Schedule a Demo

**Objective:** Generate qualified B2B sales leads and encourage maritime decision-makers to book a meeting with the Crew360 team. Keep the layout clean, focused, and distraction-free.

### Layout
- **Desktop:** Two columns (value proposition & agenda on the left; intake form on the right).
- **Mobile:** Vertical stack (left column above form, or compact header + form).

### Left Column — Value Proposition & Agenda
- **Headline:** **Let's build a healthier maritime workforce together.**
- **Subtext:** Discover how Crew360 can support your seafarers and simplify wellbeing management across your fleet.
- **What to expect from your demo:**
  - A personalised walkthrough of Crew360 Enterprise
  - An introduction to the seafarer mobile app
  - Enterprise licensing and fleet management
  - A discussion about your organisation's needs
  - Pricing and onboarding options
- **Badge:** `Approximately 30 minutes · Free consultation`

### Right Column — Request Your Personalised Demo
Form fields:
1. `First name *` (placeholder: `First name`)
2. `Last name *` (placeholder: `Last name`)
3. `Work email *` (placeholder: `you@company.com`)
4. `Company name *` (placeholder: `Organisation name`)
5. `Job title *` (placeholder: `e.g. Fleet Manager`)
6. `Organisation type` (select: Shipping company, Crew management company, Ship / fleet manager, Offshore company, Other)
7. `Number of vessels` (select: `1–5`, `6–20`, `21–50`, `50+`)
8. `Number of seafarers` (select: `1–50`, `51–250`, `251–1,000`, `1,000+`)
9. `How can Crew360 support your organisation?` (textarea, placeholder: `Tell us a little about your needs...`)
10. Consent checkbox: `I agree to be contacted by Crew360 regarding my demo request.`
11. Submit button: `Request a Demo`
12. Privacy note: `Your information will be handled in accordance with our Privacy Policy.`

### Post-Submission Flow
1. **Confirmation View:** Transition to a thank-you confirmation state acknowledging the request.
2. **Optional Calendar Slot Picker:** Allow the prospect to optionally pick an available 30-minute meeting slot directly (e.g., Calendly / Cal.com embed).
3. **Notifications (Backend):** Send an internal email notification with the prospect's details to the Crew360 team, and an automated confirmation email to the prospect.
