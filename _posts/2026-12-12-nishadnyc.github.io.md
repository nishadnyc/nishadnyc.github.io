---
layout: post
title: "nishadnyc.github.io"
date: 2026-12-12 16:10:02 +0000
categories: projects
excerpt: "Keeping a consistently updated portfolio and blog feels like a constant battle. Many developers stru..."
---

Keeping a consistently updated portfolio and blog feels like a constant battle. Many developers struggle to regularly share their work, projects, and insights, leading to outdated websites and a lost opportunity to showcase their skills. The problem isn’t a lack of ideas or projects, but the time and effort required to consistently update a website manually. This often results in a stagnant online presence, failing to reflect the dynamic nature of a developer’s work.

My project, “nishadnyc.github.io”, tackles this challenge head-on. It’s a dynamic website designed to automatically generate fresh content based on my GitHub repositories. Utilizing an AI model and a daily GitHub Actions workflow, the site continuously analyzes my code and project descriptions, producing new blog posts that reflect my latest activities. The automated process ensures my portfolio remains current and engaging, providing a readily available stream of technical insights and project showcases.

## Project Facts

- **Repository:** [nishadnyc.github.io](https://github.com/nishadnyc/nishadnyc.github.io)
- **About:** 🤖 Repository for my personal blog/portfolio website, which auto-generates blog articles based on my GitHub repositories using an AI model.
- **Primary language:** SCSS
- **Topics:** ai-blog, ai-blog-generator, ai-blog-writer, ai-blogger, ai-blogging

## Overview

“nishadnyc.github.io” is a dynamic portfolio website designed to showcase my coding projects and technical insights. The core purpose of my project is to automatically generate fresh blog content, offering a constantly updated view of my work. Essentially, I leverage an AI model to analyze my GitHub repositories – code, project descriptions, and more – and transform these findings into engaging blog posts. 

The daily process is orchestrated through a sophisticated GitHub Actions workflow, triggered by a scheduled cron job. This workflow intelligently extracts information from my repositories and crafts new blog content, ensuring the website remains relevant and informative. Visitors can expect to see new posts appearing regularly, reflecting my latest activities and learnings. You can track the deployment status with the [GitHub Pages deployment badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) and the daily blog generation workflow badge [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). The site provides a real-time reflection of my development efforts, making it a valuable resource for exploring my projects and ideas.

## Key Features

My project, “nishadnyc.github.io”, offers several compelling features designed to keep your online presence dynamic and reflective of my coding efforts. Here’s a breakdown of the core functionality:

*   **Automated Blog Content Generation:** The primary feature is the AI-powered content generation. Utilizing my GitHub repositories, the system daily analyzes the code and project descriptions to automatically produce new blog posts. This ensures the site remains consistently updated with fresh insights and project details.

*   **GitHub Actions Workflow Integration:** The entire process is driven by a sophisticated GitHub Actions workflow triggered by a daily cron job. This automated pipeline handles the AI analysis, post creation, and ultimately, the deployment of new content to the website – a seamless and reliable system.

*   **Continuous Deployment:** Thanks to GitHub Pages, my project benefits from a robust continuous integration and deployment pipeline. This means updates and new blog posts are automatically published as soon as the workflow completes, guaranteeing you always see the latest content.  You can see the progress of the deployment with the [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). 

The project's daily blog generation workflow is also monitored by a dedicated badge: [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg).

## How It Works

The core of “nishadnyc.github.io” is a continuous, automated process designed to keep my portfolio fresh and engaging. Every day, a GitHub Actions workflow, triggered by a scheduled cron job, initiates the content generation. This workflow first pulls the latest code from my GitHub repositories. Then, an AI model analyzes the repository descriptions and code, identifying interesting projects and technologies. 

The workflow then uses this information to generate new blog posts, automatically publishing them to the website. The whole process is orchestrated through a YAML file defining the workflow, ensuring consistent execution. You can see the deployment status via the GitHub Actions badge [pages-build-deployment](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) and the daily generation workflow is tracked by [Daily Generate Blog Content](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). It’s a fascinating demonstration of how automation and AI can be combined to create a dynamic online presence.

## Use Cases

“nishadnyc.github.io” offers several valuable use cases, primarily centered around showcasing technical development and thought leadership. It’s incredibly useful for developers like myself who want a dynamic online portfolio reflecting their latest projects. The automated blog posts generated daily provide a consistent stream of content, ideal for demonstrating expertise in various coding areas. It’s a fantastic tool for individuals looking to share their insights on projects they're actively working on, highlighting new features, architectural decisions, or lessons learned. Furthermore, the site’s automatic updates ensure that potential employers or collaborators always have the most current view of my work and capabilities, supported by the continuous integration and deployment pipeline [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) and daily workflow [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). Ultimately, it's a powerful platform for self-promotion and knowledge sharing.

## Getting Started

To begin exploring my project, simply visit the website at [https://nishadnyc.github.io](https://nishadnyc.github.io). The site automatically updates daily thanks to a scheduled GitHub Actions workflow. 

The core of the system relies on a daily cron job that triggers an AI model to analyze my GitHub repositories. This model then generates new blog posts based on the code and project descriptions within those repositories. You can see the workflow in action via the [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg).  Furthermore, the daily blog generation workflow is tracked by this badge: [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). This automated process ensures the site remains fresh with insights into my ongoing development work. The result is a continuously evolving portfolio reflecting my coding endeavors.

## Conclusion

This project, “nishadnyc.github.io,” represents a fascinating intersection of AI and personal branding. By automating the creation of blog content from my GitHub repositories, it effectively serves as a dynamic, self-updating portfolio. The GitHub Actions workflows—one for deployment and another for daily content generation—ensure a seamless and reliable online presence. I believe this approach would be incredibly valuable for developers and technical professionals who want to regularly share their projects and insights without significant manual effort. Ultimately, “nishadnyc.github.io” demonstrates a powerful way to leverage automation for continuous content creation, offering a unique blend of code and thought.