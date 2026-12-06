<h1 align="center">Hi, I'm Mohamad Slemany</h1>

<h3 align="center">
Full-Stack Developer | Practical Software Engineer
</h3>

<p align="center">
  <a href="https://mohamad-slemany.pages.dev/">
    <img src="https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/mohamad-slemany-4545b229b/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Abohassan147&style=for-the-badge&color=blue" alt="Profile views" />
</p>

## About Me

I'm a Practical Software Engineering graduate with
hands-on experience building full-stack applications,
SaaS platforms, REST APIs and database-driven systems.

I enjoy solving technical problems, debugging complex
systems and turning ideas into working products.

I'm currently looking for junior software development
opportunities.

## Featured Projects

Each one has a recording of the app in use (or screens), an architecture diagram and its test results in its README.

### [Car Auction Platform](https://github.com/Abohassan147/car-auction-platform) [![CI](https://github.com/Abohassan147/car-auction-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Abohassan147/car-auction-platform/actions/workflows/ci.yml)

<a href="https://github.com/Abohassan147/car-auction-platform#demo"><img src="https://raw.githubusercontent.com/Abohassan147/car-auction-platform/main/docs/demo.jpg" width="620" alt="Car Auction Platform: a bid being placed on a live auction" /></a>

Live, timed car auctions. React client, Fastify API in TypeScript, PostgreSQL with Drizzle, Socket.IO.

- **A bid is one database transaction**: eligibility, deposit, current price and automatic bids succeed together or not at all.
- **PostgreSQL is the only place state lives.** Live updates travel through it too, so the API runs as several instances with no Redis and no sticky sessions.
- **Timed jobs take their work under a database lock**, so two servers never close the same auction twice.
- **519 test cases in 31 files** run against a real PostgreSQL in CI. A load test on one desktop (2,000 live connections on one auction, 50 bids a second for 30 seconds) answered 95% of bids within 45 ms.
- Rebuilt from my diploma project, which was Express and MongoDB with short polling.

### [SBQ: Barbershop Day Engine](https://github.com/Abohassan147/sbq-barbershop-engine) [![CI](https://github.com/Abohassan147/sbq-barbershop-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Abohassan147/sbq-barbershop-engine/actions/workflows/ci.yml)

<a href="https://github.com/Abohassan147/sbq-barbershop-engine#demo"><img src="https://raw.githubusercontent.com/Abohassan147/sbq-barbershop-engine/main/docs/demo.jpg" width="620" alt="SBQ staff app: moving an appointment" /></a>

Appointments and a live walk-in queue on one timeline. Expo / React Native app, Supabase Edge Functions (Deno), PostgreSQL.

- **The scheduling engine is pure functions with no I/O**, so the same code runs on the server and inside the app's demo mode.
- **Every command runs in one transaction**: advisory lock per barber and day, idempotency key, state-machine guard, full recompute.
- **A walk-in never pushes back a customer who booked.** That is checked by property-based tests over randomly generated days, not by a handful of examples.
- **112 engine tests** plus integration tests against a real PostgreSQL, all in CI.
- In development: the staff app runs end to end; the customer app and message delivery are not built yet.

### [Restaurant Menu SaaS](https://github.com/Abohassan147/restaurant-menu-saas)

<a href="https://github.com/Abohassan147/restaurant-menu-saas#demo"><img src="https://raw.githubusercontent.com/Abohassan147/restaurant-menu-saas/main/docs/demo.jpg" width="620" alt="Menu SaaS: a guest's view of a published menu" /></a>

Multi-tenant digital menus behind a QR code. Next.js 16, Prisma, PostgreSQL, Clerk, Stripe, S3.

- **Multi-tenant data model**: every category, item, file and ticket belongs to one restaurant, and access goes through its membership list.
- **Translations live in their own tables**, so adding a language to a menu is data, not a schema change.
- **Subscription plans carry their limits as data** (categories, items, languages, staff, storage).
- Built in 2026 and shelved before launch. It has no automated tests.

### [Light Store](https://github.com/Abohassan147/light-store-platform)

<a href="https://github.com/Abohassan147/light-store-platform#screens"><img src="https://raw.githubusercontent.com/Abohassan147/light-store-platform/main/docs/screens/home.jpg" width="620" alt="Light Store storefront, captured while it was live" /></a>

A bilingual digital services shop that ran in production for real customers in 2026. React, Express, MongoDB, Stripe, a Discord bot.

- **Orders from quote to payment**: custom questions per service, admin price approval, Stripe checkout, retry-payment and expiry of unpaid orders.
- **A Discord bot tied to the order lifecycle**: tickets, paid-role grants and private log channels.
- **SEO rendered by the Node server** into the built SPA, with separate Arabic and English URL trees.
- **975 tests** across server and client, 968 passing; the 6 failures are listed in the README.
- Taken offline since, so it has screens rather than a recording.

## Tech Stack

**Languages**

![Languages](https://skillicons.dev/icons?i=js,ts,cs,python,java)

**Frontend**

![Frontend](https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind)

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-1B1F23?style=flat-square&logo=expo&logoColor=white)

**Backend & Databases**

![Backend](https://skillicons.dev/icons?i=nodejs,express,dotnet,mongodb,postgres,prisma)

![Fastify](https://img.shields.io/badge/Fastify-1B1F23?style=flat-square&logo=fastify&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1B1F23?style=flat-square&logo=supabase&logoColor=3ECF8E)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-1B1F23?style=flat-square&logo=drizzle&logoColor=C5F74F)
![Socket.IO](https://img.shields.io/badge/Socket.IO-1B1F23?style=flat-square&logo=socketdotio&logoColor=white)

**Testing**

![Vitest](https://img.shields.io/badge/Vitest-1B1F23?style=flat-square&logo=vitest&logoColor=6E9F18)
![Playwright](https://img.shields.io/badge/Playwright-1B1F23?style=flat-square&logo=playwright&logoColor=45BA4B)
![fast-check](https://img.shields.io/badge/fast--check-property_tests-1B1F23?style=flat-square)

**Tools & Infrastructure**

![Tools](https://skillicons.dev/icons?i=git,github,docker,linux,aws,vscode)

## Education & Training

- Practical Software Engineering Diploma, Nof HaGalil Technological College
- Cisco Networking Academy — CCNA: Introduction to Networks (70 hours)

## Additional Skills

- Computer hardware and troubleshooting
- Windows and Linux environments
- TCP/IP, DNS, DHCP and VLANs
- System debugging and problem solving

## Connect With Me

- [Personal Portfolio](https://mohamad-slemany.pages.dev/)
- [LinkedIn](https://www.linkedin.com/in/mohamad-slemany-4545b229b/)
- Open to junior software development opportunities.
