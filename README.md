<p align="center">
  <img src="./profile-assets/dhaka.png" width="100%" alt="Jahidul Islam Shikdar — Backend &amp; DevOps Engineer in Dhaka, Bangladesh">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jahidul10/"><img src="./profile-assets/linkedin.svg" width="91" alt="LinkedIn"></a>&nbsp;
  <a href="mailto:jishadfuture@gmail.com"><img src="./profile-assets/email.svg" width="75" alt="Email"></a>&nbsp;
  <a href="https://doi.org/10.1109/BECITHCON69222.2025.11504241"><img src="./profile-assets/paper.svg" width="105" alt="IEEE paper"></a>
</p>

I'm **Jahidul**, a software engineer at **Betopia Group** in Dhaka, Bangladesh. I have **2+ years of experience** building APIs and multi-tenant applications with Node.js, NestJS, and TypeScript.

I co-lead **15+ engineers and designers** across backend, frontend, AI, and UI/UX. I manage services on **AWS and Linux**. Using Docker and GitHub Actions, I cut our manual release process from 7–8 steps to 2.

<picture>
  <source media="(max-width: 650px)" srcset="./profile-assets/impact-small.svg">
  <img src="./profile-assets/impact.svg" width="100%" alt="Bulk upload time down about 85%. Manual release steps reduced from 7–8 to 2. Sports platform serving 1,500+ users.">
</picture>

## <img src="./profile-assets/work.svg" width="25" align="middle" alt=""> &nbsp;Selected projects

### <img src="./profile-assets/audio.svg" width="30" align="middle" alt=""> &nbsp;Beatboks · Music streaming

I built the backend for catalog management, search, playlists, subscriptions, and personal music libraries.

- **Uploads** · Cut bulk processing time from **40–45 minutes to 6–7 minutes** by running up to five jobs concurrently per BullMQ worker.
- **Play counts** · Aggregated plays in Redis and wrote the totals to MongoDB in batches every five minutes.
- **Delivery** · Deployed the API and workers on EC2 and served an **800 GB music library** from private S3 storage through CloudFront.
- **Infrastructure** · Containerized the API, worker, and Redis with Docker Compose. Configured Elastic Load Balancing and an EC2 Auto Scaling group for future traffic growth.

### <img src="./profile-assets/agents.svg" width="30" align="middle" alt=""> &nbsp;[Noltra AI](https://noltra.ai/) · Agent workflows

I led the design of a multi-tenant backend for **six AI agents** coordinated by a Chief of Staff agent. Each organization has its own roles and permissions.

- **AI integration** · Worked with AI engineers to integrate FastAPI services, stream responses with server-sent events, and request approval before sensitive actions.
- **Billing** · Used idempotency keys in Stripe usage billing to prevent duplicate invoice items on retries.

### <img src="./profile-assets/sport.svg" width="30" align="middle" alt=""> &nbsp;[Analytic Soccer](https://analyticsoccer.com/) · Player reports

I co-developed a backend serving **1,500+ users**, including players, coaches, and administrators.

- **Reporting** · Built player performance reports with MongoDB aggregation pipelines.
- **Video** · Added multipart uploads to Amazon S3 and checked video duration with FFmpeg.

## <img src="./profile-assets/stack.svg" width="25" align="middle" alt=""> &nbsp;Tech stack

| Area | Technologies and practices |
| :--- | :--- |
| **Backend** | TypeScript, JavaScript, Node.js, NestJS, Express, REST, GraphQL, BullMQ, Socket.IO |
| **Data** | MongoDB, PostgreSQL, MySQL, Redis, Mongoose, Prisma, SQL, indexing, query optimization |
| **AWS** | EC2, S3, CloudFront, Route 53, IAM, VPC |
| **DevOps** | Linux, Docker, Docker Compose, GitHub Actions, Nginx, shell scripting |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Tools & APIs** | Jest, OpenAPI, Postman, Stripe, PayPal, Twilio, Recall.ai |
| **Languages** | Python, C++, C# |

I also built **12 responsive pages** for Pixmart from Figma designs using Next.js, TypeScript, and Tailwind CSS.

## <img src="./profile-assets/study.svg" width="25" align="middle" alt=""> &nbsp;What I'm learning

I'm working toward **cloud architecture and platform engineering**, with a focus on reliability and security.

- **Platform engineering** · Kubernetes, Terraform, GitOps with Argo CD, and monitoring with Prometheus and Grafana.
- **System design** · How distributed services recover from partial failures, handle retries, and scale under load.
- **Cloud security** · Least-privilege IAM policies, secrets management, and secure deployment pipelines.

### Certification goals

- [Claude Certified Architect: Foundations](https://claude.com/changelog/claude-certifications)
- [AWS Certified Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)

## <img src="./profile-assets/awards.svg" width="25" align="middle" alt=""> &nbsp;Professional certificates

- [IBM DevOps and Software Engineering Professional Certificate](https://coursera.org/verify/professional-cert/1QIRR00ZSEUN)
- [Google Project Management Professional Certificate](https://coursera.org/verify/professional-cert/009SUUHL68X8)

## <img src="./profile-assets/research.svg" width="25" align="middle" alt=""> &nbsp;Research

**IEEE BECITHCON 2025** · I co-authored a study on retinal disease detection using **84,000 OCT scans**. Our Inception v3 model achieved **99.7% classification accuracy** on the study dataset.

> [Development and Optimization of a Deep Learning Model Based on Inception v3 for Automated Detection of Retinopathy Using Optical Coherence Tomography Images](https://ieeexplore.ieee.org/document/11504241)
