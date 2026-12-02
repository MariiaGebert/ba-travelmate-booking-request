# Business Requirements Document (BRD)

**Project/Initiative:** TravelMate: Hotel Search & Filtering
**Month/Year:** December 2026
**Version:** 0.4
**Company Information:** TravelMate
**Prepared by:** Mariia Gebert, Business Analyst

---

## Document Revisions

| Date | Version Number | Document Changes |
| --- | --- | --- |
| 12.11.2026 | 0.1 | Initial draft: Introduction, Stakeholder Requirements, Functional and Non-Functional Requirements. |
| 16.11.2026 | 0.2 | Revised after review: measurable objectives, assumptions, constraints and issues; stakeholder requirements completed. |
| 02.12.2026 | 0.3 | Simpler wording. Merged the two filter requirements. Fixed requirement references. |
| 02.12.2026 | 0.4 | Risk review. Added fallback behaviour, risk register and open decisions. Analytics made anonymous. |

## Approvals

| Role | Name | Title | Signature | Date |
| --- | --- | --- | --- | --- |
| Project Sponsor | | | | |
| Business Owner | | | | |
| Project Manager | | | | |
| System Architect | | | | |
| Development Lead | | | | |
| User Experience Lead | | | | |
| Quality Lead | | | | |
| Content Lead | | | | |
| Business Analyst | Mariia Gebert | Business Analyst | | |

---

# 1. Introduction

## 1.1 Project Summary

This BRD describes what the Hotel Search & Filtering module of TravelMate must do: stakeholder needs, functional requirements, and non-functional requirements. Where a requirement depends on unconfirmed data or a decision, the document defines a safe default and lists the decision in section 1.8.

### Objectives

- Increase search-to-booking conversion by 10% within 6 months after launch. *(Target to be approved by the Business Owner.)*
- Show results for 95% of searches within 2 seconds, with the full price visible.
- Keep availability accurate: fewer than 1% of booking attempts fail because a hotel is no longer available.
- Show recommended hotels clearly, without lowering overall conversion.
- Cut the share of zero-result searches by 15% within 12 months, and use that data to add hotels.
- Support more countries with multiple currencies and languages.

### Background

TravelMate users search for hotels at home and on the go. They expect what leading booking sites offer: smart destination input, fast results, useful filters, and a clear hotel card with the final price.

The Business Owner wants the module to drive bookings and to provide data for business decisions.

#### Business Drivers

- Revenue growth through higher search-to-booking conversion.
- Monetisation of partner agreements and higher-margin hotels through "Recommended" ranking.
- Competitive pressure: slow or inaccurate search leads users to drop off.
- Data-driven expansion of the hotel base into under-supplied segments.
- International growth through multi-currency and multi-language support.

## 1.2 Project Scope

Traveller searches for a hotel, filters and sorts the results, and selects a hotel to move on to the booking step.

### In Scope Functionality

- Search form: destination with autocomplete, date picker with weekends highlighted, number of adults, number of children with each child's age.
- Results list with sorting: Recommended, lowest price, review score, distance.
- Hotel card: total price for the stay, price per night, main room photo, review score, distance from the city centre, free cancellation badge, and tags.
- Filters: price per night, review score, free cancellation, amenities, and star category.
- List and map view toggle (the map is optional at launch; see D-02).
- Availability updates from the Channel Manager or partner APIs.
- Search analytics, including zero-result searches and the conversion funnel.
- Multiple currencies and languages.
- Mobile-first, responsive interface.

### Out of Scope Functionality

- Hotel details page, room selection, booking, and payment.
- User accounts, saved searches, wishlists, and price alerts.
- Writing and moderating guest reviews.
- Back-office tools for partner agreements, margins, and ranking rules.
- Building the Channel Manager itself (only the integration is in scope).
- Other products such as flights, car rental, and tours.

## 1.3 System Perspective

The module is part of the TravelMate customer-facing web and mobile application. It interacts with:

- Channel Manager and partner APIs (rates and availability)
- Back-office system (partner agreements and margin data for ranking)
- Analytics service (anonymised search data)
- Map and geocoding provider (only if D-02 is approved)
- External exchange-rate service

