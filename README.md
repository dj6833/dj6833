# Hi there! Thanks for checking my profile. 👋

I’m a software engineer and solution designer (17 years in supply chain and customs compliance software), currently rebuilding hands-on skills in modern web stacks. This is my featured project.

## 🚀 Featured Project: University Management System

After a career break, I’ve been upskilling in modern open-source web technologies and cloud-native architectures. I built and extended a decoupled, full-stack University Management system as an ongoing testing ground for modern languages, infrastructure tooling and deployment processes.

### 🛠️ Architecture & Tech Stack

* **Front-End:** React, Vite, Refine (Enterprise CRUD framework), TanStack (State & Data Management), Tailwind CSS, Zod schema validation
* **Back-End:** Node.js (Express), Python (FastAPI) & C# .NET 10 (Isolated Azure Functions) microservices
* **Database & ORM:** PostgreSQL (Neon Serverless with isolated environment branching), Drizzle-ORM, EF Core (Npgsql), normalised relational schemas with custom variable-driven data seeding scripts
* **Messaging & Storage:** CloudAMQP / RabbitMQ (webhook-driven async workflows), Cloudflare R2 (S3-compatible object storage), Cloudinary asset management
* **Cloud, DevOps & Security:** Vercel, Azure Cloud, Railway & Render hosting, GitHub Actions CI/CD pipelines orchestrating a multi-stage Git-flow lifecycle (Local -> Staging automation with Playwright regression testing -> Production promotion) and automated Azure deployments, Docker containerisation, OpenTelemetry, Site24x7 monitoring, Better-auth secure session handling, Arcjet protection

```mermaid
flowchart LR
  UI[React Frontend] -->|REST API| Node[Node.js Primary API]
  Node -->|Sync HTTP| Py[Python Analysis Service]
  Node -->|Publish Event| MQ[(CloudAMQP / RabbitMQ)]
  MQ -->|Signed Webhook| DotNet[.NET 10 Azure Function]
  Node & Py & DotNet --> DB[(Neon PostgreSQL)]
  DotNet -->|Store PDF| R2[(Cloudflare R2)]
```

### 🔐 Site Access
**If you are a hiring manager or recruiter looking to view the system** please follow the dedicated **project link** available in the header of my CV. This link will open the site and pre-populate the login screen, enabling access as a student-profile user.

To protect database limits and system states, **new user registration has been disabled on the public landing page**. 

The majority of create, update, and delete actions are restricted to system administrators. Under the student profile, you can freely browse records, view dynamically recommended classes, and test interactive class enrolment workflows. 

*(Note: The underlying site data is reset regularly, rolling any changes back to a clean testing baseline).*

### ⚙️ Current System Features

#### Application Interface & Workflows

* **Role-Based Provisioning:** Supporting distinct views and permissions for [Admin], [Lecturer] and [Student] profiles
* **Operational Dashboard:** Main landing interface tracking system metrics and recent activity  
* **Department Management:** Ability to provision and maintain University Departments, and view associated data
* **Subject Management:** Maintain academic modules assigned directly to parent Departments
* **Staff Listing:** View a list of university lecturers and associated data
* **Class Details:** Classes teach a **Subject**; Manage Class instances, including lecturer assignments and enforcing max-capacity validation rules
* **Student Enrolment:** *My Classes* allows students to manage their academic schedules by joining or leaving Classes
* **Algorithmic Class Recommendations:** Dynamic *Recommended Classes* discovery panel driven by a Python data script that identifies and suggests popular classes based on peer enrolment trends
* **Asynchronous Document Generation:** Event-driven PDF generation workflow powered by a .NET 10 Azure Function—consuming signed CloudAMQP (RabbitMQ) webhooks to build embedded-font PDF documents, upload them to Cloudflare R2 object storage, and track generation status in PostgreSQL
* **Automated System Health Checks:** To optimise cloud resources, backend services automatically scale down during periods of inactivity. A custom health dashboard monitors endpoint availability, handling server cold starts and alerting users to initialisation states

#### Architecture & Pipeline Operations

