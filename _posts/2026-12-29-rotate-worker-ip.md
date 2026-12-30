---
layout: post
title: "rotate-worker-ip"
date: 2026-12-29 10:13:00 +0000
categories: projects
excerpt: "Many Docker setups face a significant challenge: when you spawn a container to perform a task, it in..."
---

Many Docker setups face a significant challenge: when you spawn a container to perform a task, it inevitably shares the host machine’s IP address, leading to conflicts and potential security vulnerabilities. This shared IP creates issues when multiple workers need unique public addresses to operate reliably. The core problem lies in the inherent limitations of Docker containers utilizing a single host’s IP, which can disrupt workflows and introduce unexpected complications. 

This project addresses this specific need by ensuring each disposable worker receives a fresh, distinct public IP before executing its assigned task. The system meticulously manages a pool of proxies – encompassing free proxies, VPN Gate relays, and, in a planned future, paid VPN servers – dynamically selecting and utilizing a new IP for each worker instance. The process is designed for reliability and security, incorporating verification steps to guarantee each worker’s IP is genuinely unique and distinct from the host and previously utilized IPs, ensuring a clean and secure execution environment.

## Project Facts

- **Repository:** [rotate-worker-ip](https://github.com/nishadnyc/rotate-worker-ip)
- **About:** One unique public IP per disposable worker container: free proxy pool / VPN Gate rotation, plus a plug-and-play get-proxy.sh that hands the next verified proxy to your own spawner as JSON
- **Primary language:** Shell

## Overview

The `rotate-worker-ip` project addresses a critical challenge in deploying applications using Docker: the inherent conflict of shared host IP addresses. My project’s core purpose is to guarantee each spawned worker container receives a uniquely assigned public IP address, eliminating conflicts and bolstering security. Typically, users integrate the `spawn-worker.sh` scripts and associated Docker Compose files into their existing agent or backend systems. 

The process is remarkably simple: a fresh proxy – selected dynamically from a pool of free proxies, University of Tsukuba’s VPN Gate relays, or (in the future) paid VPN servers – is used to launch the disposable worker. Crucially, before any job execution, we rigorously verify the worker’s IP against a tracked list, ensuring absolute uniqueness. The worker performs its task, logs the execution details, and then automatically terminates, leaving no lingering traces. 

This approach is particularly valuable for scenarios demanding consistent, isolated IP addresses, such as running automated tests, performing data collection, or deploying applications requiring a stable public endpoint. The system’s modular design – with the `get-proxy.sh` script handling proxy acquisition – allows seamless integration into diverse environments. Ultimately, this project delivers a robust and reliable solution for consistent public IP management within Dockerized environments.

## Key Features

My project provides a robust solution for ensuring each disposable worker container receives a unique public IP address, addressing the limitations of traditional Docker setups. Here’s a breakdown of the core features:

*   **Dynamic IP Provisioning:** The `./get-proxy.sh` script dynamically selects a fresh proxy – whether it’s a free proxy, a VPN Gate relay, or a paid VPN server – ensuring each worker starts with a distinct IP. This selection process is managed by the `proxies.txt` and `proxies.live.txt` files, providing a continuously updated pool of available proxies.

*   **Pre-Job IP Verification:** Before any job execution, the system meticulously verifies that the worker’s public IP is unique, differing from both the host IP and all previously used IPs recorded in the `used-ips.log` file. This verification step prevents IP conflicts and ensures reliable job execution.

*   **Disposable Container Lifecycle:**  A crucial element of my design is the complete destruction of the worker container upon job completion, eliminating lingering files and preventing IP conflicts. This ensures a clean slate for subsequent runs, further reinforcing the unique IP guarantee.

These features combine to deliver a reliable and secure solution for agents and backends needing consistent public IPs for their worker containers.

## How It Works

The `rotate-worker-ip` project employs a modular approach to dynamically generate unique public IPs for disposable worker containers. The core process begins with the `get-proxy.sh` script, which fetches a suitable proxy – either a free proxy, a VPN Gate relay, or a paid VPN server – and delivers this information as JSON to the spawner. The spawner then initiates a Docker container using this proxy, ensuring that the worker is destroyed upon job completion and preventing IP conflicts. Crucially, before any job execution, a verification step confirms the worker's public IP is distinct from the host and all previously logged IPs, tracked in `used-ips.log`. The project currently supports three operational modes, with the VPN Gate mode utilizing free, volunteer relays from the University of Tsukuba’s VPN Gate network, offering a full OpenVPN tunnel. The paid-VPN mode, utilizing Gluetun credentials, remains unverified. The entire process is designed to ensure a consistently unique public IP for agents and backend systems needing disposable workers, leveraging a residential internet connection for reliable proxy availability, and emphasizing container destruction to maintain a clean environment.

## Use Cases

This project is ideal for situations where you need a consistent, unique public IP address for your workers, particularly in scenarios where sharing a host’s IP presents conflicts or security challenges. For example, you might use it for running automated tests that require a distinct IP to avoid interference with your local network. Another common use case is for executing tasks that necessitate a temporary, reliable public connection, such as web scraping or data collection. The project's modular design, with its flexible modes – free proxy, VPN Gate, or paid VPN – provides adaptability to various operational needs. Specifically, the VPN Gate mode is well-suited for applications needing a secure, obfuscated connection without the overhead of managing a paid VPN account. Finally, the paid VPN mode offers a robust solution when a dedicated, high-quality proxy is required, providing a consistent and reliable public IP for critical operations.

## Getting Started

To get started with rotate-worker-ip, you’ll need a few things. First, ensure you have `bash` and `curl` installed on the host machine where you intend to run the script – this must be the same host that spawns your worker containers. Secondly, and critically, you need a residential internet connection for reliable proxy availability; datacenter IPs frequently result in timeouts. Finally, note that the `get-proxy.sh` script itself doesn't require Docker, but your worker spawning process *does* – Docker is essential for running the worker containers themselves.

Once you have these prerequisites, you can begin using the project. To initiate a single worker run, simply execute `./spawn-worker.sh --mode vpngate --job "curl -s https://example.com"`. For paid-VPN mode, use `./spawn-worker.sh --mode vpn --country NL --job "curl -s https://ifconfig.me" or `./spawn-worker.sh --mode vpn --country random --job "..."`. You can adjust the retry and relay counts using the `--retries N` and `--relays N` flags, respectively, for proxy mode. The project is designed for use as a backend component, integrating into existing systems rather than being a standalone tool. The goal is to consistently obtain a unique public IP for your worker agents, benefiting from the plug-and-play module and the reliability of a residential internet connection.

## Conclusion

This project provides a robust and automated solution for consistently securing unique public IPs for worker containers, eliminating the inherent conflicts and security vulnerabilities associated with shared host IPs. It’s ideal for developers and system administrators seeking a reliable method for running isolated jobs with verifiable IP addresses, particularly those relying on dynamic proxy services. By automating the selection, setup, and teardown of disposable worker containers, this tool simplifies complex networking configurations and guarantees a clean slate for each execution. With its adaptable operational modes – proxy, VPN Gate, or paid-VPN – and plug-and-play architecture, this project offers a versatile and practical solution for applications demanding consistent, unique IP addresses.