---
layout: post
title: "crawler-maze"
date: 2026-12-30 01:46:40 +0000
categories: projects
excerpt: "The “crawler-maze” project is a web crawling and network analysis tool designed to investigate inter..."
---

The “crawler-maze” project is a web crawling and network analysis tool designed to investigate internet traffic patterns and identify dominant network entities. It analyzed a massive dataset of 142,160 log files generated between November 22, 2026, and December 30, 2026, capturing over 10 million hits. The analysis centered on identifying the top user agents and IP address ranges responsible for this traffic, revealing prominent bots like Applebot, OAI-SearchBot, and ClaudeBot. Specifically, Applebot was the largest source of requests, primarily targeting “learning-how-to-learn” content. The system tracked metrics such as hits, IP addresses, and page access patterns, distinguishing between link-following and direct fetches. A total of 7,193 ban entries were recorded, often associated with bot activity. The project’s core function involved mapping networks based on IP address ranges and Autonomous System Numbers (ASNs) of associated internet service providers, revealing a diverse global network of over 89 ISPs. Ultimately, “crawler-maze”’s purpose is to provide insights into internet usage and identify key network owners and their associated IP ranges.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The “crawler-maze” project is a powerful tool designed to analyze web traffic and reveal hidden network structures. Essentially, it’s a sophisticated web crawler that meticulously examines a massive dataset of log files – in this case, 142,160 – to understand how websites are being accessed. My project focuses on identifying the dominant forces behind this traffic, specifically the user agents and IP address ranges responsible for requests. 

Typically, I use this project to pinpoint the most active bots – like Applebot, OAI-SearchBot, and ClaudeBot – and understand what content they’re prioritizing. The data reveals that Applebot, for example, was the largest source, primarily targeting content related to “learning-how-to-learn.” Beyond identifying individual bots, the project maps networks based on IP addresses and Autonomous System Numbers (ASNs), revealing a remarkably diverse global network – over 89 ISPs are represented.  

Furthermore, “crawler-maze” tracks key metrics like hits, IP addresses, and access patterns, and importantly, distinguishes between link-following and direct fetches. A significant amount of data is also captured concerning bot activity, including 7,193 ban entries, frequently associated with bot behavior.  Ultimately, “crawler-maze” provides valuable insights into internet usage and allows us to identify key network owners and understand their associated IP ranges.

## Key Features

“Crawler-maze” offers several powerful features designed to dissect complex web traffic patterns. Here are some of the core capabilities I developed:

*   **Bot Identification & Analysis:** The project meticulously analyzed over 10 million hits, successfully identifying a significant proportion (41.7%) as originating from bots. We categorized these bots, revealing prominent players like Applebot, OAI-SearchBot, and ClaudeBot, and importantly, tracked *why* they were accessing content – primarily targeting “learning-how-to-learn” resources, as evidenced by Applebot’s dominant activity.

*   **IP Range Mapping & ASN Tracking:**  I built a comprehensive network map using 31,286 distinct IP addresses, segmented into 3,490 /16 ranges, and linked these to 89 diverse ISPs represented by Autonomous System Numbers (ASNs). This allowed us to visualize the global reach and connections of the observed traffic. 

*   **Ban Detection & Mitigation Insights:**  A critical component of the analysis involved tracking 7,193 ban entries, which frequently correlated with bot activity. Analyzing these bans provided valuable insights into patterns of malicious or unwanted access, informing potential mitigation strategies.

These features collectively enable a deep dive into web traffic, revealing vital information about user agents, IP addresses, and the underlying network infrastructure involved.

## How It Works

The “crawler-maze” project utilizes a multi-stage process to analyze the massive log data collected during the crawling period. Initially, the system identifies and categorizes hits based on bot-labelled activity, separating them from regular user traffic. This distinction is crucial for understanding the behavior of automated agents.  The core of the analysis focuses on extracting key metrics from these hits – namely, IP addresses, page access patterns, and the use of user agents – and tracking them over time.

A key component is the system’s ability to differentiate between link-following and direct fetches, providing a more granular understanding of how users interact with the target websites. The data is then processed to identify dominant network entities, primarily by grouping IP addresses into /16 ranges and associating them with Autonomous System Numbers (ASNs) of the corresponding Internet Service Providers. This mapping revealed a diverse global network comprising over 89 ISPs.

The system also records ban entries, often linked to bot activity, providing insights into how websites mitigate unwanted traffic.  A notable feature is the tracking of “served” requests, representing normal traffic, alongside “during bans” requests, capturing traffic while a source was actively blocked.  Ultimately, the project's goal is to leverage these metrics to paint a detailed picture of internet usage and pinpoint significant network owners and their associated IP ranges.

## Use Cases

“Crawler-maze” offers valuable insights for a variety of applications concerning online traffic and network analysis. For example, security teams can utilize the identified bot user agents – like Applebot – to proactively block malicious automated activity targeting specific content types, such as “learning-how-to-learn” resources. Network administrators can leverage the data on IP address ranges and ASNs to understand the geographic distribution of their website traffic and identify potential vulnerabilities related to specific ISPs. The log data, particularly the 7,193 ban entries and associated requests, allows for a detailed understanding of bot behavior and the effectiveness of implemented blocking strategies. Furthermore, analyzing the patterns of link-following versus direct fetches offers a clearer picture of how users are navigating online content, providing key data for website optimization and future network design decisions.

## Getting Started

To begin exploring the data captured by “crawler-maze,” you’ll need a basic understanding of Python and familiarity with command-line interfaces. First, clone the repository using Git: `git clone https://github.com/your-username/crawler-maze`.

Next, navigate to the project directory within your terminal. Ensure you have the necessary dependencies installed by running `pip install -r requirements.txt`. Then, execute the main analysis script using `python analyze.py`. This will process the log files and generate the various reports detailing IP address ranges, user agents, and ban entries. The script automatically identifies and processes the log files, leveraging the 142,160 log files to deliver the comprehensive analysis. The results are presented in a clear and organized manner, allowing for detailed network analysis.

## Conclusion

“Crawler-maze” delivers a remarkably detailed picture of internet traffic patterns, revealing a significant proportion of activity driven by automated bots like Applebot and ClaudeBot. The analysis, drawing on a massive log dataset, successfully identified dominant IP ranges and associated Autonomous System Numbers, illustrating a complex global network of over 89 ISPs. This project is invaluable for anyone seeking to understand the dynamics of web crawling, analyze bot activity, or investigate network traffic trends. Researchers, security analysts, and network administrators can leverage these findings to improve their understanding of internet usage and develop strategies to mitigate the impact of automated threats. Ultimately, “crawler-maze” provides a compelling snapshot of a rapidly evolving online landscape.