* **Cost-Optimised Multi-Cloud Architecture:** Engineered to maintain enterprise patterns (polyglot microservices, message brokers, edge security, RBAC, automated E2E CI) while operating almost entirely within cloud free-tier boundaries
* **Lightweight Backlog Management:** Project tickets managed with a structured agile-aligned backlog spreadsheet tracking issue types, priority tags, deployment categories, and execution status
* **Multi-Stage CI/CD Git-Flow Workflow:** Automated delivery pipelines paired with branched Neon PostgreSQL environments, where merging feature branches into Staging triggers isolated builds for pre-production quality checks
* **Automated Regression Frameworks:** Playwright scripts triggered directly by staging branch updates, executed via GitHub Actions runner containers to validate system stability before production promotion
* **Resilient Event Processing & Observability:** Idempotent message claiming, HMAC webhook signature verification, retry-aware status codes for serverless database cold starts, and OpenTelemetry instrumentation across background jobs
* **Configurable Data Seeding:** A custom data seeding engine driven by isolated control variables to programmatically populate target database environments with realistic, relational sample sets for load-testing scenarios
* **Database-as-Code:** Automated schema tracking and structural database migrations executed natively via Drizzle-ORM in parallel with backend application updates

### 📋 Project Backlog & Future Roadmap
To simulate an active, iterative product lifecycle, I maintain a development backlog targeting bug fixes, enhancements, and longer-term architectural planning. I've shared some backlog items below to provide an outline of the potential project roadmap.

| Category | Task | Candidate Stack & Tools |
| :--- | :--- | :--- |
| **UX & Frontend** | **Mobile-View Optimisation:** Resolve out-of-place UI elements in mobile viewports | Tailwind CSS, shadcn/ui |
| **UX & Frontend** | **Onboarding:** Add a first-visit welcome process to introduce new site users following login | React, Refine |
| **UX & Frontend** | **Reactive UI Mutations:** Implement real-time state synchronisation to allow active pages to respond instantly to data layer modifications | TanStack, WebSockets |
| **Core Feature** | **User Login & Profile Management:** Build Forgot Password workflow; enable SSO login providers; allow authenticated users to maintain their personal profile & logon details | React, Zod, Better-auth |
| **Core Feature** | **Timetable Scheduling:** Build an admin service that auto-generates a conflict-free weekly class schedule matching lecturer availability | Serverless Functions / Python |
| **Core Feature** | **Display Schedules:** Present personalised student and teacher views displaying their weekly class timetables; introduce notification system to alert students to any class timetable clashes | React, Refine |
| **Automation & Background Tasks** | **Expanded Document Templates:** Extend the .NET document engine to generate automated student welcome packs and personalised weekly timetable PDFs | C# .NET 10, PDFsharp, RabbitMQ |
| **Developer Experience & AI Tooling** | **Parallel Agent & Ephemeral Tunnel Workflows:** Refactor local webhook routing to support ephemeral dev tunnels alongside isolated Neon database branches, removing single-dev bottlenecks for parallel coding agents | Microsoft Dev Tunnels, Neon Branching, CloudAMQP |
| **Reporting** | **Reporting & Metrics Layer:** Integrate a reporting panel to aggregate system data and provide data-driven insights | Reporting stack TBC |
| **Testing** | **Test Coverage Expansion:** Extend frontend and introduce backend automated test coverage | Playwright, Vitest, PyTest, xUnit |
| **Infrastructure** | **Distributed Caching Infrastructure:** Implement a caching tier ahead of the database to optimize read-heavy routes | Redis, Neon PostgreSQL |
| **Architecture** | **Next-Gen Frontend Migration:** Evaluate the trade-offs of migrating the as-is client-rendered application into a server-rendered model | Next.js (App Router), React Server Components (RSCs) |

### 📂 Explore the Source Code
The complete implementation comprises the following four repositories:
* **[Frontend Application](https://github.com/dj6833/university-frontend)** - React, TypeScript, Refine
* **[Backend Services - Primary](https://github.com/dj6833/university-backend)** - Node.js, Express, Database Migrations
* **[Backend Services - Analysis](https://github.com/dj6833/university-backend-analysis-services)** - Python, FastAPI
* **[Backend Services - Core](https://github.com/dj6833/university-backend-core-services)** - C# .NET 10, Azure Functions, CloudAMQP (RabbitMQ), Cloudflare R2

---

### 📬 How to reach me

For a detailed technical walkthrough of the site, or if you’re recruiting for solutions, implementation, technical analyst or development roles, please contact me using the details on my CV.