### 1.3.1 Assumptions

- TravelMate has, or will have, an API or Channel Manager connection that provides rates and availability. **Not every partner is confirmed to support near real-time updates (R-01).**
- Partner-agreement and margin data for the "Recommended" ranking comes from an existing back-office system.
- Guest review scores use a 0–10 scale.
- Hotel coordinates are available for most hotels. Hotels without coordinates are handled by FR-SR-008.
- For partners with real-time support, "a few seconds" means no more than 5 seconds. Other partners follow FR-SR-009.
- Exchange rates come from an external service that updates once a day.

### 1.3.2 Constraints

- Data freshness and search speed depend on the response time and rate limits of partner APIs.
- EU consumer rules apply: the main ranking factors, including paid or partner placement, must be disclosed. Urgency and price tags must not mislead. Prices include mandatory taxes and fees where the partner provides them, and are clearly marked when not (FR-SR-003).
- GDPR applies to search and behaviour analytics. Analytics store no personal data (FR-R-001).
- The module must work on slow or unstable mobile connections, so it needs light pages and few API calls per search.

### 1.3.3 Risks

| ID | Risk | Likelihood / Impact | Mitigation in this BRD |
| --- | --- | --- | --- |
| R-01 | Some partner APIs do not provide live availability or are rate-limited. Users may see hotels that are already booked. | High / High | "Last updated" time on results. If availability is older than 5 minutes, the hotel is marked "Availability to be confirmed" and re-checked on selection (FR-SR-009, FR-I-001). Confirm partner capabilities before launch (D-05). |
| R-02 | Partner APIs do not return an exact room count, so "Only 1 room left" cannot be shown reliably. | High / Medium | The tag appears only when the API returns exactly 1 room (FR-SR-004). |
| R-03 | Some partners do not provide taxes and fees. The total price may be incomplete. | Medium / High | Total is labelled "Taxes and fees not included" when the partner does not provide them (FR-SR-003). |
| R-04 | Exchange rates update once a day, so a converted price may differ from the checkout price. | Medium / Medium | Converted prices show the rate date. The price is re-checked on selection and the user is told if it changed (FR-U-001, FR-I-001). |
| R-05 | "Recommended" ranking and "Best price" rules are not defined. Development is blocked. | High / High | Until approved, the default sort is "Lowest total price." "Recommended" and "Best price" are switched on by configuration once approved (FR-SR-001, FR-SR-004, D-01, D-03). |
| R-06 | Ranking driven too much by margin lowers relevance and conversion. | Medium / High | Recommended hotels are labelled. Ranking rules are versioned and audited (FR-A-001). Business Owner reviews conversion after launch. |
| R-07 | Misleading urgency or price tags create legal and reputation risk. | Medium / High | Tags follow strict, data-based rules (FR-SR-004). Legal reviews all tag and ranking wording (D-04). |
| R-08 | GDPR and analytics requirements conflict if every search is logged with user data. | Medium / High | Analytics are anonymous: no user ID, IP address, or account data (FR-R-001, FR-S-001). |
| R-09 | The map needs a provider, geocoding, licences, and costs that are not yet chosen. Hotels without coordinates cannot be shown on it. | High / Medium | The list is the main view and always works. The map is optional at launch (D-02). Hotels without coordinates are not shown on the map (FR-SR-005, FR-SR-008). |
| R-10 | Peak load is not defined, so performance targets cannot be verified. | Medium / High | Load test before release at a level agreed with the Business Owner (NFR-006, D-06). |
| R-11 | The 2-second target may not be met when partner APIs are slow. | Medium / High | Partial results from partners that have responded; slow partners marked "Loading" (FR-SR-010). Timeout rules apply (NFR-007). |
| R-12 | Full-screen mobile filters may conflict with the list and map toggle. | Medium / Medium | Design review before development. List view always available (FR-U-004). |

### 1.3.4 Issues

