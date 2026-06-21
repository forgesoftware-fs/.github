# ForgeSoftware

**ForgeSoftware** is a French software studio focused on building practical, self-hosted and AI-powered tools.

We build software with a strong bias toward ownership, infrastructure control, useful automation, and products that can actually run in production without unnecessary complexity.

Founded by **Medhi FOULGOC**, ForgeSoftware works at the intersection of:

- artificial intelligence
- SaaS products
- self-hosted infrastructure
- developer tools
- automation agents
- 3D web experiments
- pragmatic open-source engineering

---

## What we build

### ForgeRouter / ForgeNode

A European-first AI routing and provider infrastructure project.

The goal is to provide an alternative model gateway where AI providers can expose their compute through a unified API, with routing, billing, provider management and transparent model access.

Key ideas:

- OpenAI-compatible API layer
- provider-side nodes
- model routing
- usage-based billing
- Stripe integration
- token accounting
- self-hosted GPU providers
- European infrastructure focus
- support for local and distributed AI inference

ForgeRouter is designed for people who want access to multiple AI models without depending entirely on closed or centralized infrastructure.

---

### AI generation infrastructure

ForgeSoftware also works on AI image and video generation infrastructure using self-hosted GPU servers.

The current technical direction is based around:

- ComfyUI API
- Laravel queues
- self-hosted GPU workers
- MinIO / S3-compatible storage
- model, LoRA and workflow management
- admin dashboards for inference infrastructure
- paid and free generation tiers

The goal is to build a robust platform where generation workloads can be distributed across several GPU machines while keeping the user-facing experience simple.

---

### Rentify

**Rentify** is a SaaS project for rental property management.

Its goal is to offer a simple, affordable and practical tool for landlords who want to manage properties, tenants and leases without paying expensive per-property pricing.

Core direction:

- Laravel backend
- Blade + Bootstrap frontend
- tenant management
- property management
- lease management
- dashboard
- simple pricing
- no unnecessary frontend framework

---

### Hermes Agent

**Hermes Agent** is an internal multi-agent operations system for ForgeSoftware.

It is designed to help coordinate business, sales, content, lead generation, technical planning and customer support workflows through specialized AI agents.

Example agent roles:

- operations
- lead generation
- sales copywriting
- revenue operations
- account management
- solution engineering
- customer success
- social and content strategy

The long-term goal is to make ForgeSoftware operate like a small AI-assisted software company with specialized digital teammates.

---

### Web and 3D experiments

ForgeSoftware also explores browser-based interactive experiences using technologies such as:

- Three.js
- Vite
- TypeScript
- WebGL
- lightweight 3D game loops

One of the internal prototype ideas is **Drone Delivery Rush**, a low-poly browser game where the player controls a drone in a city and delivers packages against a timer.

These experiments are used to explore fast prototyping, gameplay systems, 3D UI and interactive web experiences.

---

## Technical stack

ForgeSoftware prefers simple, durable and production-friendly tools.

### Backend

- PHP
- Laravel
- Symfony
- Python
- REST APIs
- queue workers
- background jobs
- MariaDB / MySQL

### Frontend

- Laravel Blade
- Bootstrap
- Vite
- JavaScript
- TypeScript
- Three.js

### AI / inference

- ComfyUI
- vLLM
- llama.cpp
- OpenAI-compatible APIs
- local LLMs
- quantized models
- LoRA workflows
- GPU inference servers

### Infrastructure

- Debian / Ubuntu
- Proxmox
- Docker / Podman
- MinIO
- Apache / Nginx
- self-hosted services
- GPU passthrough
- private AI infrastructure

---

## Engineering philosophy

ForgeSoftware is built around a few principles.

### Own the infrastructure

We believe developers and businesses should keep control over their compute, data and deployment stack whenever possible.

Self-hosting is not just a hobby. It is a way to reduce dependency, understand the full system and build more resilient products.

### Keep software understandable

We prefer simple architecture over unnecessary complexity.

A boring Laravel app with clear queues, clean database models and well-defined services is often better than an over-engineered stack that is hard to maintain.

### Build useful AI

AI should not just be a gimmick.

ForgeSoftware focuses on AI systems that can generate value through automation, routing, content production, customer workflows, inference infrastructure and practical business use cases.

### Make technology accessible

A recurring goal across ForgeSoftware projects is to make powerful tools more accessible:

- affordable SaaS pricing
- clear interfaces
- self-hosted options
- European infrastructure
- practical documentation
- reduced vendor lock-in

---

## Current focus

ForgeSoftware is currently focused on:

- building ForgeRouter and ForgeNode
- designing an AI provider marketplace
- improving self-hosted inference infrastructure
- developing Laravel-based SaaS products
- experimenting with ComfyUI-powered generation workflows
- creating internal AI agents for business automation
- prototyping small 3D browser experiences

---

## Project style

Most ForgeSoftware projects follow these preferences:

- Laravel-first when building SaaS products
- Blade and Bootstrap instead of heavy frontend frameworks when possible
- MariaDB for relational storage
- Python for automation, workers and AI tooling
- self-hosted S3-compatible storage
- OpenAI-compatible API design where relevant
- clean MVPs before complex architectures
- infrastructure that can scale gradually

---

## Founder

**Medhi FOULGOC**  
CEO / Founder — ForgeSoftware

Developer with experience in PHP, Laravel, Symfony, Python, C#, infrastructure, AI systems, self-hosting and product development.

ForgeSoftware is built as a long-term software and infrastructure company, combining practical engineering with independent AI infrastructure.

---

## Repositories

ForgeSoftware repositories may include:

- SaaS applications
- AI routing services
- provider node software
- ComfyUI integrations
- internal automation tools
- Laravel packages
- infrastructure scripts
- browser experiments
- technical prototypes

Some projects are public, others are private or experimental.

---

## Contact

ForgeSoftware is currently in active development.

For collaboration, technical discussions or project inquiries, contact:

- Website: `https://forgesoftware.fr`
- Founder: **Medhi FOULGOC**

---

> Build useful software. Own the stack. Forge the tools.
