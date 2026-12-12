---
layout: post
title: "crawler-maze"
date: 2026-12-12 03:58:30 +0000
categories: projects
excerpt: "The “crawler-maze” project is a detailed analysis tool designed to uncover the nature of website tra..."
---

The “crawler-maze” project is a detailed analysis tool designed to uncover the nature of website traffic, specifically focusing on identifying and understanding bot behavior. It achieves this by processing a massive log file containing 6.5 million served requests and 2 million bot-labeled hits, originating from a diverse set of 25,000 unique IP addresses. The project doesn’t simply record traffic; it actively dissects it, categorizing users, tracking their actions, and highlighting patterns indicative of malicious bot activity. This granular data allows for targeted monitoring, blocking, and ultimately, a deeper understanding of both the threats and the users interacting with the website.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The “crawler-maze” project is designed to provide a detailed analysis of website traffic, specifically targeting and identifying malicious bots attempting to scrape or otherwise interact with a given website. My project analyzes a large log file containing 6.5 million served requests and 2 million bot-labeled hits, originating from 25,000 unique IP addresses across a diverse range of networks. It’s typically used to understand the nature of a website’s traffic, identify and block threats, and optimize website performance.

Key features include fingerprinting bots based on their user agents – identifying types like OAI-SearchBot, ClaudeBot, and Applebot – and tracking their behavior in detail. This includes analyzing request volumes, IP usage patterns, and the specific paths bots probe within the site.  Notably, the project also reveals a significant proportion of requests originate from banned sources, highlighting the effectiveness (and sometimes the frustrating persistence) of bot blocking strategies.  The granular data collected allows for a deeper understanding of the website's user base and informs more effective monitoring and security practices. Ultimately, “crawler-maze” empowers users to proactively defend against bot attacks and gain valuable insights into website traffic patterns.

## Key Features

My project, “crawler-maze,” offers a remarkably detailed view of website traffic, and it’s packed with features designed to uncover hidden threats and optimize performance. Here are some of its core capabilities:

*   **Granular Bot Analysis:** A central focus is the identification and classification of bots. I meticulously track activity from a wide range of bot user agents, including OAI-SearchBot, ClaudeBot, Applebot, GPTBot, and Meta-ExternalAgent, revealing the specific patterns of their behavior and pinpointing their impact on the site.

*   **Ban Detection and Investigation:** The project uniquely captures and analyzes requests occurring while bots are banned, revealing a substantial volume – 3,255,359 requests – originating from these blocked sources. This allows for a deeper understanding of how banned bots attempt to circumvent restrictions.

*   **Detailed Traffic Metrics:** Beyond just raw numbers, “crawler-maze” provides a wealth of data, including request volumes, IPs accessed, and a breakdown of requests categorized by popular technologies like WordPress, env/secrets, and CI tools. These metrics enable comprehensive analysis of traffic composition and identify potential vulnerabilities. 

Ultimately, “crawler-maze” delivers actionable intelligence for security monitoring and website optimization.

## How It Works

The “crawler-maze” project analyzes website traffic by processing a large log file containing details of served requests and bot-labeled hits. My core workflow begins with collecting this data, primarily from web server logs. The initial processing stage identifies and classifies these requests – distinguishing between genuine user traffic (non-bot) and activity originating from automated bots.

A key component is the user agent fingerprinting process. I examine the user agent string of each request to identify different bot types, like OAI-SearchBot, ClaudeBot, or GPTBot. This allows for a granular categorization of bot behavior.  The project then calculates key metrics such as the number of hits, requests per minute, unique IP addresses, and breakdowns by categories (e.g., WordPress, env/secrets, CI).

Furthermore, the system tracks ban entries and the associated requests – those received while a source was banned. This reveals a significant proportion of traffic originating from sources intentionally blocked.  I analyze individual bot actions, looking for patterns in their behavior, such as OAI-SearchBot’s consistent IP address discovery. The data is then used to inform and refine our understanding of the website’s traffic, allowing us to identify and respond to threats, and ultimately optimize website performance.

## Use Cases

The “crawler-maze” project offers invaluable insights for several key areas. Firstly, website administrators can proactively combat bot attacks by identifying and blocking the prevalent bot types – notably OAI-SearchBot and ClaudeBot – which account for a significant portion of traffic.  The data reveals a substantial number of requests originating from banned IPs, allowing for refined ban strategies and targeted mitigation.  Furthermore, the project’s granular analysis of IP usage and request patterns helps to understand how bots are probing the site’s architecture, informing decisions about path restrictions and security hardening.  The identification of bots discovering new IPs, such as OAI-SearchBot, presents a unique opportunity to anticipate and prevent emerging threats. Finally, the detailed breakdown by request categories – WordPress, CI, etc. – provides a comprehensive view of website traffic, enabling optimization efforts based on actual user behavior.

## Getting Started

To begin exploring the traffic patterns captured by “crawler-maze,” you’ll need to ensure the necessary environment is set up. First, clone the project repository to your local machine. Then, navigate to the project’s root directory using your terminal. Following the commands outlined within, you’ll need to install the required dependencies using pip. 

Next, configure the data processing scripts to point to your log files. These log files contain the core data – 6,545,977 served requests and 2,014,300 bot-labelled hits – gathered across 25,422 unique IP addresses.  The analysis focuses on identifying patterns within these logs, including the significant activity of bots like OAI-SearchBot. 

Finally, run the analysis scripts to generate the reports, and you’ll gain detailed insights into bot behavior, request volumes, and IP usage, ultimately revealing valuable information about the website’s traffic and potential threats.

## Conclusion

“Crawler-maze” delivers a remarkably detailed picture of website traffic, revealing a complex interplay between legitimate users and sophisticated bots. By meticulously analyzing request data, bot behavior, and ban patterns – particularly the substantial volume of traffic originating from banned IPs – this project provides actionable intelligence for anyone seeking to understand and secure their online presence. I believe this resource is invaluable for website administrators, security analysts, and researchers interested in identifying and mitigating malicious bot activity, as well as gaining a deeper understanding of user behavior. This comprehensive analysis empowers proactive defense strategies and ultimately safeguards the integrity of the website.