- Metric targets in section 1.1 are proposed by the BA and need Business Owner approval.
- Rules for "Recommended" ranking and the "Best price" tag are not defined (D-01, D-03).
- Supported languages and currencies are not defined (D-07).
- Peak load is not defined (D-06).

## 1.4 Open Decisions

| ID | Decision needed | Owner | Needed by |
| --- | --- | --- | --- |
| D-01 | Ranking rules for "Recommended." | Business Owner | Before development starts |
| D-02 | Map at launch: yes or no. If yes, which map provider. | Business Owner, Development Lead | Before design sign-off |
| D-03 | Rule for the "Best price" tag. | Business Owner, Legal | Before development starts |
| D-04 | Review of all tag and ranking-disclosure wording. | Legal / Compliance | Before launch |
| D-05 | Partners with confirmed real-time availability, room counts, and tax data. | Integration lead | Before development starts |
| D-06 | Peak load level for performance testing. | Business Owner | Before release |
| D-07 | Supported languages and currencies. | Business Owner | Before development starts |
| D-08 | Confirmation of the conversion and zero-result targets. | Business Owner | Before launch |

---

# 2. Business Process Overview

## 2.1 Current Business Process (As-Is)

To be described with the Business Owner (open item). The current search flow is not documented in this version.

## 2.2 Proposed Business Process (To-Be)

1. The traveller enters destination, dates, adults, and children with their ages.
2. The system checks the input and asks the Channel Manager or partner APIs for availability and rates.
3. The system shows available hotels within 2 seconds. The default sort is "Lowest total price" until D-01 is approved, then "Recommended."
4. The traveller narrows results with filters and sorting, or switches to the map if it is available.
5. Availability is updated from partner APIs, and results show when they were last updated. Fully booked hotels are marked "No rooms available."
6. The traveller selects a hotel. Price and availability are checked again before the booking step. If the price changed, the user is told.
7. Searches are logged anonymously for analytics, including zero-result searches.

---

# 3. Stakeholder Requirements

## 3.1 Priority Scale

The requirements in this document are prioritised as follows:

| Value | Rating | Description |
| --- | --- | --- |
| 1 | Critical | This requirement is critical to the success of the project. The project will not be possible without this requirement. |
| 2 | High | This requirement is high priority, but the project can be implemented at a bare minimum without this requirement. |
| 3 | Medium | This requirement is somewhat important, as it provides some value but the project can proceed without it. |
| 4 | Low | This is a low priority requirement, or a "nice to have" feature, if time and cost allow it. |
| 5 | Future | This requirement is out of scope for this project, and has been included here for a possible future release. |

## 3.2 Stakeholders

| Stakeholder | Type | Interest / Role |
| --- | --- | --- |
| Traveller | External, primary user | Searches for and chooses a hotel. Families need child ages (they affect price). Mobile users search on the go. |
| Business Owner | Internal, sponsor | Owns the conversion goal, monetisation rules (recommended hotels, partner deals, tags), and expansion plans. |
| Hotel partners and Channel Manager | External, data provider | Provide content, rates, and availability. Affected by ranking and visibility rules. |
| Product / Data Analyst | Internal, data user | Uses search and zero-result data to find inventory gaps and measure conversion. Assumed role, based on the Business Owner's analytics needs. |
| Development and QA team | Internal, delivery | Design, build, and test the module from this BRD. |
| Legal / Compliance | Internal, advisory | Checks ranking transparency, honest tags, price clarity, and GDPR compliance. Identified by the BA; not yet interviewed. |

## 3.3 Stakeholder Requirements List

