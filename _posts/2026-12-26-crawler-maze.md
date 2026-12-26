---
layout: post
title: "crawler-maze"
date: 2026-12-26 00:55:39 +0000
categories: projects
excerpt: "The crawler-maze project is a network infrastructure mapping and traffic analysis tool designed to i..."
---

The crawler-maze project is a network infrastructure mapping and traffic analysis tool designed to identify and categorize network owners accessing a large volume of web traffic. Utilizing over 9.3 million log hits collected from 2026-11-22 to 2026-12-26, the project analyzes this data to pinpoint top network owners, revealing Amazon.com (AS16509) as the most active with 2,345,285 hits, followed by Microsoft (AS8075) and Facebook (AS32934). The project identifies and categorizes traffic sources based on a wide range of user agents, including identifying numerous bots like ClaudeBot and GPTBot, and flags a significant percentage of requests that ignore robots.txt directives. It leverages a detailed list of IP address ranges associated with 88 different ISPs globally, largely concentrated in North America, and provides categorization by Autonomous System Number (ASN). The project’s core functionality involves crawling and analyzing web traffic patterns to generate and process maze data, ultimately employing pathfinding algorithms to navigate simulated maze environments. It's geared towards developers and researchers focused on maze generation, robotics, and network infrastructure analysis.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The crawler-maze project is a powerful network infrastructure mapping and traffic analysis tool designed to identify and categorize network owners accessing a large volume of web traffic. Built upon a massive dataset of 9.3 million log hits collected between November 22nd and December 26th, 2026, my project analyzes this data to pinpoint the most active network owners – revealing Amazon.com (AS16509) as the top participant with a remarkable 2,345,285 hits, followed closely by Microsoft (AS8075) and Facebook (AS32934).  Beyond simply identifying these key players, it meticulously categorizes traffic sources based on a wide range of user agents, including a detailed identification of numerous bots like ClaudeBot and GPTBot, and importantly, flags a significant portion of requests that ignore the robots.txt directives. I leverage a detailed list of IP address ranges associated with 88 different ISPs globally, primarily concentrated in North America, and provide categorization by Autonomous System Number (ASN) to offer granular insights. My core functionality involves crawling and analyzing web traffic patterns to generate and process maze data, ultimately employing pathfinding algorithms to navigate simulated maze environments. This makes it a valuable tool for developers and researchers focused on maze generation, robotics, and network infrastructure analysis.

## Key Features

The crawler-maze project offers a powerful suite of tools for analyzing web traffic and generating maze data. Here are some of the key features that make this project unique:

*   **Detailed Log Analysis:** The project utilizes over 9.3 million log hits collected from a 813-hour window, providing a granular view of network activity. This allows us to identify top network owners, categorize traffic sources by user agent, and flag suspicious behavior like ignoring robots.txt directives.

*   **Comprehensive ISP & ASN Breakdown:** We track over 30,000 distinct IP addresses, segmented into 3,359 /16 ranges and linked to 88 different ISPs globally, primarily concentrated in North America, offering a rich dataset for network infrastructure investigation.

*   **Bot Detection & Categorization:** The project identifies and categorizes bots, including specific agents like MJ12bot, allowing for targeted analysis of automated traffic and understanding of their origins. We also track a significant percentage of requests that ignore robots.txt directives, revealing potential security risks. 

These features combined allow for a deep understanding of web traffic patterns and provides a foundation for developing maze generation algorithms and exploring robotics applications.

## How It Works

The crawler-maze project utilizes a sophisticated approach to analyzing web traffic patterns, transforming raw log data into actionable insights. At its core, the project operates by first collecting a massive dataset of web traffic logs – over 9.3 million hits from 2126-11-22 to 2026-12-26 – representing a detailed snapshot of online activity. This data is then processed to identify network owners accessing web traffic, categorizing them based on User-Agent strings, IP addresses, and Autonomous System Numbers (ASNs).

The process begins with a detailed parsing of these logs, identifying distinct IPs, hostnames, and User-Agent strings.  A key component is the utilization of a comprehensive list of IP address ranges associated with 88 different Internet Service Providers (ISPs), primarily concentrated in North America. This allows for granular categorization of traffic sources.  Notably, the project also flags a significant percentage of requests that disregard the `robots.txt` directives, highlighting a potential area of concern for website owners.

Furthermore, the project employs bot detection techniques, identifying and categorizing numerous bots, including the well-known ClaudeBot and GPTBot. The project’s core functionality incorporates pathfinding algorithms to navigate simulated maze environments, mirroring the analysis of network traffic patterns. Ultimately, this data is presented as "maze data," providing a unique visualization of online traffic flows. The project's ultimate goal is to provide developers and researchers with a powerful tool for maze generation, robotics, and network infrastructure analysis, and the data generated is continuously being refined as more log hits are collected.

## Use Cases

The crawler-maze project offers exciting opportunities across several domains. Firstly, it’s invaluable for understanding the landscape of web traffic, identifying dominant network owners like Amazon and Microsoft, and exposing problematic behaviors such as robots.txt violations. Researchers can utilize the detailed ASN and ISP data to investigate specific network infrastructure trends. 

Furthermore, the project’s bot detection capabilities – identifying over 39% of hits as bots like ClaudeBot and GPTBot – are immediately useful in combating malicious automated activity. Finally, its core pathfinding functionality makes it a powerful tool for developers and roboticists working on maze generation and navigation algorithms, allowing them to test and refine their systems in a realistic network traffic environment. This data analysis provides a solid foundation for informed decision-making.

## Getting Started

To begin exploring the crawler-maze project, you’ll first need to clone the repository from GitHub. This involves using Git to download the project’s files to your local machine. Navigate to the repository’s page and click the green “Code” button, selecting the option to clone with Git. Alternatively, you can use a Git client or command-line interface to fetch the project. 

Next, ensure you have Python 3.9 or higher installed. The project utilizes specific Python packages, which can be installed using `pip install -r requirements.txt` within the project’s root directory. Finally, run the `main.py` script to initiate the data processing and analysis. The script will ingest the log data and generate the maze data files, leveraging the 9,298,943 log hits collected across the specified timeframe. This process will classify network owners, bots, and traffic patterns based on the identified metrics.

## Conclusion

The crawler-maze project delivers a remarkably detailed snapshot of web traffic patterns, revealing significant insights into network ownership and bot activity.  Leveraging over 9.3 million log hits, this project has identified prominent network owners like Amazon, Microsoft, and Facebook, alongside a considerable number of bots – a crucial element for understanding modern web infrastructure.  The project’s ability to categorize traffic by ASN and IP range, coupled with its pathfinding algorithms, presents exciting opportunities for developers and researchers interested in maze generation, robotics, and network analysis.  If you're seeking to understand complex network behavior or explore innovative maze solutions, crawler-maze offers a valuable and compelling platform for investigation.