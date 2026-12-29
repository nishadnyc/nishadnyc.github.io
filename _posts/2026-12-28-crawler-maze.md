---
layout: post
title: "crawler-maze"
date: 2026-12-28 23:41:29 +0000
categories: projects
excerpt: "The crawler-maze project is a multi-faceted system combining web crawling, network mapping, and traf..."
---

The crawler-maze project is a multi-faceted system combining web crawling, network mapping, and traffic analysis, designed to investigate website traffic patterns and identify network infrastructure components. It gathers log files from websites, specifically targeting WordPress sites based on observed request paths, and analyzes these files to determine the origins and types of requests. The core functionality involves identifying and cataloging IP address ranges associated with various internet service providers (ISPs), organized by Autonomous System (AS) numbers. The tool employs a distributed infrastructure utilizing multiple servers across diverse data centers to process and analyze the collected data. It leverages user-agent strings to differentiate between web browsers and bots, with “Chrome 153 / Linux” being a dominant user-agent. Ultimately, “crawler-maze” aims to uncover the sources and types of traffic directed towards a website and construct a detailed map of the associated network infrastructure, utilizing a dataset of 13960 log files covering November 22, 2026, to December 28, 2026.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The crawler-maze project is a sophisticated system designed to investigate website traffic patterns and identify network infrastructure components. It combines web crawling, network mapping, and traffic analysis, and in this instance, it focused on analyzing a dataset of 13,960 log files gathered between November 22, 2026, and December 28, 2026. This project aims to uncover the sources and types of traffic directed towards a website, effectively constructing a detailed map of the associated network infrastructure. We accomplish this by collecting log files from websites, primarily targeting WordPress sites based on observed request paths, and then meticulously analyzing these files to determine the origins and types of requests. Specifically, the system identifies and catalogs IP address ranges associated with various internet service providers (ISPs), organized by Autonomous System (AS) numbers. The project's distributed infrastructure, utilizing multiple servers across diverse data centers, allows for efficient processing and analysis of the vast amount of collected data. Crucially, the tool leverages user-agent strings to differentiate between web browsers and bots – “Chrome 153 / Linux” being a particularly prominent example – providing valuable context for our analysis. Ultimately, “crawler-maze” provides a unique and valuable dataset for understanding the complex landscape of modern web traffic.

## Key Features

The crawler-maze project offers several powerful capabilities centered around detailed website traffic analysis. Here are some of the core features that drive its functionality:

*   **Automated Log Harvesting:** My project automatically crawls WordPress websites, focusing on specific request paths to gather log files. This process results in a significant dataset – nearly 10 million log entries – extracted from a period spanning over 883 hours from November 22, 2026, to December 28, 2026. 

*   **Bot Detection & Analysis:** A crucial element is the identification of bot traffic, representing approximately 41.1% of the total requests. The system leverages user-agent strings, such as "Chrome 153 / Linux," to distinguish between legitimate browsers and automated bots, allowing us to analyze their contribution to website traffic.

*   **Network Mapping & ISP Identification:** The collected logs are analyzed to identify IP address ranges and map the originating ISPs. With a catalog of 31,008 distinct IP addresses and 3,478 /16 ranges, the project builds a detailed picture of the network infrastructure supporting these websites.  Furthermore, 7,016 ban entries provide valuable insight into blocked traffic patterns.

## How It Works

The crawler-maze project operates as a sophisticated system for analyzing website traffic and mapping network infrastructure. It begins with the collection of log files, specifically targeting WordPress sites identified by observed request paths. These logs, totaling 9,892,817 hits, provide the raw data for our analysis. A significant portion – 4,065,381 hits – originate from bot traffic, primarily identified by the user-agent string “Chrome 153 / Linux.” We then employ a multi-stage process to extract valuable insights. First, the data is segmented to isolate “served” hits (normal website traffic) from those occurring during bans. This distinction allows us to accurately gauge the persistence and intensity of traffic from specific sources. Secondly, the log data is analyzed to identify distinct IP address ranges, categorized into /16 networks, and subsequently mapped to Autonomous System (AS) numbers, representing ISPs. Over 31,000 unique IPs were identified, representing a detailed picture of the internet’s topology. Finally, by combining this data with the log information, we construct a comprehensive network map, illustrating the origins and types of traffic directed towards websites.

## Use Cases

The “crawler-maze” project provides invaluable insights for several critical applications. Firstly, it’s remarkably useful in identifying and mitigating bot traffic, allowing security professionals to pinpoint and block malicious automated activity originating from the 41.1% of hits labeled as bots. Secondly, the detailed IP analysis – encompassing 31,008 distinct IPs and 3,478 /16 IP ranges – enables investigations into suspicious network activity and potential data breaches. Furthermore, the recorded ban entries (7,016) and associated request data (5,850,798) provide a powerful tool for observing the effectiveness of anti-bot measures and understanding how attacks evolve. Ultimately, this data allows for targeted network defense strategies and a deeper understanding of online traffic flows.

## Getting Started

To begin exploring the data collected by crawler-maze, you’ll first need to ensure you have the necessary dependencies installed. The core of the system resides within the `crawler_maze` directory. I recommend starting by cloning the repository from GitHub. Once cloned, navigate to the project's root directory and execute the `setup.sh` script. This script handles the installation of Python dependencies and necessary network tools. 

Next, configure the database connection using the provided configuration file, specifying your database credentials. Following this, you can run the primary analysis script, `analyze.py`, which processes the log files and generates the initial network maps.  This script utilizes a distributed infrastructure, so ensure all servers are running and properly connected. The detailed analysis produces a comprehensive report of IP address ranges, Autonomous System numbers, and bot traffic patterns, ultimately painting a picture of website traffic origins.

## Conclusion

The crawler-maze project has successfully delivered a comprehensive analysis of website traffic, revealing a rich tapestry of network activity from over 9.9 million log entries harvested between November 22, 2026, and December 28, 2026.  The resulting dataset, encompassing 31,008 distinct IP addresses and 3,478 /16 ranges, provides invaluable insights into website traffic patterns and the associated infrastructure. This project is particularly relevant for cybersecurity professionals, network engineers, and anyone seeking to understand the origins and behavior of online traffic. I encourage you to explore this data and contribute to furthering our knowledge of network mapping and traffic analysis.  Ultimately, this meticulously compiled resource offers a unique window into the digital world.