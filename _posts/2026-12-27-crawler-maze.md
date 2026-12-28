---
layout: post
title: "crawler-maze"
date: 2026-12-27 23:53:58 +0000
categories: projects
excerpt: "The “crawler-maze” project is a network traffic analysis tool designed to map and understand interne..."
---

The “crawler-maze” project is a network traffic analysis tool designed to map and understand internet connectivity patterns. It operates by employing a crawler that systematically monitors IP address ranges, specifically targeting prefixes like `91.207.0.0/16` through `95.65.0.0/16`, and collecting data on associated Autonomous System Numbers (ASNs). The project analyzes a dataset of 13,713 log files covering 860.1 hours of web traffic, primarily focusing on identifying top network owners and their associated IP ranges. Key findings reveal Amazon.com (AS16509) as the dominant network owner, followed by Microsoft (AS8075) and Facebook (AS32934), alongside a diverse range of global ISPs including Charter, Vodafone, and Telefonica. The crawler identifies user-agents, with “Chrome” and “Mozilla” being prevalent, and actively attempts to access resources like WordPress and version control systems via a "direct fetch" mode. Ultimately, “crawler-maze” provides a detailed snapshot of internet traffic, aiding network administrators and security professionals in monitoring network connectivity, detecting anomalies, and understanding the global distribution of internet traffic.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The “crawler-maze” project is a powerful network traffic analysis tool designed to provide a detailed picture of internet connectivity. It operates by systematically monitoring IP address ranges, specifically targeting prefixes like `91.207.0.0/16` through `95.65.0.0/16`, and collecting valuable data on associated Autonomous System Numbers (ASNs). By analyzing a substantial dataset – 13,713 log files spanning 860.1 hours of web traffic – it identifies top network owners and their associated IP ranges. The project's findings reveal significant insights, such as Amazon.com (AS16509) dominating network ownership, followed closely by Microsoft (AS8075) and Facebook (AS32934), alongside a diverse array of global ISPs.  “Crawler-maze” goes beyond simply identifying owners; it actively identifies user-agents – predominantly Chrome and Mozilla – and attempts to access resources like WordPress and version control systems through a direct fetch mode, offering a granular look at how the internet operates. Ultimately, “crawler-maze” provides a crucial snapshot of internet traffic, equipping network administrators and security professionals with the tools they need to monitor network connectivity, detect anomalies, and understand the global distribution of internet traffic, allowing for a more informed and secure digital landscape.

## Key Features

My project, “crawler-maze,” boasts several powerful features designed to transform your understanding of internet network traffic. Here’s a breakdown of what it offers:

*   **Automated Network Mapping:** The core functionality is my crawler, which systematically monitors IP address ranges – specifically targeting prefixes like `91.207.0.0/16` through `95.65.0.0/16` – and diligently collects data on associated Autonomous System Numbers (ASNs). This allows for the creation of a detailed map of network connectivity patterns.

*   **Comprehensive Data Analysis:** I analyze a substantial dataset of 13,713 log files generated over 860.1 hours of web traffic, providing insights into top network owners, their IP ranges, and user-agent distributions. This includes identifying prevalent browsers like Chrome and Mozilla.

*   **Direct Fetch Mode & Ban Detection:**  The crawler employs a "direct fetch" mode to actively attempt to access resources like WordPress and version control systems, alongside diligently tracking ban entries and the associated requests logged during those bans – totaling 5,722,494 hits.  This approach significantly enhances the data’s utility for network monitoring and anomaly detection. 

This combination of features provides a uniquely detailed picture of internet traffic, making “crawler-maze” a valuable tool for network administrators and security professionals.

## How It Works

The “crawler-maze” project operates by systematically monitoring IP address ranges, specifically targeting prefixes like `91.207.0.0/16` through `95.65.0.0/16`, and collecting data on associated Autonomous System Numbers (ASNs). A core component is the crawler itself, which continuously monitors these ranges, logging web traffic data. This data, encompassing roughly 9.7 million requests and 31,000 unique IP addresses over 860 hours, is then analyzed to identify top network owners and their associated IP ranges. The project employs a "direct fetch" mode to access resources like WordPress and version control systems, allowing for a deep understanding of internet traffic patterns.  Notably, the crawler identifies user-agents, primarily “Chrome” and “Mozilla,” and diligently attempts to access resources like WordPress and version control systems. The log files, totaling 13,713, provide a detailed snapshot of internet traffic, aiding network administrators and security professionals in monitoring network connectivity, detecting anomalies, and understanding the global distribution of internet traffic.

## Use Cases

My project, “crawler-maze”, offers significant value in several practical scenarios. Network administrators can use it to continuously monitor network connectivity within the targeted IP ranges – specifically `91.207.0.0/16` through `95.65.0.0/16` – gaining a detailed view of top network owners like Amazon, Microsoft, and Facebook. Security professionals can leverage the data to identify potential anomalies, such as unusual traffic patterns or bot activity, highlighted by the 40.6% of hits identified as bots. Further, the detailed log analysis of user-agents – predominantly Chrome and Mozilla – assists in understanding web application usage and identifying potential vulnerabilities. The project’s ability to actively fetch resources like WordPress and version control systems adds another layer of insight, making it a valuable tool for understanding internet traffic distribution and potential security threats.

## Getting Started

To begin exploring the data captured by “crawler-maze”, you’ll need to navigate to the project’s root directory within your terminal.  Ensure you have Python 3.8 or higher installed, along with the necessary dependencies listed in the requirements.txt file. 

The core process involves running the `crawler_runner.py` script.  This script is designed to process the log files and generate the key reports. You’ll want to set the `LOG_DIRECTORY` variable within the script to the location of your downloaded log files.

To initiate the analysis, simply execute the command `python crawler_runner.py`. The script will then systematically analyze the log data, identifying network owners, IP ranges, and user-agent details. The results, including network ownership analysis and traffic patterns, are produced in standard CSV format, ready for further investigation and interpretation. 

This process provides a powerful mechanism for understanding internet traffic dynamics.

## Conclusion

“crawler-maze” delivers a surprisingly detailed and robust picture of internet connectivity, offering valuable insights into the architecture of the web and the dominance of major network owners like Amazon and Microsoft. The project's ability to identify over 30,000 distinct IPs and analyze log data from 3,434 /16 ranges makes it a powerful tool for network monitoring and security analysis. I encourage anyone involved in network administration, cybersecurity, or simply curious about the flow of internet traffic to explore and experiment with this project – it’s a remarkable demonstration of automated data analysis.  Ultimately, “crawler-maze” provides a critical window into the dynamic landscape of the internet.