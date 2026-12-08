---
layout: post
title: "nishadnyc.github.io"
date: 2026-12-08 07:39:02 +0000
categories: projects
excerpt: "I wanted a way to consistently share my technical explorations and build a stronger personal brand,..."
---

I wanted a way to consistently share my technical explorations and build a stronger personal brand, but the thought of manually writing and publishing blog posts felt like a constant, overwhelming task. I’ve always been fascinated by the potential of automation, and I realized I could combine that with my passion for GitHub to create something truly unique. “nishadnyc.github.io” was born from this desire – a fully automated blog and portfolio website that leverages the power of AI and GitHub Actions. 

The project uses an AI model to generate daily content, drawing inspiration directly from my GitHub repositories, ensuring the blog remains relevant and reflects my current projects. A carefully orchestrated GitHub workflow, triggered by a daily cron job, handles the entire process, from AI content generation to seamless deployment through GitHub Pages. You can see the workflow in action with this badge: [pages-build-deployment](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg).  This system allows me to focus on developing my projects while simultaneously building a dynamic and engaging online presence.

## Project Facts

- **Repository:** [nishadnyc.github.io](https://github.com/nishadnyc/nishadnyc.github.io)
- **About:** 🔗 https://nishad.top  🤖 Repository for my personal blog/portfolio website, which auto-generates blog articles based on my GitHub repositories using an AI model.
- **Primary language:** SCSS
- **Topics:** ai-blog, ai-blog-generator, ai-blog-writer, ai-blogger, ai-blogging

## Overview

“nishadnyc.github.io” is a dynamic website designed to showcase my work and establish my brand as a developer. My primary goal is to consistently publish fresh, engaging content directly to my portfolio, and this project achieves that through an automated process. Essentially, it’s a constantly evolving blog driven by an AI model, leveraging the content and ideas found within my GitHub repositories. 

The website operates through a daily GitHub Actions workflow that triggers a cron job, initiating the AI to generate new blog posts. These posts are then seamlessly deployed to the GitHub Pages service, ensuring they’re always live and accessible. I typically use the site to share insights, tutorials, and reflections related to my coding projects – serving as a tangible demonstration of my skills and ongoing interests. The GitHub Actions badges demonstrate the automated build and deployment processes, [showing](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) the continuous nature of the project, and the daily generation workflow [highlights](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg) the automation at its core. This ensures a regularly updated, relevant online presence.

## Key Features

My project, “nishadnyc.github.io”, is built around some truly innovative features designed to keep my blog consistently updated and reflective of my work. Here’s a breakdown of the core elements:

*   **AI-Powered Content Generation:** At the heart of the project is an AI model that automatically generates blog posts. This isn’t just a static portfolio; it’s a dynamically evolving space fueled by insights from my GitHub repositories. This allows for a continuous stream of content, directly linked to my projects.

*   **Automated Daily Workflow:** A meticulously crafted GitHub Actions workflow handles the entire process. A cron job executes daily, triggering the AI to create a new blog post. This ensures the website is consistently refreshed with fresh ideas and perspectives, thanks to the automated scheduling. 

*   **GitHub Repository Integration:** The AI leverages my GitHub repositories as a source of inspiration and topic ideas. It analyzes my projects to generate relevant and engaging blog content, offering a genuine reflection of my development activities. [This workflow is documented here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). 

The combination of these features provides a unique and efficient way to maintain a personal blog and showcase my technical skills, offering a compelling blend of innovation and automation.

## How It Works

At its core, “nishadnyc.github.io” is a continuously evolving system fueled by automation and AI. The process begins with a GitHub Actions workflow – specifically, the `daily-blog-generation.yml` – which triggers daily. This workflow executes a cron job, initiating the AI model. 

The AI leverages my GitHub repositories to identify content ideas and subsequently generates a new blog post. This post is then formatted and ready for deployment. Critically, GitHub Pages automatically builds and deploys this generated content, ensuring the website remains consistently updated. 

The workflow’s success is also visually represented by the `pages-build-deployment` badge, showcasing the seamless integration with GitHub Pages.  You can see the automated build and deployment process in action via the GitHub Actions workflow badge [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). This streamlined approach allows me to maintain a dynamic blog directly linked to my technical work, offering a valuable window into my projects.

## Use Cases

This project offers several practical benefits for developers looking to establish an online presence. Primarily, it’s invaluable for maintaining a consistently updated blog showcasing your technical skills. The daily content generation, driven by an AI model and linked to my GitHub repositories, ensures fresh, relevant material is always available. 

Specifically, it’s useful for developers who want to demonstrate expertise in a particular technology or project without constantly writing individual blog posts. The automated workflow—as highlighted by the [GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) – streamlines the entire process, and the daily content generation workflow ([GitHub Actions badge](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg)) guarantees regular updates, ultimately enhancing my personal branding. It’s a powerful tool for demonstrating ongoing engagement and knowledge within the developer community.

## Getting Started

To kick things off, you’ll need to ensure the GitHub Actions workflow is running smoothly. The core of the project relies on a daily trigger that utilizes an AI model to generate fresh content. This automated process is initiated by a cron job, which executes every day. 

First, clone the repository from GitHub. Then, navigate to the `.github/workflows` directory and familiarize yourself with the workflow files, specifically the `pages-build-deployment` and `daily-blog-generation.yml` files. 

You don’t need to make any direct modifications to these files; the GitHub Actions system handles the entire process. Just ensure the workflow is enabled. You can monitor the workflow’s progress via the build badge [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). This ensures your blog stays consistently updated with AI-generated posts, directly from my GitHub projects.

## Conclusion

“nishadnyc.github.io” represents a fascinating experiment in automated content creation and personal branding, combining the power of AI with the simplicity of GitHub Pages. My project demonstrates a practical approach to maintaining a regularly updated blog directly tied to my development work, offering a unique window into my projects and technical interests. If you're a developer looking to streamline content creation, explore AI integration, or simply build a dynamic portfolio, this project provides a solid foundation and a compelling workflow.  You can track the deployment process with the badge [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) or monitor the daily blog generation with this badge [here](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg).  This automated approach allows for continuous evolution of my online presence.