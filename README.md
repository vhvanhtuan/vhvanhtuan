### Hi, I'm Tony Bui

**Business analyst and full-stack developer since 2010** · Ho Chi Minh City, Vietnam

I work on both sides of a software project. I sit with the people who run the business (bus counters, travel agents, shop owners), write down how the work really happens, and then build the system myself: database, API, admin screens, deployment.

## The one thing I'd like you to look at

**A declarative admin CMS I built once and reused across client projects.**

Tables, fields and permissions are rows of data. One generic engine reads them and produces the list, form, filter, export, role-based access, dashboards and an internal chat. A new kind of record becomes configuration, not a development task. Only screens with real special logic (seat maps, barcode scanning) are hand-built.

- Powers the back office of several client systems: a bus ticketing and cargo platform, a multi-company travel platform, a lunch-ordering platform, a baking-tools store, and a sewing-pattern store
- Each user sees only the screens and actions their role allows.

## Systems I've built

🚌 **Bus operator platform** — ticketing, cargo and cash control for intercity bus companies. In daily use at Hai Duyen bus company since 2025 (the earlier system).
Two counters selling the same trip never sell the same seat: double booking is blocked by the system at the moment of sale. Cargo goes load → unload → deliver, scanned with a phone camera, and a wrong step is rejected. Every ticket change is logged with who and when.
[Live demo](https://vexedemo.dulichreal.com/) · [Back office](https://vexedemo.dulichreal.com/control2) · [Feature page](docs/bus-ticketing-cargo.md)

🌏 **Travel company platform** — one multi-tenant system running the website and back office for travel companies: tours and departure calendars, group tours, car rental, visa, flights, CRM, receipts and receivables. Used by Van Hoa Viet and Cong Dong Chau A on the earlier system; the next version is in development.
[Demo](https://beta.dulichreal.com/) · [Roadmap](https://github.com/users/vhvanhtuan/projects/4)

🛍️ **Baking tools store (in testing)** — a storefront for imported goods where many items are not in stock. It sells in-stock items normally and takes made-to-order items through a bounded price negotiation: at most 3 rounds, one open offer at a time, and an order tracking link. I wrote the business rules and the 7-state order lifecycle first, then moved 172 products over from the old system.
[Test site](https://new.dungculambanh.com)

🍱 **Office lunch ordering** — individual and group orders with a profit-sharing model with the kitchen partner and per-kitchen cutoff rules.

🧵 **Miracle Patterns** — bilingual sewing-pattern store on Etsy with a CMS back office: bank-transfer QR payments, automatic order matching, per-size download rights. 663 patterns in production.
[Shop](https://www.etsy.com/shop/MiraclePatterns)

## Business analysis work

- Audited legacy systems and mapped them to new schemas, including cleaning broken Vietnamese encoding on import
- Designed business rules and state machines: negotiation protocol, order lifecycle, cancellation and refund windows, margin-share settlement
- Benchmarked competitors before deciding what a rebuild must include (travel booking, security-systems site for a US client)
- Handled personal data proportionately: restricted customer records, no migration of legacy passwords, encrypted passport fields for the travel platform
- Ran staged security reviews with severity-graded findings and re-tests on the bus platform

## Thiên Di

I run [Thiên Di](https://thiendi.com), a small studio that designs and builds business websites and management systems. The way we work: understand the process, design, build, hand over, then keep it backed up and secure.

## Contact

[LinkedIn](https://www.linkedin.com/in/tony-bui-thiendi) · [thiendi.com](https://thiendi.com)
Hiring and personal: hb.anhtuan@gmail.com · Client projects: thiendiservice@gmail.com

Open to Business Analyst or senior full-stack roles, and to direct implementation projects.
