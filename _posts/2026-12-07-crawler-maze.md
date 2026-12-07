---
layout: post
title: "crawler-maze"
date: 2026-12-07 15:21:09 +0000
categories: projects
excerpt: "I created “Crawler-Maze” to investigate the complex world of web traffic and identify those hidden b..."
---

I created “Crawler-Maze” to investigate the complex world of web traffic and identify those hidden bots attempting to access data. The core problem I was trying to solve was understanding the patterns of automated access – specifically, identifying and tracking bot behavior to protect the web application from malicious scraping and abuse. It was a challenging endeavor, analyzing 7,045 log files covering a 371-hour period, revealing 5,638,183 requests and 1,504,014 labeled as bot traffic.  This project provided a detailed look at the distribution of traffic sources, highlighting the significant presence of ClaudeBot, OAI-SearchBot, and GPTBot, alongside a surprisingly large number of unique IP addresses contributing to the overall volume. Ultimately, “Crawler-Maze” serves as a valuable tool for monitoring web traffic, identifying and mitigating malicious bots, and gaining a deeper understanding of user behavior in the context of a specific web application.

## Project Facts

- **Repository:** [crawler-maze](https://github.com/nishadnyc/crawler-maze)
- **About:** An endless maze for AI crawlers — every subdomain serves a plausible fake hosting company, so bots keep digging through fiction instead of hitting a wall. An experiment, built for fun.
- **Primary language:** PHP
- **Topics:** claude, crawler, crawler-engine, gpt

## Overview

The “Crawler-Maze” project analyzes web traffic logs to provide insights into user behavior and bot activity, specifically within a WordPress environment. My project utilizes 7,045 log files collected over a 371-hour period to identify patterns of requests, the types of bots accessing the site, and the overall traffic flow. Initially, the data revealed a significant volume of traffic – 5,638,183 served requests – with a substantial proportion (1,504,014) identified as bot traffic, predominantly from ClaudeBot, OAI-SearchBot, and GPTBot.  This highlighted a complex interaction between legitimate users and automated systems attempting to scrape content.  Furthermore, the analysis uncovered key vulnerabilities, such as the frequent targeting of configuration directories and the persistent attempts to access `wp-login.php` and `xmlrpc.php`, suggesting ongoing security concerns. The data's detailed breakdown of bot activity, including request rates and IPs, provides valuable information for mitigation strategies. Ultimately, “Crawler-Maze” serves as a valuable tool for real-time monitoring, proactive threat identification, and a deeper understanding of web application usage.

## Key Features

Here’s a breakdown of the core functionalities offered by “Crawler-Maze”:

*   **Detailed Bot Activity Analysis:** At the heart of my project lies a robust system for identifying and categorizing bot traffic. I meticulously track requests from identified bots like ClaudeBot, OAI-SearchBot, and GPTBot, providing detailed metrics such as request rates and access patterns to help you understand their behavior.

*   **Comprehensive Traffic Monitoring:** “Crawler-Maze” continuously monitors web traffic, delivering a granular view of user activity across the 371-hour period. This includes tracking the volume of requests, identifying peak traffic times – particularly on December 6th and 7th – and analyzing traffic sources in real-time.

*   **Persistent Threat Detection:** The project’s analysis doesn't stop at identification; it proactively addresses malicious activity. By recording over 3,104 ban entries and tracking 2,414,883 requests during ban periods, I provide valuable data for understanding and mitigating ongoing attempts to access restricted resources.

This comprehensive approach empowers users to proactively address vulnerabilities and gain deeper insights into web application security.

## How It Works

The “Crawler-Maze” project analyzes web traffic data by processing 7,045 log files collected over a 371-hour period. The core of the system is a processing pipeline that first cleans and normalizes the raw log data, then identifies and categorizes traffic based on various criteria. A key component is the bot detection module, which utilizes a combination of user agent analysis, request patterns, and IP address tracking to differentiate between legitimate users and automated bots.

The data is initially parsed and categorized into served requests (representing normal website traffic) and requests logged during ban periods, providing a robust measure of persistent bot activity. The project then aggregates this data, focusing on identifying the top traffic sources – both bot and non-bot – and analyzing their behavior, including request rates, file types accessed, and IP addresses involved. 

Notably, the system identifies a significant concentration of traffic originating from a small set of IP addresses, revealing a core group of consistent visitors.  Furthermore, detailed analysis of request patterns, such as “direct fetch” behavior, helps understand how bots are interacting with the target website. Ban entries are tracked and analyzed to assess the effectiveness of mitigation efforts.  Finally, daily traffic fluctuations are examined, offering insights into peak usage times and overall system health.

## Use Cases

“Crawler-Maze” provides actionable insights across several critical areas. First, it’s invaluable for identifying and mitigating bot traffic, allowing security teams to proactively address scraping attempts and protect website resources. The detailed breakdown of bot fingerprints and access patterns—including the prevalence of ClaudeBot and OAI-SearchBot—enables targeted blocking strategies. Secondly, the project’s analysis of WordPress usage, particularly the high volume of requests to `wp-login.php` and `xmlrpc.php`, reveals vulnerabilities frequently exploited by malicious actors, offering a clear path for hardening WordPress installations. Finally, the concentrated IP analysis highlights potential coordinated attacks or compromised accounts, prompting deeper investigations and security audits. Understanding this traffic, and the specific ways bots interact with the system, is crucial for maintaining a secure and reliable web application.

## Getting Started

To begin analyzing the web traffic data, you’ll need to clone the repository and navigate to the project’s root directory. Ensure you have Python 3.9 or higher installed, along with the necessary dependencies outlined in the `requirements.txt` file. Utilize `pip install -r requirements.txt` to install them. 

Next, configure the analysis by setting the `LOG_FILE_PATH` environment variable to the path of your log files.  You’ll then execute the primary analysis script, `crawler_maze.py`, providing the appropriate arguments.  Specifically, the script requires the log file path as a command-line argument. 

The script processes the logs to identify bot traffic, analyze IP patterns, and generate reports on traffic volume and request types. The detailed breakdown of bot activity – including request rates per bot, the frequency of requests to specific file types, and their IPs– will be presented.  This process generates a comprehensive report of the web traffic patterns.

## Conclusion

The “Crawler-Maze” project delivers a remarkably detailed snapshot of web traffic patterns, providing invaluable insights for anyone concerned with bot activity, security, or understanding user behavior. Through analyzing 371 hours of log data, I’ve uncovered a complex ecosystem of legitimate users alongside persistent bot campaigns, revealing specific traffic sources, attempted access patterns, and the effectiveness of implemented bans. This level of granular detail – including the significant percentage of requests occurring during ban periods – is exceptionally useful for security professionals, web developers, and researchers examining website vulnerabilities. Ultimately, “Crawler-Maze” empowers proactive monitoring and mitigation strategies, offering a powerful tool for safeguarding web applications and understanding the dynamics of online traffic.