# YetAnotherDmarcTool Wiki

The full documentation for **YetAnotherDmarcTool (YADT)** — a self-hosted,
multi-tenant DMARC / TLS-RPT reporting dashboard. The [README](https://github.com/BJD1997/YetAnotherDmarcTool#readme)
is the fast overview and quick start; this wiki is where the depth lives.

Live, read-only demo: **[demo.yetanotherdmarctool.com](https://demo.yetanotherdmarctool.com)**

> 🚧 This wiki is a work in progress. Fully-written pages are linked below;
> unlinked items are titled so you know what's coming, and the
> [README](https://github.com/BJD1997/YetAnotherDmarcTool#readme) already
> covers all of them today.

---

## 🚀 [Getting Started](Getting-Started)

Deploying YADT and setting up your first organization.

- [Quick Start: Docker Compose](Quick-Start-Docker-Compose)
- [Deploying with Portainer Stacks](Deploying-with-Portainer)
- [Deploying on Azure Container Apps](Deploying-on-Azure-Container-Apps)
- [Configuration Reference](Configuration-Reference)
- [Onboarding Your First Organization](Onboarding-Your-First-Organization)

## 🧠 [Core Concepts](Core-Concepts)

The DMARC/SPF/DKIM rules YADT implements, and why it scores things the way it does.

- [Multi-Tenancy & Row-Level Security (RLS)](Multi-Tenancy-and-Row-Level-Security)
- DMARC Subdomain Policy Inheritance
- How Reports Are Attributed to a Domain
- SPF `~all` vs `-all`: Conditional Mode
- Detected Domains: Finding Unregistered Senders
- [How DNS Checks Are Scheduled](DNS-Check-Scheduling)
- Domain Rating: How the 0–100 Score Is Calculated

## 🏗️ [Architecture & Internals](Architecture-and-Internals)

How the pieces fit together, and what's under the hood.

- [System Architecture Overview](System-Architecture-Overview)
- [Tech Stack & Licenses](Tech-Stack-and-Licenses)

## 📈 [Production & Scaling](Production-and-Scaling)

Running YADT beyond a single operator.

- [Scaling Horizontally](Scaling-Horizontally)
- Updating & Release Channels

## 🩹 [Troubleshooting & FAQ](Troubleshooting-and-FAQ)

- Common Deployment Problems
- [Report Ingestion Troubleshooting](Report-Ingestion-Troubleshooting)
- [DNS Verification Issues](DNS-Verification-Issues)

## 🤝 [Contributing & Development](Contributing-and-Development)

- Local Development Setup
- [Running the Test Suite](Running-the-Test-Suite)
- Code Style Guide

The rules themselves live in [CONTRIBUTING.md](https://github.com/BJD1997/YetAnotherDmarcTool/blob/master/CONTRIBUTING.md)
in the repo — these wiki pages are the narrative walkthrough.

## 🗺️ [Roadmap](Roadmap)

---

Found a security issue? See [SECURITY.md](https://github.com/BJD1997/YetAnotherDmarcTool/blob/master/SECURITY.md) —
please don't open a public issue for it.
