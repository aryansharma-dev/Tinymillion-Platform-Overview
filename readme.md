
# TinyMillion — Multi-Seller Commerce Platform

**TinyMillion** is a multi-seller commerce platform focused on helping independent sellers and creators establish their own online storefronts while managing products and orders through a dedicated seller workspace.

- **Marketplace:** https://tinymillion.com
- **Seller Cockpit:** https://cockpit.tinymillion.com
- **Global Admin:** https://admin.tinymillion.com
- **Founder:** Aryan Sharma
- **Project:** 2024–Present

> This repository is a public product and architecture overview. The main application codebase is maintained separately and is not published in this repository.

## Product Overview

TinyMillion brings marketplace discovery and seller-owned storefront experiences together in one platform.

| Product surface | Purpose |
| --- | --- |
| Customer marketplace | Discover products and seller storefronts |
| Seller Cockpit | Manage seller-side commerce workflows |
| Global Admin | Platform-level administration and governance |

## Product Areas

- **Storefronts:** Individual store identities for sellers.
- **Catalog management:** Product creation and management workflows.
- **Order operations:** Seller-facing order management.
- **Seller onboarding:** Seller identity and onboarding workflows.
- **Platform governance:** Centralized administration and role-based access.
- **Media handling:** Product and store media management.
- **Commerce integrations:** Integration points for payment and other external services.

Feature availability can evolve as the product is developed. This overview does not claim every roadmap item is currently enabled for every account.

## High-Level Architecture

```mermaid
flowchart TD
    C[Customers] --> M[Marketplace]
    S[Sellers] --> SC[Seller Cockpit]
    A[Platform Admins] --> GA[Global Admin]
    M --> API[Node.js / Express APIs]
    SC --> API
    GA --> API
    API --> DB[(MongoDB)]
    API --> EXT[External Services]
    EXT --> PAY[Payment Services]
    EXT --> MEDIA[Cloud Media Storage]
```

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB |
| Media | Cloudinary |
| Engineering tools | Git, GitHub |

## Engineering Focus

- Separating customer, seller, and administrator workflows.
- Authentication, session handling, and role-based permissions.
- API design and validation across product and order workflows.
- Managing seller-specific data and access boundaries.
- Integrating external services through backend interfaces.
- Testing, review, and maintenance of a growing codebase.

## Demo & Project Materials

- [Product overview — Part 1](https://drive.google.com/file/d/19z9-azITZ6R7xCluFJ8kzxJZXs49xxT_/view?usp=sharing)
- [Product overview — Part 2](https://drive.google.com/file/d/1zgYv2qLvP8q6n1mFJj9MYmUbBHWgPnJa/view?usp=sharing)
- [Pitch deck — editable](https://docs.google.com/presentation/d/1xXKsMNYqWwe_Xvpsiq6yFUBi74CBDrqq/edit?usp=drivesdk)
- [Pitch deck — PDF](https://drive.google.com/file/d/10tfDzUABNJHN0mJcHDnQBzvzHUrpkVgl/view?usp=drivesdk)

## Roadmap

- Advanced seller analytics and growth insights.
- Creator and influencer storefront workflows.
- AI-assisted product recommendations and size guidance.
- Further automation across seller operations.

Roadmap items are exploratory and should not be interpreted as shipped features.

## About the Founder

**Aryan Sharma** is the founder of TinyMillion and works on its product direction and full-stack development.

- [GitHub](https://github.com/aryansharma-dev)
- [LinkedIn](https://linkedin.com/in/aryan-shxrma)
- [TinyMillion](https://tinymillion.com)

*TinyMillion — building commerce infrastructure for independent sellers and creators.*

Automated payouts and growth insights
