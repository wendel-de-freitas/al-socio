# Al Socio

**Home services in Miami run on WhatsApp and word of mouth. Al Socio gives them structure.**

Al Socio is a bilingual (EN/ES) two-sided marketplace for home services in Miami: verified, licensed pros with upfront prices, booking in three taps, live job tracking and a neighbourhood community. This repo has interactive prototypes of both sides of the marketplace.

**[Open the customer app](https://www.wendelfreitas.com/al-socio/app/)** · **[Open the ops command centre](https://www.wendelfreitas.com/al-socio/ops/)** · **[Read the case study](https://www.wendelfreitas.com/cases/al-socio)**

![Al Socio](docs/cover.jpg)

## My role

I'm an e-commerce and growth marketer, not a developer. I own the idea, the flows and the look, and I direct Claude to write the code. That gets a concept from a brief to something people can tap on while it is still cheap to change.

| | |
|---|---|
| **My role** | Marketplace model, UX flows, art direction and copy |
| **How it was built** | I briefed, reviewed and directed. Claude wrote the code |
| **Languages** | App in English and Spanish. Case study in English, Spanish and Portuguese |
| **Status** | Interactive prototypes with illustrative data |

**What this project shows:** Both sides of the marketplace are here: the customer journey, and the operator view with GMV, take rate, supply pipeline and disputes.

## Screens

| Home | Pro profile | Book | Track | Community |
|---|---|---|---|---|
| ![](docs/screens/01-home.jpg) | ![](docs/screens/02-pro.jpg) | ![](docs/screens/03-book.jpg) | ![](docs/screens/05-track.jpg) | ![](docs/screens/06-community.jpg) |

| Ops overview | Vendor pipeline |
|---|---|
| ![](docs/screens/09-ops-overview.jpg) | ![](docs/screens/10-ops-vendors.jpg) |

## Customer app
- **Home:** live count of pros near you, neighbourhood picker, 8 colour-coded categories, next booking, top pro, verified pros near you.
- **Find:** search, category chips, sort by rating, distance, price or response time, and an "available today" filter.
- **Pro profile:** licence and insurance, rating, completion and response stats, services with per-service pricing, availability, a work gallery, reviews, save and share.
- **Book in 3 steps:** the job (service, description, photos, urgency), when and where (date strip, 2-hour windows, address), then review (estimate, promo code `VECINO10`, Apple Pay or card). Pending requests auto-confirm a few seconds later.
- **Booking detail:** five-step status timeline, live ETA mini-map, reschedule, two-tap cancel and a "simulate next step" control for demos.
- **Rate and tip:** stars, quick tags, comment, tip and share to Community.
- **Community:** before/after drag sliders, likes (double-tap), comments, new posts with a tagged pro, and a Book button on every post.
- **Messages:** bilingual chat with quick replies and context-aware auto-replies.
- **Profile:** live EN/ES switch, saved pros, payment, notifications, referral and a "Become a pro" application (0% commission for 90 days).

## Ops command centre
GMV, net revenue at the 18% take rate, bookings and active pros over 7, 30 or 90 days. It also has an interactive trend chart, a live activity feed, bookings by service, marketplace health, a sortable and filterable bookings table, a drag-and-drop vendor pipeline (identified → contacted → responded → demo booked → onboarded) with add vendor, dispute resolution and supply density by neighbourhood. It is responsive, with a bottom tab bar on phones. **All numbers are illustrative prototype data.**

## Model
- 18% take rate on completed jobs only
- 0% commission for a pro's first 90 days
- Bilingual by default

## Credits

Photos come from [Unsplash](https://unsplash.com). All numbers are illustrative prototype data.

## For developers

File map, URL options, build steps and deploy notes are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

---

**Wendel de Freitas** · E-commerce Director and growth marketer in Miami. 10+ years scaling DTC brands across the US, Europe, the Middle East and LATAM. I design and direct products like this one and build them with Claude.

[Portfolio](https://www.wendelfreitas.com) · [All case studies](https://www.wendelfreitas.com/cases) · [LinkedIn](https://www.linkedin.com/in/wendel-de-freitas/)
