# YumSip Matcha & Co. — Engineering case study

> Client-oriented commerce project for a specialty beverage business.  
> [Visit the website](https://yumsipmatcha.com/)

## Business challenge

Design a mobile-first ordering experience that lets customers explore a menu, personalize drinks and schedule pickup, while giving staff a way to manage orders, catalog items and preparation capacity.

## Product design

- Customer journey: menu discovery → drink customization → cart → pickup scheduling → pay at pickup.
- Staff experience: authenticated dashboard for orders, statuses, catalog pricing and slot capacity.
- A demo mode allows the interface to be explored without a configured order backend.

## Architecture

```mermaid
flowchart TD
    A[Mobile web storefront] --> B[Menu and customization]
    B --> C[Cart and pickup slot]
    C --> D[Order validation and pricing]
    D --> E[(PostgreSQL / Supabase)]
    F[Authenticated staff dashboard] --> E
    G[Capacity management] --> D
```

| Layer | Design |
| --- | --- |
| Frontend | HTML, CSS and JavaScript; responsive, mobile-first customer and staff interfaces |
| Data | PostgreSQL on Supabase; catalog, orders and pickup capacity |
| Authentication | Supabase Auth for staff access |
| Authorization | Row-level security policies designed to isolate customer orders and restrict administrative operations |
| Business logic | Server-side price recalculation, order validation and transactional capacity checks |
| Operations | Configurable pickup capacity and order status workflow |

## Engineering decisions

**Server-side pricing.** The checkout design validates product choices and recalculates totals rather than trusting client-supplied prices.

**Capacity as a business constraint.** Pickup slots are modeled around drink preparation capacity, with transactional checks designed to prevent conflicting reservations.

**Payment at pickup.** The documented version intentionally avoids collecting online payment credentials and supports payment at the café.

**Separation of customer and staff workflows.** The public storefront and authenticated staff dashboard serve different operational needs.

## Delivery and validation

The documented implementation includes a catalog, local test command, setup instructions and a handover guide. Production ordering requires a configured backend, permission and concurrency tests, and anti-abuse controls.

This case study describes the documented implementation, not an independent production audit. The public website is linked for reference; live checkout, backend configuration and real order processing have not been independently verified here.

Source code and client assets remain private.