| ID | Stakeholder | Requirement | Priority | Source |
| --- | --- | --- | --- | --- |
| SR-01 | Traveller | I want the destination field to suggest cities and places as I type, so I can enter it quickly without typos. | 1 | User survey Q1 |
| SR-02 | Traveller | I want a calendar that clearly shows weekends, so I can pick dates easily. | 2 | User survey Q1 |
| SR-03 | Traveller (family) | I want to enter the number of adults and children and each child's age, because age affects the price. | 1 | User survey Q1 |
| SR-04 | Traveller | I want results to appear within 1–2 seconds. | 1 | User survey Q1 |
| SR-05 | Traveller | I want to filter results by price per night (slider), review score (8+), free cancellation, amenities (Wi-Fi, parking, breakfast), and star category (1–5). | 1 | User survey Q2; BA analysis |
| SR-06 | Traveller | I want each hotel card to show the total price for the stay, a photo of the main room, and the distance from the city centre. | 1 | User survey Q3 |
| SR-07 | Traveller (mobile) | I want to switch from the list to a map directly from the results, when a map is available. | 2 | User survey Q3 |
| SR-08 | Business Owner | I want the module to maximise conversion from search to booking. | 1 | BO interview Q1 |
| SR-09 | Business Owner | I want recommended hotels (based on margin or partner deals) to be shown first, once the rules are approved. | 2 | BO interview Q1 |
| SR-10 | Business Owner | I want tags such as "Only 1 room left" and "Best price" to help users decide, when the data supports them. | 3 | BO interview Q1 |
| SR-11 | Business Owner | I want availability to be as current as possible: a hotel booked elsewhere must be marked "No rooms available" within a few seconds where the partner supports it. | 1 | BO interview Q2 |
| SR-12 | Business Owner | I want to know which filter combinations get no results, so we can add hotels in those areas. | 2 | BO interview Q3 |
| SR-13 | Business Owner | I want the module to support multiple currencies and languages. | 2 | BO interview Q3 |
| SR-14 | Traveller | I want to sort results by price, review score, or distance. | 2 | BA analysis (market standard) |
| SR-15 | Traveller (mobile) | I want to search, filter, and view results comfortably on a phone, tablet, or computer. | 1 | User survey Q3 |

*The former SR-15 (star category) was merged into SR-05. Numbering is continuous.*

---

## 3.4 Functional Requirements

### 3.4.1 Search Input

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-SI-001 | 1 | The destination field shows suggestions (cities, districts, landmarks) after 2 characters are typed. Destination is required. | Faster input, fewer typos (SR-01). | — | Traveller |
| FR-SI-002 | 1 | The date picker highlights weekends and disables past dates. Check-out must be after check-in. The number of nights is shown. | Users plan around weekends (SR-02). | — | Traveller |
| FR-SI-003 | 1 | Guests: at least 1 adult and 0 or more children. Each child needs an age (0–17). | Child age changes the price (SR-03). | — | Traveller, Hotel partners |
| FR-SI-004 | 1 | Search runs only when destination, dates, at least 1 adult, and all child ages are filled in. Missing fields show an inline error. | Complete requests give accurate prices. | — | Traveller |
| FR-SI-005 | 1 | Results include only hotels in the chosen destination with rooms free for the chosen dates and guests. | Unavailable hotels waste time and lower conversion (SR-08, SR-11). | — | Traveller, Business Owner, Hotel partners |

