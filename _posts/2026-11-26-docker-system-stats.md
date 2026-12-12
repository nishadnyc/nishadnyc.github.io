---
layout: post
title: "docker-system-stats"
date: 2026-11-26 10:08:35 +0000
categories: projects
excerpt: "Watching containers spin up and down can quickly become a chaotic experience for anyone managing a D..."
---

Watching containers spin up and down can quickly become a chaotic experience for anyone managing a Docker environment. It’s often difficult to grasp the overall health of your infrastructure, let alone pinpoint specific issues within individual containers. **System Stats** provides a straightforward solution by offering a concise, real-time overview of your Docker hosts, presenting critical container status and system metrics in an easily digestible format. This lightweight application operates as a single Python container, leveraging the Docker CLI to collect data and present it through an HTML-based frontend utilizing Server-Sent Events (SSE) for dynamic updates. It’s designed to give you immediate insight into your Docker deployments without requiring extensive configuration or complicated dashboards.

## Project Facts

- **Repository:** [docker-system-stats](https://github.com/nishadnyc/docker-system-stats)
- **About:** A tiny, live monitor for your Docker host — every container at a glance, a real-time console inside each one, zero dependencies.
- **Primary language:** Python

## Overview

The docker-system-stats project provides a concise, real-time view of your Docker environment, designed for immediate understanding. Typically, you’d use this project when you need a quick overview of what’s running on your Docker host – precisely what containers are active, their current CPU and memory usage, and their network activity. It’s a panel you open when you simply want to *see your server*. The project operates as a single, lightweight Python container, relying on the Docker CLI and standard library to gather data directly from the host and containers. This read-only approach ensures simplicity and avoids any potential risks associated with manipulating your Docker environment. It’s incredibly easy to deploy, utilizing Docker Compose and consuming a minimal amount of resources – around 20MB of RAM and minimal CPU – making it ideal for monitoring smaller deployments. This allows for a focused and efficient monitoring experience.

## Key Features

My project, docker-system-stats, provides a remarkably focused view of your Docker environment. Here are the core features that make it so effective:

*   **Live Dashboard:** You’ll immediately see every container as a card, displaying key information like CPU and memory usage with intuitive bars, alongside a summarized view of your host system’s vital stats. This dashboard automatically refreshes every 5 seconds, ensuring you always have the most up-to-date information.

*   **Real-time Console with Switchable Sources:** The console provides direct access to container activity. You can click on any container to open a console where you can view real-time HTTP traffic (parsed from container access logs), raw logs, live process information using `docker top`, or container events – all in a single, continuously updated stream.

*   **Console Controls:** The console isn't just a passive display; you have full control over it. Features include filtering by text, selecting the history depth (tail 100, 300, or 1000 lines), toggling timestamps, pausing the auto-scroll, and clearing the view, offering maximum flexibility for troubleshooting. This creates a truly dynamic and intuitive monitoring experience.

These features combined deliver a powerful, yet easy-to-use tool for understanding your Docker setup, and the project’s lightweight nature ensures minimal resource consumption.

## How It Works

My project operates as a single Python container that leverages the Docker CLI to gather information directly from your Docker host and containers. The core of the application resides in `app/server.py`, which acts as a standard-library Python HTTP server. It continuously executes Docker commands like `docker ps`, `docker stats`, `docker inspect`, and `docker top` using the Docker CLI, then proxies the resulting data streams to the browser via Server-Sent Events (SSE).

The data is collected via the Docker socket, a read-only approach designed to observe Docker data without modifying containers. A key component is the bind-mounted `/host/proc` directory, providing host system metrics directly. The frontend, `app/index.html`, handles the presentation of this data – the live dashboard, the real-time console, and the granular sidebar – using vanilla JavaScript. This minimizes complexity and ensures a lightweight footprint. The entire UI is contained within a single HTML file, avoiding the need for a build process or external dependencies. The application ultimately delivers a clear and concise overview of your Docker environment, updating dynamically in real-time.

## Use Cases

This project is incredibly useful for anyone managing Docker containers, regardless of their experience level. For developers, it provides immediate insight into the performance and status of their applications running within containers, allowing for quick troubleshooting and optimization. DevOps teams can leverage it to monitor the health of their entire containerized infrastructure, identifying bottlenecks and potential issues before they impact users. Furthermore, the real-time console is invaluable for examining container logs and processes directly, offering a detailed view into application behavior and debugging capabilities. Finally, the simple, lightweight design makes it perfect for resource-constrained environments or initial exploratory container deployments, offering a clear and focused view of your Docker environment.

## Getting Started

To quickly get System Stats up and running, simply clone the repository and use Docker Compose to build and start the application. First, clone the repository:

```bash
git clone https://github.com/nishadnyc/docker-system-stats.git
cd docker-system-stats
```

Next, build and run the application using Docker Compose:

```bash
docker compose up -d --build
```

This command will download the necessary images and start the container in detached mode. Once the container is running, you can access the live dashboard at `http://localhost:8095` in your web browser. To reach the panel from your local network, you can modify the `docker-compose.yml` file to map a different port, such as `100.x.y.z:8095:8095` using your Tailscale IP address.

## Conclusion

This lightweight monitor offers a clear, real-time view of your Docker environment, providing invaluable insights without adding complexity or significant resource overhead. It’s an ideal solution for developers and operations teams who need a simple, intuitive way to understand their container deployments, particularly where minimal intrusion is desired. By focusing on observation and delivering key metrics directly to your browser via Server-Sent Events, docker-system-stats is a powerful tool for anyone seeking clarity and efficiency within their Docker ecosystem.