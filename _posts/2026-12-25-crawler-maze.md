---
layout: post
title: "crawler-maze"
date: 2026-12-25 15:43:50 +0000
categories: projects
excerpt: "The “crawler-maze” project is a network traffic analysis tool designed to investigate web traffic pa..."
---

The “crawler-maze” project is a network traffic analysis tool designed to investigate web traffic patterns and identify bot activity on a website. It leverages a dataset of 13,048 log files spanning from November 22, 2026, to December 25, 2026, to generate detailed insights into user traffic sources. The analysis primarily focuses on identifying and categorizing bots based on their user agents, revealing prominent bot types like OAI-SearchBot, Applebot, ClaudeBot, and GPTBot, alongside significant traffic from major network owners. Key findings include a substantial volume of legitimate user traffic (60.4%), a concentration of traffic from specific hostnames, notably `nishad.top`, and a notable percentage of direct fetches bypassing links. The project identifies top network owners, including Amazon, Microsoft, Facebook, Apple, and Google, each contributing a large number of requests. Data analysis incorporates metrics like IP address usage and request rates, highlighting anomalies and potential security concerns. The project’s methodology relies heavily on the MaxMind GeoLite2-ASN database for IP geolocation and vendor identification, allowing for a granular understanding of network traffic origins. Ultimately, “crawler-maze” is intended to provide a comprehensive overview of website traffic, specifically targeting bot detection and network behavior analysis.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The “crawler-maze” project is a powerful tool designed to analyze web traffic and identify bot activity on a website. Built from a substantial dataset of 13,048 log files, this project provides detailed insights into user traffic sources, allowing for a deeper understanding of how a website is being accessed. Essentially, it’s a sophisticated investigation tool for uncovering automated activity. 

Typically, “crawler-maze” is used to pinpoint the types of bots interacting with a website – identifying them by their user agents, like OAI-SearchBot or ClaudeBot – and understanding the volume of traffic they generate. The project also reveals significant traffic originating from major network owners, providing a broad overview of the network landscape influencing the site. 

Key findings from the analysis include a substantial percentage of legitimate user traffic (60.4%) alongside notable concentrations of traffic from specific hostnames, notably `nishad.top`. The project also highlights a considerable portion of direct fetches, indicating users accessing content directly rather than through links. Ultimately, “crawler-maze” offers a comprehensive toolkit for bot detection and network behavior analysis, providing valuable information for website security and performance monitoring.

## Key Features

Here’s a breakdown of the core functionalities within “crawler-maze”:

*   **Detailed Bot Identification:** The project meticulously analyzes log files to identify and categorize bots, recognizing prominent types like OAI-SearchBot and ClaudeBot.  We’ve identified over 3.6 million bot-labelled hits, representing 39.6% of all traffic analyzed. This detailed categorization relies on user agent analysis and allows us to understand the composition of the website’s traffic.

*   **Network Owner Analysis:** “crawler-maze” leverages the MaxMind GeoLite2-ASN database to pinpoint the top network owners contributing to the traffic – including Amazon, Microsoft, Facebook, and Google – providing a granular view of traffic origins.  This allows for robust identification of major internet infrastructure players.

*   **Traffic Pattern Investigation:**  The analysis uncovers fascinating traffic patterns, revealing a surprising 100% of requests were direct fetches, bypassing standard links, alongside a high volume of requests from specific hostnames like `nishad.top`. This unique approach to data analysis offers valuable insights into user behavior and potential vulnerabilities. 

These features collectively enable a comprehensive understanding of website traffic and bot activity, ultimately contributing to improved security monitoring and network behavior analysis.

## How It Works

The “crawler-maze” project analyzes web traffic by processing a dataset of 13,048 log files collected between November 22, 2026, and December 25, 2026. The core of the project involves parsing these logs to identify and categorize network traffic, primarily focusing on distinguishing between legitimate user traffic and bot activity.

The process begins with importing the log data. The system then employs a series of filters to isolate potential bot traffic based on user agent strings – identifying known bots like OAI-SearchBot, Applebot, ClaudeBot, and GPTBot.  The project utilizes a MaxMind GeoLite2-ASN database to geolocate IP addresses, enriching the analysis with information about network owners.  Significant traffic is then categorized based on various metrics, including IP address usage, request rates, and the frequency of bans.

Notably, the project identifies a substantial volume of legitimate user traffic – 60.4% – alongside a concentration of traffic originating from specific hostnames, such as `nishad.top`. A noteworthy percentage of requests bypass link navigation and utilize direct fetches. The project further identifies key network owners contributing to traffic, including Amazon, Microsoft, Facebook, Apple, and Google. This data analysis, incorporating metrics and anomaly detection, aims to provide a comprehensive overview of website traffic and identify potential security concerns, offering valuable insights into network behavior and bot activity.

## Use Cases

The “crawler-maze” project offers powerful insights for several critical applications. Primarily, it’s invaluable for website administrators seeking to proactively combat bot activity. Identifying bot types like OAI-SearchBot allows for targeted blocking strategies, minimizing scraping and resource consumption.  Furthermore, analyzing the significant traffic from network owners such as Amazon and Google helps assess potential vulnerabilities and optimize network performance. Monitoring the high volume of direct fetches reveals opportunities to improve link usage and reduce unnecessary requests.  The detailed IP geolocation data, driven by the MaxMind GeoLite2-ASN database, enables security teams to investigate suspicious traffic patterns and quickly identify threats originating from specific locations. Ultimately, this project’s data empowers a robust defense against malicious bot traffic and promotes a secure online environment.

## Getting Started

To begin analyzing your web traffic with “crawler-maze,” you’ll need to clone the repository and install the necessary dependencies. First, navigate to the project’s root directory in your terminal and run `git clone https://github.com/your-username/crawler-maze`. Then, install the required Python packages using `pip install -r requirements.txt`. 

Next, configure the MaxMind GeoLite2-ASN database. Download the database from MaxMind’s website, unpack it, and place the relevant files into the appropriate directory within the project.  Finally, run the analysis script using `python analyze.py`. This will process the log data and generate the various reports.  Ensure you have sufficient disk space for the generated outputs, which can be substantial. The analysis will produce detailed reports identifying bot types, network owners, and other critical traffic patterns.

## Conclusion

“Crawler-maze” delivers a surprisingly detailed picture of web traffic, revealing valuable insights into bot activity and network behavior. By analyzing a rich dataset of over 9 million log hits, the project successfully identifies key bot types, prominent network owners, and concerning anomalies like direct fetches and concentrated traffic from specific hostnames. This analysis is particularly useful for security professionals, network administrators, and anyone seeking to understand the complex landscape of web traffic.  I believe this project offers a powerful starting point for further investigation into online traffic patterns and ultimately, strengthens our ability to protect websites from malicious bots.  Ultimately, “crawler-maze” provides a solid foundation for bot detection and network analysis endeavors.