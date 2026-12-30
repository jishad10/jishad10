<h1 align="center">Hi 👋, I'm Jahidul Islam Shikdar</h1>

<p align="center">
  <strong>Software Engineer · Backend Engineering · Cloud &amp; DevOps</strong><br>
  Dhaka, Bangladesh
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jahidul10/">LinkedIn</a> ·
  <a href="mailto:jishadfuture@gmail.com">Email</a> ·
  <a href="https://doi.org/10.1109/BECITHCON69222.2025.11504241">IEEE paper</a>
</p>

I'm a **Backend & DevOps Engineer at Betopia Group** with **2+ years of software engineering experience**. I build APIs and multi-tenant applications with **Node.js, NestJS, and TypeScript** and run them on **AWS and Linux**.

I co-lead a team of **15+ engineers and designers** across backend, frontend, AI, and UI/UX. I also automated staging and production releases with Docker and GitHub Actions, cutting manual release steps from **7–8 to 2**.

## 🚀 Selected work

### Beatboks · Music streaming

I built the backend for catalog management, search, playlists, subscriptions, and personal music libraries.

- Cut bulk upload processing time from **40–45 minutes to 6–7 minutes** by running up to five jobs concurrently per BullMQ worker.
- Counted plays in Redis and updated MongoDB in bulk **every five minutes**, reducing writes to song records.
- Deployed the API and workers on EC2 and served an **800 GB music library** from private S3 storage through CloudFront.
- Containerized the API, worker, and Redis with Docker Compose. Configured Elastic Load Balancing and an EC2 Auto Scaling group for future traffic growth.

### [Noltra AI](https://noltra.ai/) · Multi-tenant AI platform

I led the backend architecture for **six AI agents** coordinated by a Chief of Staff agent. Each organization has its own roles and permissions.

- Worked with AI engineers to integrate their FastAPI services, stream responses through server-sent events, and request user approval before sensitive actions.
- Used idempotency keys in Stripe usage billing so retrying a request wouldn't create duplicate invoice items.

### [Analytic Soccer](https://analyticsoccer.com/) · Sports analytics

I co-developed a backend serving **1,500+ users**. I built player reports with MongoDB aggregation pipelines and added multipart video uploads to S3 with FFmpeg duration checks.

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,express,mongodb,postgres,redis,aws,linux,docker,githubactions,nginx,react,nextjs,tailwind&amp;perline=8" alt="TypeScript, JavaScript, Node.js, NestJS, Express, MongoDB, PostgreSQL, Redis, AWS, Linux, Docker, GitHub Actions, Nginx, React, Next.js, and Tailwind CSS">
</p>

| Area | Technologies and practices |
| --- | --- |
| Backend | TypeScript, JavaScript, Node.js, NestJS, Express, REST, GraphQL, BullMQ, Socket.IO |
| Data | MongoDB, PostgreSQL, MySQL, Redis, Mongoose, Prisma, SQL, indexing, query optimization |
| Cloud & DevOps | EC2, S3, CloudFront, Route 53, IAM, VPC, Linux, Docker, GitHub Actions, Nginx, shell scripting |
| Frontend | React, Next.js, Tailwind CSS |
| Testing & integrations | Jest, OpenAPI, Postman, Stripe, PayPal, Twilio, Recall.ai |
| Other languages | Python, C++, C# |

My frontend experience includes turning Figma designs into **12 responsive pages** for Pixmart using Next.js, TypeScript, and Tailwind CSS.

## 🎯 What I'm learning

I'm building on my backend experience to move toward **cloud architecture and platform engineering**, with a focus on reliability and security.

- **Platform engineering** · Kubernetes, infrastructure as code with Terraform, GitOps with Argo CD, and monitoring with Prometheus and Grafana.
- **System design** · How distributed services recover from partial failures, handle retries, and scale under load.
- **Cloud security** · Least-privilege IAM policies, secrets management, and secure deployment pipelines.

### Certification goals

- [Claude Certified Architect: Foundations](https://claude.com/changelog/claude-certifications)
- [AWS Certified Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)

## 📜 Professional certificates

- [IBM DevOps and Software Engineering Professional Certificate](https://coursera.org/verify/professional-cert/1QIRR00ZSEUN)
- [Google Project Management Professional Certificate](https://coursera.org/verify/professional-cert/009SUUHL68X8)

## 📚 Research

I co-authored a study on retinal disease detection using **84,000 OCT scans**. Our Inception v3 model achieved **99.7% classification accuracy** on the study dataset.

[Development and Optimization of a Deep Learning Model Based on Inception v3 for Automated Detection of Retinopathy Using Optical Coherence Tomography Images](https://ieeexplore.ieee.org/document/11504241) · IEEE BECITHCON 2025
