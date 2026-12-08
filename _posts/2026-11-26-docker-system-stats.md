---
layout: post
title: "docker-system-stats"
date: 2026-11-26 10:08:35 +0000
categories: projects
excerpt: "I created docker-system-stats to provide a simple, real-time view of your Docker containers and host..."
---

I created docker-system-stats to provide a simple, real-time view of your Docker containers and host system without the complexity of traditional monitoring solutions. I built it because existing container dashboards were either too overwhelming or lacked depth, and I wanted a quick, glanceable status page—a panel you open when you just want to *see your server*. This project utilizes the Docker CLI and `/host/proc` bind mount to gather data, presenting it in a live dashboard and offering a real-time console with access to container logs, processes, and events. It’s designed to be lightweight, consuming approximately 20MB of RAM and minimal CPU, making it ideal for developers and system administrators needing an immediate understanding of their Docker environment. This project leverages Docker Compose for easy deployment and includes a pre-configured setup for CasaOS environments, and I believe it delivers exactly what it promises.

## Project Facts

- **Repository:** [docker-system-stats](https://github.com/nishadnyc/docker-system-stats)
- **About:** A tiny, live monitor for your Docker host — every container at a glance, a real-time console inside each one, zero dependencies.
- **Primary language:** Python

## Overview

The docker-system-stats project provides a remarkably simple and efficient way to monitor your Docker environment. My project delivers a live, real-time dashboard displaying key container and host system statistics, allowing you to quickly assess the health and performance of your containers without the complexity of traditional monitoring solutions. It’s designed for developers and system administrators who need a glanceable overview – you can see what’s running, what’s consuming resources, and what your containers are logging, all refreshed every 5 seconds. This lightweight application, consuming just 20MB of RAM, utilizes the Docker CLI and `/host/proc` bind mount to gather data and streams it to a web browser for a clean, interactive view. The intuitive design features a live dashboard, a real-time console with switchable data sources, and a detailed sidebar, making it ideal for quickly diagnosing issues and understanding your Docker environment. It’s a fantastic tool for ensuring your containers are operating smoothly, and it’s incredibly easy to deploy and use.

## Key Features

My project, `docker-system-stats`, provides a remarkably simple yet powerful way to monitor your Docker environment. Here are the key features that make it so valuable:

*   **Live Dashboard:** The core of the application is a dynamic dashboard, constantly updating every 5 seconds. This dashboard displays key container status information alongside a system summary, including CPU, memory, disk, network, and uptime. It gives you an immediate, visual overview of your Docker hosts.

*   **Real-Time Console with Flexible Sources:** Every container has its own interactive console accessible via HTTP Traffic, Logs, Processes, or Events.  You can instantly switch between viewing container logs, monitoring process activity (using `docker top`), or observing real-time Docker events – all within the same console.

*   **Detailed Side Panel:** A detailed sidebar provides granular insights into each container’s performance, including CPU and memory usage rates, network statistics, and a comprehensive list of PIDs, restart counts, and port details, giving you a deeper dive than just a dashboard.

These features work together to provide a concise, read-only monitoring solution perfect for developers and system administrators who need a quick glance at their Docker environments.

## How It Works

The `docker-system-stats` project operates as a lightweight, real-time monitoring tool leveraging the Docker CLI and host system information. The core of the application resides in `app/server.py`, a Python script built using the standard library. This script acts as an HTTP server, receiving requests from the browser and relaying data to display live container and host status.

The process begins with the `server.py` script utilizing the Docker CLI (specifically `docker ps`, `docker stats`, `docker inspect`, and `docker top`) to gather container information. Simultaneously, it reads host metrics from `/host/proc` via a bind mount – a critical feature that provides direct access to the host’s CPU, memory, and network statistics without requiring agents. This data is then streamed to the browser as Server-Sent Events (SSE) – a real-time communication protocol.

Furthermore, to provide detailed container insights, the application captures container logs and events via the `docker logs -f` and `docker events` commands, respectively, also streaming them to the browser as SSE. The `HTTP Traffic` view filters these streams, presenting a parsed log of container HTTP requests. The project is designed for simplicity, consuming minimal resources, and delivering a glanceable overview of your Docker environment, and ultimately the data is presented in a live, interactive dashboard.

## Use Cases

This project is incredibly useful for anyone managing Docker containers, whether you're a developer debugging issues or a system administrator monitoring overall host health. You can use it to quickly gain a real-time understanding of your container's resource usage – CPU and memory – allowing you to identify potential bottlenecks and optimize performance. Furthermore, the real-time console, with its ability to stream container logs, processes, and events via HTTP Traffic and other streams, is invaluable for debugging and troubleshooting. For example, you could quickly see exactly what a container is doing, examine its logs for errors, or monitor its process activity. The detailed sidebar provides an aggregated view of per-container metrics and host system statistics, offering a holistic perspective on your environment. Ultimately, it’s a fantastic tool for quickly assessing your Docker environment and resolving issues without needing complex monitoring setups, making it ideal for development environments and smaller deployments.

## Getting Started

To get System Stats up and running, you’ll need a Linux host with Docker and Docker Compose installed. The installation process is simple and quick. First, clone the project repository:

```bash
git clone https://github.com/nishadnyc/docker-system-stats.git
cd docker-system-stats
```

Next, use Docker Compose to build and start the application. This command will create and run the necessary containers:

```bash
docker compose up -d --build
```

This will download the necessary images and start the application in detached mode. Finally, open your web browser and navigate to `http://localhost:8095` to view the live monitoring dashboard. You can also easily deploy this application within a CasaOS environment; simply copy the `docker-compose.casaos.yml` file, adjust the data paths as necessary, and run `docker compose up -d --build` to install it. This provides a streamlined setup for CasaOS users.

## Conclusion

The docker-system-stats project delivers a remarkably simple and effective way to gain a quick understanding of your Docker environment, offering a live dashboard and detailed container console – a true panel you open when you just want to *see your server*. It’s a fantastic tool for developers and system administrators seeking immediate insight without the overhead of complex monitoring solutions. With zero dependencies and minimal resource usage, this lightweight application provides a valuable, glanceable view of your containers and host system, making it ideal for environments where rapid assessment is key.