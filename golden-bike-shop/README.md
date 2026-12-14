# Golden Bike Shop System

## The System

Golden Bike Shop is a regional business with three connected operations:

- **Retail** – online and in-store sales of bikes, parts, and accessories across four locations with shared inventory
- **Rental** – a tracked fleet of about 400 bikes rented hourly, daily, or weekly, including e-bikes with telemetry for location and battery state
- **Service** – a shared workshop booking system covering both customer bikes and the rental fleet

This package is the integrated software design and requirements for a platform that connects all three operations.

## Version

**Current version: v2.0** – Requirements package for driver **D1, Extend an existing feature**: staff search, filtering, bike availability, rental status and location across the four stores. MSSE 610 Software Requirements and Processes, Regis University, Fall 2026.

| Version | What it is | Course |
|---|---|---|
| v1.0 | Integrated design package (baseline) | MSSE 601 Software Engineering Fundamentals |
| v2.0 | D1 requirements, trace, change log and handover, revised for the owner's half-budget, four-weeks-earlier request | MSSE 610 Software Requirements and Processes |

## Who Built Each Version

**Team: NCM Innovators**

| Version | Built by |
|---|---|
| v1.0 | Carolann Mora, Minnette Johnson, Nasar Roble, Peter Olayiwola |
| v2.0 | Carolann Mora, Minnette Johnson, Peter Olayiwola |

## Handover Note

**What v2.0 gives the owner**

- Search by store, type and size, with a rentable-now count and the reason any bike is not available
- No bike rented while it is in the workshop, waiting for its return check, low on battery or faulty
- No double bookings of a bike or a workshop bay
- One consistent count across all four stores, with bikes in transit excluded until received
- Staff tune-up booking with a held-back share of daily workshop capacity
- Due-back and overdue lists, and payments through the external payment provider

**What v2.0 does not give yet**

- The customer repair-status screen (proposed for removal under the Week 7 change; customers get a Ready for Pickup notice instead)
- The idle-bike report (deferred until the owner sets the number of idle days)
- Customer online tune-up booking
- Executed tests: the checks are specified in the trace, but none has been run

**Decisions the next team needs from the owner**

- Each store's daily workshop bay hours, the expected number of staff using the system at once, and the notice-timing target (team assumptions: 8 hours, 12 sessions, 5 minutes)
- Who may sign off a return check, and what the checklist contains
- Whether bikes in transit appear in search, the allowed arrival delay, and how to handle a bike that never arrives
- The number of days before a bike counts as idle, and the exact overdue boundary

**Open items carried to v3.0**

Audit findings A-01 to A-04 (status mapping, exception handling, small-screen use and store-to-store transfers) stay open. See Section 7 of the v2.0 package.

## Contents

| File | What it is |
|---|---|
| `v2.0.pdf` | Version 2.0 package: purpose, acceptance criteria, trace, change log summary, process review, hardest owner questions and handover |
| `v2.0_Records.pdf` | Week 8 team records: decision record, AI use records and named ownership |
| `CHANGELOG.md` | Full requirements change log from v1.0 to v2.0 (52 entries, each with its source) |
| `v2.0_Presentation.pdf` | Presentation slides for the owner |
| `v1.0.pdf` | Version 1.0 baseline design package |
| `NCM_Innovators_Week3_*`, `NCM_Innovators_Week6_*` | Earlier working deliverables: use cases, inspection and trace, team records |

Presentation video: https://www.canva.com/design/DAHdoD9wXSs/mYILwSL8yh8sSB4taXbhEw/edit
