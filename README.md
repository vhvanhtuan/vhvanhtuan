### Hi, I'm Tuan (Tony) Bui

**Business Analyst & Senior Fullstack Developer** · Ho Chi Minh City, Vietnam

I turn how travel companies and bus operators actually run into software that runs every day: from business analysis and database design to coding and operations. I have led technical work and digitization at travel companies since 2010.

**What I build**

- Ticketing and cargo systems for bus operators: seat maps, double-booking prevented at the database level, 4-step cargo flow with QR scanning on phones, cash collection by office
- Travel company platforms: tour booking websites, group tours, visa, flights, hotels, car rental, CRM and back office
- Metadata-driven CMS back offices on React + PHP + MySQL
- E-commerce for digital products: a bilingual sewing-pattern store with bank-transfer QR payments, automatic order matching and per-size download rights

**Featured**

🌏 **Travel company platform** – one multi-tenant system that runs the websites and back office of travel companies. In use at travel companies **Van Hoa Viet** and **Cong Dong Chau A**. Sample sites (sample tour data): [Van Hoa Viet](https://vhv.dulichreal.com/) · [Cong Dong Chau A](https://beta.dulichcongdongchaua.com/)

| Business line | What customers can do online | What staff manage in the back office |
| --- | --- | --- |
| Tours | Browse tours, departure calendar, book seats, look up a booking, pay | Tours, prices, departures, agents, suppliers |
| Group tours & gala events | Send a group request, receive a tailored proposal | Quotes, tour guides, services, payments |
| Car rental | Request a vehicle with driver | Contracts, vehicles, drivers, pricing |
| Bus tickets | Book seats on scheduled routes | Routes, trips, seat maps, tickets |
| Flights, hotels, visa | Send a booking or visa service request | Requests, bookings, status follow-up |
| Across all lines | | CRM, receipts and expenses, receivables, role-based permissions |

All modules run on the same metadata-driven CMS and auto-generated API, so each company's process can be adjusted without rewriting screens.

🔗 Live demo: [beta.dulichreal.com](https://beta.dulichreal.com/) · [Roadmap](https://github.com/users/vhvanhtuan/projects/4)

🚌 **Bus operator platform** – ticketing, cargo and cash control for intercity bus companies, used daily at the counter, on the bus and at every station. Live demo (shared sample data): [online booking](https://vexedemo.dulichreal.com/) · [back office](https://vexedemo.dulichreal.com/control2)

| Business line | What customers can do online | What staff manage in the back office |
| --- | --- | --- |
| Trips | See trips by route and date with seats left and fare | Daily schedule generated automatically; bus, driver and extra trips; cargo-only trips |
| Seat tickets | Pick a seat on the seat map, choose pick-up and drop-off points, get a ticket code | Sell several seats at once, move or swap seats (also to another trip), cancel; every change logged with who and when; print seat map, passenger and pick-up lists for the driver |
| Cargo | | Orders with COD, barcode label and invoice; load on a trip → unload at the station → deliver, by mouse or by scanning with a phone camera (a wrong step is rejected with a beep) |
| Cash control | | Ticket revenue by trip and route with Excel export; cargo cash collected by each staff member per shift; collection receipts |

Two counters selling the same trip never sell the same seat: the seat map refreshes every few seconds and double booking is blocked at the database level.

In daily use at **Hai Duyen** bus company, one of the large bus operators in the Mekong Delta, since 2025.

📄 [Full feature page: bus ticketing & cargo](docs/bus-ticketing-cargo.md) · [Roadmap](https://github.com/users/vhvanhtuan/projects/3)

🏗️ **Platform architecture** – how the two platforms are built under the hood

Both platforms share one PHP codebase. Each company (tenant) enables only the modules it needs; the router and permission layer are shared.

**Unified modular API**
- One entry point for every business module, so new modules plug in without new routing code
- Each module declares, per action, whether login is required and which role permission applies — access is checked centrally before any business logic runs
- Small, focused handlers are loaded per request instead of large monolithic files; older endpoints were migrated step by step without breaking existing clients

**Module map**

| Status | Modules |
| --- | --- |
| ✅ Live | system, content, tour, visa, crm, tools |
| 🔄 In progress | vexe (bus tickets, seat maps, departures), cargo (shipments, delivery, receipts, debt), hotel, rental, pms, fleet |

**Dashboard engine**
- Widgets declared entirely as configuration — no code to add a new chart or KPI tile
- Aggregations are scoped to the user's company and permissions automatically; combined KPIs can sum several widgets with different filters
- Display: bar, line, pie, number, table; per-user pinning

🧩 **Metadata-driven CMS** – the engine under both platforms: a new kind of data gets its list, form, search, menu entry and permissions from configuration rows, with no new API or screen code.

<img src="docs/cms-diagram-en.svg" alt="Declare once, one shared engine builds every screen" width="640">

| Feature | What you declare | What staff get |
| --- | --- | --- |
| Tables | Display name, menu group, default sort, child tables | Menu entry for permitted roles; a tour opens with its departures, prices and photos |
| Fields | Input type, where it shows, dropdown source query | Text, number, date, time, long text, select, radio, checkbox, file upload; dropdowns from other tables; dependent dropdowns (province → district, route → pick-up points) |
| Lists | Which columns show | Search, filter per column, paging, up/down ordering |
| Permissions | Read / create / update / delete per role and table; own-records-only rule | The same checks on every table, new or old |
| Audit & tenants | Nothing extra | Creator, last editor and time set by the server; data is split per company automatically |

Screens with special logic (seat maps, barcode scanning) are still built by hand; everything else — master data and day-to-day records — runs on the CMS. Adding a new record type such as agent contracts is configuration, not a development project.

🗺️ [Roadmap](https://github.com/users/vhvanhtuan/projects/5)

🛠️ **Declarative Admin CMS** – the second generation of the CMS, built as a standalone product. It runs the back office of the **Miracle Patterns** sewing-pattern store and installs into a new project on ordinary shared hosting.

<img src="docs/img/declarative-admin-cms.png" alt="Declarative admin CMS: declare a table once and get an admin panel and an API" width="640">

| Declared as data | What it generates |
| --- | --- |
| Tables and menu groups | Menu entries for permitted roles; child tables (sizes, images) edited inline with the parent |
| Fields (207 definitions) | Lists, filters, edit forms, dropdowns from saved queries, file uploads |
| Role permissions | Read / create / update / delete / own rows only, enforced on the server for screens and API alike |
| Actions and dashboard tiles | Business buttons (approve order, grant access) with an audit log; KPI tiles scoped to the viewer's permissions |

The same declaration that builds the screens also serves a JSON API, so a new table is a new admin page and a new secured API resource at once. In production: 18 business tables, 663 patterns, thousands of orders, on PHP 8 and MariaDB with no framework.

<sub>Source code is proprietary and not published.</sub>

## Thiên Di

I run [Thiên Di](https://thiendi.com), a studio that designs and builds business websites and management systems in Ho Chi Minh City. We work in clear stages: understand the process, design, build, hand over, then keep the system backed up and secure. Every system includes a business admin area on our self-generated CMS, so owners manage their own content and data.

## Projects

| Project | What it is | Status |
|---|---|---|
| [Thiên Di](https://thiendi.com) | Company website with service, project and article pages, built on our self-generated CMS | Live |
| Hai Duyen bus platform | Ticketing, cargo and cash control for an intercity bus company | In daily use since 2025 |
| Hai Duyen driver app | Mobile app for drivers: trips, cargo and messages with dispatch | In use |
| Travel company platform | Multi-company websites and back office for tours, group tours, car rental and CRM | In use |
| Saigon Viet Travel | Back-office control system for a travel company | In use |
| [Viet Love Travel](https://vietlovetravel.com) | Website rebuilt from scratch in 2015, replacing an old WordPress site | In use |
| [Tan Dai Quang Tourist](https://tandaiquang.com) | Website rebuilt in 2026 with a business back office | Completed |
| HD Travel | Website redesign with an API for data exchange | In development |
| [Baking Tools Store](https://new.dungculambanh.com) | Upgraded online store: new look, new technology, stronger back office | Trial run |
| [Miracle Patterns](https://www.etsy.com/shop/MiraclePatterns) | Sewing-pattern store on Etsy, with our CMS back office | Running |
| Bopam International | English website for a security equipment company | Trial run |

**Stack**

PHP · JavaScript · Python · Java · SQL (MySQL / MariaDB) · HTML · CSS · React · REST API · Git / GitHub · *currently learning: Docker, AWS*

**How I work**

Interview the people who do the work → model the process and status flows → design the data → build → train staff → run and improve.

**Contact**

[LinkedIn](https://www.linkedin.com/in/tony-bui-thiendi) · [thiendi.com](https://thiendi.com)

Work with Thiên Di: thiendiservice@gmail.com

Hiring and personal: hb.anhtuan@gmail.com

Open to Business Analyst or Senior Fullstack roles and direct implementation projects.