### 3.4.2 Search Results

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-SR-001 | 1 | Results are sorted by "Lowest total price" by default until D-01 is approved. After approval, the default becomes "Recommended," based on approved rules and relevance. A "How we rank" link explains the main factors. | Lets development start now; switching to "Recommended" is a configuration change (SR-09, R-05). | — | Business Owner, Traveller, Legal |
| FR-SR-002 | 2 | Users can sort by Recommended, Lowest total price, Highest review score, or Distance. | Gives users control (SR-14). | — | Traveller |
| FR-SR-003 | 1 | Each hotel card shows: name, main room photo, total price for the stay, price per night (secondary), review score, distance from the city centre, and a "Free cancellation" badge if it applies. If the partner does not provide taxes and fees, the total is labelled "Taxes and fees not included." | Users compare real cost at a glance (SR-06, R-03). | — | Traveller |
| FR-SR-004 | 3 | Tags appear only when the data supports them. "Only 1 room left" appears only when the API returns exactly 1 room. "Best price" appears only when the approved rule (D-03) is met. Until then, "Best price" is off. | Tags must not mislead (SR-10, R-02, R-07). | — | Business Owner, Traveller, Legal |
| FR-SR-005 | 2 | If a map is available (D-02), the user can switch between list and map without losing search parameters, filters, or sort order. Map pins show total price. Tapping a pin opens a mini card. | Location matters for travellers (SR-07). | — | Traveller |
| FR-SR-006 | 3 | If nothing matches, show "No results" and suggest relaxing a filter, such as removing the last one or widening the price range. | Keeps users from leaving. | — | Traveller, Business Owner |
| FR-SR-007 | 1 | When the Channel Manager or partner API reports no rooms left for the search, the system marks the hotel "No rooms available" in the results. | Stops users from picking hotels that are already booked (SR-11). | — | Traveller, Business Owner, Hotel partners |
| FR-SR-008 | 2 | Hotels without coordinates are listed with distance shown as "Distance unknown." They are not shown on the map. | Keeps every hotel visible without breaking the map (R-09). | — | Traveller, Hotel partners |
| FR-SR-009 | 1 | Each result shows when its availability was last updated. If availability is older than 5 minutes, the hotel is marked "Availability to be confirmed," and availability is checked again when the user selects it. | Reduces the risk of showing booked-out hotels (R-01). | — | Traveller, Business Owner |
| FR-SR-010 | 2 | Partial results: the system shows hotels from partners that have responded and marks partners still loading as "Loading." | Keeps the 2-second target usable when some APIs are slow (R-11). | — | Traveller |

### 3.4.3 Filters

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-F-001 | 1 | Price per night: slider with min and max number fields, in the selected currency. Bounds come from the current results. | Price is the most used filter (SR-05). | — | Traveller |
| FR-F-002 | 1 | Review score: single choice of 6+, 7+, 8+, or 9+. | Most users look for 8+ (SR-05). | — | Traveller |
| FR-F-003 | 1 | Free cancellation: checkbox. Shows only offers that can be cancelled free of charge. | Confidence when plans change (SR-05). | — | Traveller, Business Owner |
| FR-F-004 | 1 | Amenities: checkboxes for at least Free Wi-Fi, Parking, and Breakfast included. Several selections use AND logic. | Specific amenities matter to many users (SR-05). | — | Traveller, Hotel partners |
| FR-F-005 | 3 | Star category: checkboxes for 1–5 stars. Several selections use OR logic. | Standard classification (SR-05). Lower priority because users did not mention it in the survey. | — | Traveller |
| FR-F-006 | 1 | Applying or removing a filter updates results and the count without a page reload. Active filters show as removable chips, and "Clear all" resets them. | Quick feedback keeps users engaged. | — | Traveller |

### 3.4.4 Integration and Error Handling

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-I-001 | 1 | When a user selects a hotel, price and availability are checked again with the supplier API before booking starts. If the price changed, the user sees the new price and must confirm it. | Prevents booking failures and price disputes (SR-11, R-04). | — | Traveller, Hotel partners |
| FR-I-002 | 1 | If the API does not respond or returns an error, show a clear message, do not show unverified availability as confirmed, and log the error. | Protects trust. | — | Traveller, Development and QA |

### 3.4.5 Security

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-S-001 | 1 | Search analytics (FR-R-001) store no personal data: no user ID, IP address, or account data. Personal data is linked only with consent under the privacy policy. | GDPR compliance; resolves R-08. | — | Traveller, Legal |

### 3.4.6 Reporting

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-R-001 | 2 | Log every search anonymously: destination, dates, guest count, filters, sort order, and number of results. Flag searches with 0 results. | Shows inventory gaps (SR-12) without personal data (FR-S-001). | — | Business Owner, Data Analyst |
| FR-R-002 | 2 | Zero-result report: top filter combinations with 0 results, by destination and period, exportable to CSV. | Lets the business add hotels where they are missing (SR-12). | — | Business Owner, Data Analyst |
| FR-R-003 | 2 | Funnel tracking: search, then card click, then booking start, split by sort type, filters, and tags shown. | Measures the main objective and the effect of recommendations (SR-08). | — | Business Owner, Data Analyst |

