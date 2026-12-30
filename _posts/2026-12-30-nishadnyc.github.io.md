---
layout: post
title: "nishadnyc.github.io"
date: 2026-12-30 03:21:26 +0000
categories: projects
excerpt: "Keeping a consistently updated personal portfolio and blog can be a significant time investment, esp..."
---

Keeping a consistently updated personal portfolio and blog can be a significant time investment, especially when juggling multiple projects. The challenge lies in regularly creating fresh content – outlining ideas, writing drafts, and then publishing them all while maintaining momentum. This often leads to stagnant portfolios and missed opportunities to showcase the latest developments. The nishadnyc.github.io project addresses this directly by automating the entire blog generation process. Utilizing a daily GitHub workflow, the site leverages an AI model to analyze my GitHub repositories and generate new blog articles, ensuring a constant stream of fresh content. This automated system, triggered by a cron job, eliminates the manual effort of content creation and dramatically simplifies the process of maintaining an engaging online presence, and the workflow badge demonstrates the automation.

## Project Facts

- **Repository:** [nishadnyc.github.io](https://github.com/nishadnyc/nishadnyc.github.io)
- **About:** 🤖 Repository for my personal blog/portfolio website, which auto-generates blog articles based on my GitHub repositories using an AI model.
- **Primary language:** SCSS
- **Topics:** ai-blog, ai-blog-generator, ai-blog-writer, ai-blogger, ai-blogging

## Overview

My project, nishadnyc.github.io, is a unique blend of portfolio and blog designed to constantly evolve with my work. The core function is to automatically generate fresh content – blog posts – that reflect my activities as a developer. This isn’t a static website; it’s a dynamic platform driven by an AI model that analyzes my GitHub repositories daily. 

Specifically, a GitHub workflow triggers the AI, which then crafts new articles based on my code and projects. This ensures that the site remains a relevant showcase of my skills and ideas. The workflow is built around a cron job that executes this process once every day, guaranteeing regular updates. 

The primary use is to provide a continually refreshed platform to display my projects and thoughts, as well as to document my technical journey.  You can see the workflow in action with the [Deployment Badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) and [Daily Blog Generation Badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). The goal is to build an ongoing record of my development activities.

## Key Features

My project, nishadnyc.github.io, is built around some really exciting and automated features designed to keep my portfolio fresh and engaging. Here’s a breakdown of the core functionalities:

*   **Automated Blog Post Generation:** The primary feature is the daily generation of blog content. A GitHub workflow, triggered by a cron job, analyzes my GitHub repositories – looking for updates and new projects – and then uses an AI model to draft a unique blog article. This ensures the site is consistently updated with my latest work.

*   **GitHub Workflow Integration:** The entire process is seamlessly integrated with GitHub. The workflow runs automatically, meaning I don’t have to manually publish anything. This integration is facilitated by the daily-blog-generation workflow badge – [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg) – demonstrating the automated nature of the system.

*   **Portfolio Presentation:** Beyond the automated blog posts, the site functions as a dynamic portfolio, showcasing all of my projects and offering a space for me to share my ideas and thoughts.  It's a single place to demonstrate my work and development journey – visible through the pages-build-deployment badge [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). 

This combination of automation and presentation creates a really efficient way for me to manage and share my work.

## How It Works

The core of my project is a fully automated system designed to keep my portfolio website consistently updated. It begins with a daily GitHub workflow triggered by a cron job. This workflow initiates the analysis of my GitHub repositories, which is where all my projects reside. 

Then, an AI model is invoked to generate new blog content based on the contents of these repositories. The AI essentially extracts relevant information – project descriptions, code snippets, or thoughts – and synthesizes them into a cohesive blog post. 

The generated content is then automatically deployed to my website, hosted on GitHub Pages. You can see the deployment process in action with the [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). Furthermore, the daily blog generation workflow is tracked with the [Daily Generate Blog Content badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg), ensuring a consistent publishing schedule. This creates a dynamic and engaging online presence reflecting my ongoing work.

## Use Cases

This project offers several practical benefits for maintaining a dynamic online presence. Primarily, it’s incredibly useful for developers like myself who regularly contribute to multiple GitHub repositories. The daily automated blog post generation ensures that my work – including new projects, updates to existing ones, and even thoughts on development practices – consistently appears on the site.  I can leverage this to showcase my evolving skills and interests. 

The automated workflow, triggered by a daily GitHub action, means no manual updates are needed. It’s a seamless process, constantly reflecting my activity. This is particularly valuable for tracking progress and demonstrating a consistent output to potential employers or collaborators.  [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)  Ultimately, this allows me to easily share my journey and expertise with the wider tech community.

## Getting Started

To kick things off, simply navigate to the repository’s GitHub page. The automated process begins with the daily workflow, triggered by a cron job scheduled to run once each day. This workflow initiates the AI model, which then analyzes my GitHub repositories.

The core of the system is a GitHub Actions workflow – you can view the details here: [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg).  This workflow brings in the AI to generate fresh content. 

After the AI has processed my repositories, the website automatically updates with the new blog posts. You can monitor the build and deployment status using the GitHub Pages badge: [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). It’s a completely hands-off setup, ensuring a fresh perspective on my work every day.

## Conclusion

My project offers a unique approach to content creation, automating the generation of blog posts directly from my GitHub activity. Through a daily workflow, the AI explores my repositories and crafts fresh articles, ensuring my website remains dynamic and relevant. It’s a powerful tool for anyone seeking to regularly document their work and share their thoughts – particularly developers looking to showcase their projects and insights. You should try this if you’re interested in leveraging AI for content creation and streamlining your online presence, and the result is a continually evolving portfolio reflecting the latest from my GitHub.