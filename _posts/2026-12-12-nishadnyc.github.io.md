---
layout: post
title: "nishadnyc.github.io"
date: 2026-12-12 12:36:48 +0000
categories: projects
excerpt: "Maintaining a consistently updated portfolio and blog can be a significant time commitment, particul..."
---

Maintaining a consistently updated portfolio and blog can be a significant time commitment, particularly when juggling coding projects and content creation. Many developers struggle to keep their online presence current, leaving potential employers with a snapshot of their work from months or even years ago. This project addresses this challenge directly by automating the process of generating fresh content based on a developer’s GitHub activity. Utilizing a daily workflow triggered by a cron job, the project leverages an AI model to analyze my GitHub repositories and produce new blog posts. The result is a continuously evolving portfolio and blog that accurately reflects my current coding projects and insights. This automated approach ensures that my online presence remains a relevant and dynamic reflection of my skills and expertise, attracting the attention of potential employers or collaborators. The daily workflow is managed through GitHub Actions, offering a streamlined and reliable process.

## Project Facts

- **Repository:** [nishadnyc.github.io](https://github.com/nishadnyc/nishadnyc.github.io)
- **About:** 🤖 Repository for my personal blog/portfolio website, which auto-generates blog articles based on my GitHub repositories using an AI model.
- **Primary language:** SCSS
- **Topics:** ai-blog, ai-blog-generator, ai-blog-writer, ai-blogger, ai-blogging

## Overview

My project, nishadnyc.github.io, is a dynamic portfolio website designed to showcase my coding work and thought processes. It serves as a continuously updated blog, automatically populated with insightful content derived directly from my GitHub repositories. The core purpose is to provide potential employers or collaborators with a readily accessible view of my projects and the technical considerations behind them. 

Essentially, the site leverages an AI model to analyze my code, identifying key concepts and generating blog posts that reflect on my projects. This process is orchestrated through a daily GitHub workflow, triggered by a cron job, ensuring the website remains consistently fresh with the latest insights. The workflow utilizes GitHub Actions for both the website build and this automated content generation, streamlining the entire process. You can track the daily blog generation workflow here: [![Daily Generate Blog Content](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg)](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml). The result is a living portfolio reflecting my ongoing development and expertise.

## Key Features

My project, nishadnyc.github.io, boasts several core features designed to streamline my portfolio and blog content creation. Here’s a breakdown of what makes it tick:

*   **Automated Blog Generation:** The most significant feature is the daily automatic generation of blog posts. A sophisticated AI model analyzes my GitHub repositories, identifying insights and trends from my code projects to produce entirely new blog content. This ensures my portfolio remains consistently updated with the latest work.

*   **GitHub Actions Integration:** I’ve leveraged the power of GitHub Actions throughout the entire process. The website build and the daily content generation workflow are both orchestrated by GitHub Actions, guaranteeing reliable and automated execution. You can see the build process in action [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg).

*   **Daily Cron Job Workflow:** A dedicated workflow, triggered by a cron job, runs every day to initiate the AI model’s analysis and blog post generation. This ensures fresh content is consistently published to the website, reflecting my ongoing coding activities and providing valuable insights. The daily generation workflow is monitored [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). 

This integrated system provides a dynamic and informative platform showcasing my coding projects and expertise.

## How It Works

My project leverages a powerful, automated workflow to keep my portfolio and blog consistently updated. At its core, the website utilizes GitHub Actions for both the initial build process and the daily content generation. The daily blog generation workflow, triggered by a cron job, is the heart of the system. It runs an AI model that analyzes my GitHub repositories – specifically, looking for changes and insights within my code projects. 

This model then produces a new blog post, detailing the analysis and findings. Once generated, the post is automatically deployed to the website. The GitHub Actions workflow ensures that the website is rebuilt whenever changes are detected in my repositories, guaranteeing a fresh and up-to-date presentation of my work. You can track the build and generation process via the GitHub Actions badges [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) and [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). The entire process represents a seamless integration of my coding activities with a public-facing portfolio.

## Use Cases

My project offers a remarkably efficient way to maintain a dynamic portfolio and blog. It’s particularly useful for developers who consistently contribute to open-source projects and want to share their insights directly. The daily blog generation automatically creates content about my code, highlighting technical challenges, architectural decisions, and lessons learned – providing potential employers or collaborators with a real-time view of my work and expertise. Furthermore, the automated workflow ensures consistent content delivery, minimizing the effort required to keep my portfolio current. The daily blog generation workflow ([https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg)) guarantees fresh content and a compelling showcase of my development activities.  This approach dramatically simplifies showcasing my technical journey.

## Getting Started

To get started with my website, you’ll need to ensure your GitHub Actions workflows are properly configured. The primary workflow for deploying the website is triggered by a GitHub Pages build, indicated by the badge above. The daily blog generation workflow, also shown in the badge, runs automatically once a day. 

To initiate a new build and deployment, simply push changes to the main branch of the repository. This will automatically trigger the GitHub Pages workflow. You can monitor the progress of the build through the GitHub Actions dashboard. 

The daily blog generation workflow is equally straightforward; it executes automatically based on a cron job schedule.  This ensures that fresh content is continually added to the site, reflecting my latest projects. To view the latest generated content, visit the site at [https://nishadnyc.github.io](https://nishadnyc.github.io).

## Conclusion

This project demonstrates a fascinating blend of automation and personal branding. By leveraging an AI model and GitHub Actions, I’ve created a continuously updated portfolio website that showcases my coding projects and generates insightful blog content directly from my GitHub repositories. The daily workflow ensures my website remains a dynamic reflection of my work, offering a compelling resource for potential employers or collaborators. If you're interested in exploring automated content creation or streamlining your online presence, this project provides a unique and effective approach – a testament to the power of integrating AI into your development workflow. This automated portfolio is a powerful tool for sharing my expertise and attracting new opportunities.