### 3.4.7 Usability Requirements

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-U-001 | 2 | Currency selector: all prices are shown in the chosen currency. The default follows the user's locale. Converted prices show the date of the exchange rate. | International users need their own currency. Shows the rate date (SR-13, R-04). | — | Traveller, Business Owner |
| FR-U-002 | 2 | Language selector: all search texts are translated. The default follows browser settings. Languages are listed in D-07. | Supports new markets (SR-13). | — | Traveller, Business Owner |
| FR-U-003 | 2 | Search parameters, filters, and sort stay when the user returns from a hotel page. They are also in the URL, so the search can be shared or reopened. | Avoids re-entering data. | — | Traveller |
| FR-U-004 | 1 | On mobile, filters open in a full-screen panel with a "Show N results" button. The list view is always available. The map toggle (if D-02 is yes) stays visible while scrolling. | Search often happens on the go (SR-15). Keeps the list usable if the map is delayed (R-12). | — | Traveller |

### 3.4.8 Audit Requirements

| Req# | Priority | Description | Rationale | Use Case Reference | Impacted Stakeholders |
| --- | --- | --- | --- | --- | --- |
| FR-A-001 | 3 | Record which version of the "Recommended" ranking rules was applied to each search session. | Lets the business explain ranking decisions to partners or regulators (R-06). | — | Business Owner, Legal, Hotel partners |

---

## 3.5 Non-Functional Requirements

Technical and operational requirements not specific to a single function.

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-001 | Performance | The first page of results appears within 2 seconds for 95% of searches under normal load. Applying a filter or sort updates results within 1 second. |
| NFR-002 | Performance | Autocomplete suggestions appear within 300 ms after the user stops typing. |
| NFR-003 | Data freshness | For partners with real-time support, availability changes appear in results within 5 seconds. For other partners, FR-SR-009 applies. |
| NFR-004 | Data accuracy | The price and availability check (FR-I-001) returns within 2 seconds for 95% of requests. |
| NFR-005 | Availability | The module is available 99.9% of the time each month, excluding announced maintenance. |
| NFR-006 | Scalability | The module scales to handle seasonal peaks without breaking NFR-001. The peak load level is set by D-06, and a load test runs before release. |
| NFR-007 | Resilience | The maximum wait for a partner API response is 3 seconds. After that, the request counts as failed and FR-I-002 applies. |
| NFR-008 | Responsiveness | The module works fully on mobile (from 360 px wide), tablet, and desktop. Touch targets are at least 44×44 px. |
| NFR-009 | Compatibility | Supports the latest two versions of Chrome, Safari, Firefox, and Edge on desktop, iOS, and Android. |
| NFR-010 | Accessibility | Search form, filters, and results meet WCAG 2.1 level AA. The list view is the accessible main view; the map is not the only way to see results. |
| NFR-011 | Localisation | New languages and currencies can be added through configuration, without code changes. Exchange rates update at least once a day, and the rate date is shown (FR-U-001). |
| NFR-012 | Compliance | Personal data in analytics is processed under GDPR. Analytics store no personal data (FR-S-001). |

---

# 4. Appendices

## 4.1 List of Acronyms

| Acronym | Meaning |
| --- | --- |
| API | Application Programming Interface |
| BA | Business Analyst |
| BO | Business Owner |
| BRD | Business Requirements Document |
| FR / NFR | Functional / Non-Functional Requirement |
| GDPR | General Data Protection Regulation (EU) |
| SR | Stakeholder Requirement |
| WCAG | Web Content Accessibility Guidelines |

## 4.2 Glossary of Terms

| Term | Definition |
| --- | --- |
| Channel Manager | Software that sends a hotel's rates and availability to booking sites and keeps them in sync. |
| Conversion (search-to-booking) | Share of search sessions that end with a started or completed booking. |
| Recommended | Default sort order based on approved business rules and relevance. |
| Total price | Price for all nights and all guests, including taxes and fees where the partner provides them. |
| Zero-result search | A search or filter combination that returns no available hotels. |

## 4.3 Related Documents

- TravelMate: users survey and Business Owner interview results, Hotel search and filtering.
