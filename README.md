# Robert Bowman

Vice President by title, builder by reflex.

I've spent more than 20 years working in technology, product management, business development, and government contracting. Somewhere along the way, I went from building websites for a living to running operations for an aviation and defense contractor.

I still build websites.

## How I work

Apparently, I do a fair amount of program management after hours, too.

Before I build anything, I want to know who's going to use it and what they're trying to accomplish. I also think about the guy who'll have to maintain it six months from now. That's usually me.

Over the years, I've learned to be just as specific about what needs to keep working as I am about what needs to change. I document both up front and use those requirements for testing and independent code review.

Much of my development time these days goes into orchestration and automation. I've built workflows that take a feature from a written specification through implementation, testing, independent review, and deployment. I define the dependencies up front so independent work can happen in parallel.

I've automated routine maintenance across my repos, including dependency reviews, regression testing, and deployment verification. New releases have a cooling-off period before they're eligible for installation. Security vulnerabilities get reviewed independently of that schedule.

I take a zero-trust approach to development and infrastructure. I make extensive use of self-hosted NetBird for private network access and Cloudflare Access for authentication on public-facing services.

Just because I can access something from anywhere doesn't mean everybody else should be able to.

I also prefer to run open-weight large language models (LLMs) on my own infrastructure so I can keep sensitive data out of third-party AI services.

## At home

I run more than 25 services on Proxmox, including containers that host Docker Compose stacks. Each stack has its own CI policies and Git-managed deployments. I also run custom DNS for the entire house with automated hourly security updates.

I self-host S3-compatible object storage using Garage and have fully automated 3-2-1 backups across both my home and work infrastructure.

I'm considerably more interested in how quickly I can recover from a failure than how long I can go without one.

My front door also unlocks before I get to the handle so I can walk in with both hands full of groceries.

That's more infrastructure than any one house needs.

## Before I'm awake

At 5 a.m., an automated review of my calendar and task list pulls together my priorities for the day and delivers a morning brief to my personal Slack channel.

The same channel keeps me informed of everything from the uptime of remote services to whether my Nespresso is ready in the kitchen.

My morning brief also includes a recap of dependency issues across my infrastructure, along with vulnerability reports and CVSS scores to help me determine what needs my immediate attention.

It's usually there before I'm awake enough to read it.

## Tools I reach for

- **Development** · Astro, TypeScript, React, Tailwind CSS
- **AI and automation** · Open-weight LLMs, GitHub Actions
- **Source control** · Git, Forgejo
- **Virtualization and containers** · Proxmox, Docker, Docker Compose
- **Networking and security** · UniFi, NetBird, Cloudflare Access, DNS
- **Databases and storage** · PostgreSQL, Garage (S3)
- **Observability** · VictoriaLogs
- **Operating systems** · Linux (Ubuntu), Windows, macOS

[robertjbowman.com](https://robertjbowman.com)
