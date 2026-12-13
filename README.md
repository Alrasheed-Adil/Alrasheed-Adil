<h1 align="center">Elrasheed Adil</h1>

<p align="center">
  <b>Full Stack Software Engineer · AWS Certified Solutions Architect – Associate</b><br/>
  I build the systems behind service businesses: bookings and appointments, wallets, payments, refunds and the cloud they run on.<br/>
  Riyadh, Saudi Arabia · open to full-stack and cloud roles (on-site or remote)
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/elrasheed-adil-b29810254/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Elrasheed%20Adil-0a66c2?logo=linkedin&logoColor=white"></a>
  <a href="mailto:elrasheed.dev@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-elrasheed.dev%40gmail.com-d14836?logo=gmail&logoColor=white"></a>
  <a href="https://aws.amazon.com/verification"><img alt="AWS Certified Solutions Architect – Associate" src="https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate-ff9900?logo=amazonwebservices&logoColor=white"></a>
</p>

---

### In short

- **Since 2021** shipping web and mobile apps: Strange Logic (London, remote), two years freelancing, and now Clean Life in Riyadh.
- **Bookings and appointments:** service catalogues, time slots, the booking lifecycle from request to completion, cancellations, and getting the right crew to the right address. Clean Life's bookings, from the customer app and website to the field team app, run on systems I work on.
- **Fintech-grade payments and loyalty:** at Clean Life I built the loyalty platform (digital wallet balances, cashback, payment gateway integration and refund flows) in Next.js and NestJS.
- **Mobile releases:** I took the Clean Life Customer app through App Store and Google Play review and worked with the React Native (Expo) team.
- **Cloud-native and high availability:** I moved Clean Life's production infrastructure from DigitalOcean to Alibaba Cloud and keep its containerised services at **99.9% uptime**, with CI/CD in GitHub Actions and observability in Prometheus and Grafana.
- **End-to-end ownership:** I take features from database schema and RESTful API design through the web and mobile UI to the CI/CD pipeline and the dashboard that shows they work.
- **Architecture I work with:** microservices, event-driven and serverless design (AWS Lambda, Step Functions, SNS), infrastructure as code with Terraform, and observability.

Most of that work lives in private company repositories. The projects below are public and show the same kind of work.

---

### ⭐ Flagship: [Loyalty Wallet Platform](https://github.com/Alrasheed-Adil/loyalty-wallet-platform)

A home-services booking platform where customers pay by card, by wallet or both, earn cashback, and get full or partial refunds.
The books always balance. I built it to show, in code anyone can run, how I approach systems where a small bug costs real money.

| The hard problem | How it's solved |
|---|---|
| Balances drifting from history | Double-entry ledger: no balance column, every entry sums to zero |
| A retried request charging twice | `Idempotency-Key` on checkout; the stored response is replayed |
| Duplicate or forged gateway webhooks | HMAC signatures, a time window, and event ids deduplicated in the same transaction |
| Two checkouts spending one balance | Row-level locks, proven by an end-to-end test that fires both at once |
| Rounding drift over partial refunds | Integer money, with cashback clawback computed on cumulative totals |

**Stack:** NestJS · Prisma · PostgreSQL · Next.js · React Native (Expo) · Docker Compose · GitHub Actions · Terraform (AWS ECS Fargate, RDS, ALB) · Prometheus · Grafana

**Clients:** a Next.js web app with an admin console, and an Expo mobile app for customers (bookings, wallet-first checkout, payment confirmation via webhook). Both use the same API.

---

### Live products

| Product | What it is | Stack |
|---|---|---|
| **Clean Life booking and appointment management** (internal) | The system behind every Clean Life booking: customers pick a service, date and time in the app or on the website, operations staff manage and reschedule appointments, and the field team app shows on-site staff their jobs | Next.js, NestJS, React Native |
| [**Clean Life Customer App**](https://apps.apple.com/us/app/%D9%83%D9%84%D9%8A%D9%86-%D9%84%D8%A7%D9%8A%D9%81/id6762178871) · App Store | Booking home cleaning in Saudi Arabia. I released it on the App Store and Google Play and took it through store review | React Native, Expo |
| [**cleanlife.sa**](https://cleanlife.sa) | Clean Life's customer-facing website for its home-cleaning services | Next.js, NestJS, Alibaba Cloud |
| [**zatedu.com**](https://zatedu.com) | Platform for ZAT, an education consultancy: students browse universities and apply, staff review requests and export them to Excel ([code](https://github.com/Alrasheed-Adil/ZAT-Website)) | React, Express, MongoDB |

### Open-source projects

| Project | What it shows | Stack |
|---|---|---|
| [**Serverless Image Pipeline**](https://github.com/Alrasheed-Adil/aws-serverless-image-pipeline) | Event-driven AWS design: presigned S3 uploads, Step Functions, Lambda, DynamoDB, SNS, CloudFront | AWS, Python |
| [**GameWarden**](https://github.com/Alrasheed-Adil/GameWarden) | A Windows malware scanner for games and the system changes they make, which explains each threat and lets the user choose what to quarantine | C#, PowerShell, YARA |
| [**Chemistry Lab**](https://github.com/Alrasheed-Adil/chemistry-game) | Real-time multiplayer game with seven modes, fully bilingual English / Arabic (RTL) | Node.js, Socket.IO |
| [**Rapid Reach**](https://github.com/Alrasheed-Adil/Rapid_Reach) · [live](https://rapid-reach-eight.vercel.app) | AI-assisted bulk email: write with AI, import contacts from CSV, send through your own SMTP and track the results ([API](https://github.com/Alrasheed-Adil/Rapid_Reach-Api)) | React, Express, MongoDB |

---

### Experience

| | |
|---|---|
| **Clean Life Company**, Riyadh · *Feb 2025 – present* | Software Engineer II (promoted from Software Engineer I in Aug 2025). Booking and appointment system, loyalty platform, payments and refunds, Customer app store releases, the field team app, and the cloud migration to Alibaba Cloud at 99.9% uptime |
| **Freelance** · *Apr 2023 – Apr 2025* | Web apps for clients with React, Node.js and MongoDB, including the ZAT education platform (zatedu.com) |
| **Strange Logic**, London (remote) · *Aug 2021 – Apr 2023* | Full Stack Developer. 10+ React and Node.js web apps, and serverless AWS Lambda automation for 15+ client projects |

**B.Sc. Computer Science**, University of Khartoum

---

### Tools I use every day

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232a?logo=react&logoColor=61dafb">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-e0234e?logo=nestjs&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white">
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native%20(Expo)-000020?logo=expo&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569b?logo=flutter&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47a248?logo=mongodb&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232f3e?logo=amazonwebservices&logoColor=ff9900">
  <img alt="Alibaba Cloud" src="https://img.shields.io/badge/Alibaba%20Cloud-ff6a00?logo=alibabacloud&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7b42bc?logo=terraform&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088ff?logo=githubactions&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-f46800?logo=grafana&logoColor=white">
</p>

**AWS Certified Solutions Architect – Associate** (Nov 2026 – Nov 2029) · validation number `a8710697133442b58d75a7e965a02cec`, which you can check at [aws.amazon.com/verification](https://aws.amazon.com/verification)

---

<p align="center">
  <b>Hiring for full-stack, payments or cloud work?</b> I'd like to hear about it:
  <a href="https://www.linkedin.com/in/elrasheed-adil-b29810254/">LinkedIn</a> · <a href="mailto:elrasheed.dev@gmail.com">elrasheed.dev@gmail.com</a>
</p>
