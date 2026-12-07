---
layout: post
title: "docker-system-stats"
date: 2026-11-26 10:08:35 +0000
categories: projects
excerpt: "System Stats: A Real-Time Docker Host Monitor This document details the design and functionality of..."
---

## System Stats: A Real-Time Docker Host Monitor

This document details the design and functionality of System Stats, a lightweight tool for monitoring your Docker host environment. It provides a live dashboard view of all running containers, alongside detailed system metrics and access to container console logs, offering a quick and intuitive way to assess server health. 

### Overview

System Stats is a single-container application designed to provide a concise, real-time overview of your Docker environment. It’s built with a focus on efficiency, using minimal resources while delivering crucial information. The application relies entirely on standard library Python and the Docker CLI, resulting in a very small footprint – approximately 20 MB of RAM and minimal CPU usage.  It's a read-only application, designed solely to observe the status and performance of your containers and host. 

### Key Features

*   **Live Dashboard:** The core functionality is a dynamically updating dashboard displaying each container as a card. These cards show critical status information, including CPU and memory utilization represented through bars, along with live network rates. The dashboard refreshes every five seconds, ensuring a constantly updated view.
*   **Container Console:** Clicking on any container opens a dedicated console. This console provides access to a live HTTP Traffic stream, parsed from the container’s access logs. Alternatively, you can switch the console to display raw log streams, process information (using `docker top`), or events (start, stop, restart, die).
*   **Console Controls:** This console includes a range of controls to refine the displayed data. Users can filter lines by text, adjust the amount of history displayed (tailing 100, 300, or 1000 lines), toggle timestamp visibility, pause the automatic scrolling, and clear the current view.
*   **Live Detail Sidebar:**  A sidebar provides granular, per-container information, including CPU, memory, network (input/output rates), disk I/O, the number of processes, restart counts, and port configurations. This sidebar also displays host-level summaries, updating every two seconds.
*   **Lightweight Design:**  The application’s minimal footprint makes it ideal for resource-constrained environments.

### Potential Use Cases

System Stats is particularly well-suited for scenarios where quick, at-a-glance insight into container health is needed. This includes:

*   **DevOps Monitoring:** Quickly identifying performance bottlenecks or unhealthy containers during development and deployment cycles.
*   **Troubleshooting:** Examining container logs in real-time to diagnose issues and understand application behavior.
*   **Resource Management:**  Monitoring CPU, memory, and network usage to optimize container resource allocation.
*   **Simple Server Health Checks:** Offering a simple, easy-to-understand status overview of your Docker host. 

### Quick Start

The application requires a Linux host with Docker and Docker Compose installed. The following steps provide a basic setup:

1.  Clone the repository: `git clone https://github.com/nishadnyc/docker-system-stats.git`
2.  Navigate to the project directory: `cd docker-system-stats`
3.  Build and start the application: `docker compose up -d --build`
4.  Access the dashboard in your web browser: `http://localhost:8095`

You can configure the application to be accessible from a local network or a VPN service like Tailscale by modifying the `docker-compose.yml` file. 

### CasaOS / ReCasaOS Integration

A pre-configured `docker-compose.casaos.yml` file is included, streamlining the deployment process for CasaOS or ReCasaOS environments. Simply copy this file to `docker-compose.yml` and adjust the data paths as needed. 

### How It Works

The system utilizes a standard HTTP server ( `app/server.py`) running in Python. This server interacts with the Docker daemon via the Docker CLI and reads host-level metrics from `/host/proc` (read-only, using a bind mount). The server then proxies the data to the browser as Server-Sent Events (SSE) streams.  The UI (`app/index.html`) is a simple, single-file HTML page with vanilla JavaScript, eliminating the need for complex build processes or frameworks. 

### Configuration

| Setting            | Value                                  |
| ------------------ | -------------------------------------- |
| Port inside container | 8095 (default)                         |
| Published address/port | 127.0.0.1:8095 (default)              |
| Dashboard refresh   | 5 seconds (default)                    |
| Detail refresh      | 2 seconds (default)                    |

### Security Considerations

The application mounts the Docker socket to read container and host metrics. Due to the power of this socket, it’s crucial to restrict access. It should *never* be exposed directly to untrusted networks. Binding it to localhost or a private network (like Tailscale or WireGuard) is highly recommended. The application intentionally lacks built-in authentication, relying on the bind address as the primary security boundary. All mounts except the Docker socket are read-only, preventing any unauthorized modification of the host or container environments.
