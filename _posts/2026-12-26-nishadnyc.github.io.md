---
layout: post
title: "nishadnyc.github.io"
date: 2026-12-26 03:19:44 +0000
categories: projects
excerpt: "The challenge of consistently sharing technical insights and showcasing projects can be incredibly t..."
---

The challenge of consistently sharing technical insights and showcasing projects can be incredibly time-consuming for developers. Keeping a blog, updating a portfolio, and meticulously documenting code changes often feel like a constant battle against diminishing attention spans. Many developers struggle to maintain an active online presence, particularly when balancing the demands of their primary work. This project addresses that very problem by creating a dynamic, automated platform. “nishadnyc.github.io” is a personal blog and portfolio website built using GitHub Pages. The site’s primary function is to display information about the owner, Nishad, including his skills, projects, and a regularly updated blog. It leverages an automated process to generate new blog content daily, drawing insights from the code within Nishad’s own GitHub repositories. This process is triggered by a GitHub Actions workflow that utilizes an AI model to analyze the repository code and produce blog posts. The site is hosted directly through GitHub Pages, streamlining the deployment and maintenance process.

## Project Facts

- **Repository:** [nishadnyc.github.io](https://github.com/nishadnyc/nishadnyc.github.io)
- **About:** 🤖 Repository for my personal blog/portfolio website, which auto-generates blog articles based on my GitHub repositories using an AI model.
- **Primary language:** SCSS
- **Topics:** ai-blog, ai-blog-generator, ai-blog-writer, ai-blogger, ai-blogging

## Overview

“nishadnyc.github.io” serves as a dynamic online hub showcasing my skills, projects, and thoughts as a developer. My primary goal with this project is to share my technical expertise and ongoing work with a broader audience, particularly fellow developers and anyone interested in my coding endeavors. The site’s core functionality lies in its automated blog generation – a daily process driven by a GitHub Actions workflow. 

This workflow utilizes an AI model to analyze my GitHub repositories, identifying key code changes and generating insightful blog posts. These posts are then seamlessly integrated into the website, keeping the content fresh and relevant. I use the site to not only highlight my projects but also to discuss the underlying technologies and challenges I’m tackling. The GitHub Actions badge [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg) indicates the continuous deployment maintained by GitHub Pages, and the daily blog generation workflow [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg) ensures the content is consistently updated.

## Key Features

My project, nishadnyc.github.io, offers a unique and dynamic way to explore my work and expertise. Here are some of its core features:

*   **Automatically Generated Blog Content:** The site’s most distinctive feature is its daily blog posts. Leveraging an AI model, I automatically analyze my GitHub repositories – specifically looking for changes in code – and transform that analysis into engaging blog content. This ensures fresh, relevant insights are always available.

*   **Project Showcase:** Beyond the blog, the website prominently displays all of my GitHub projects. This allows visitors to easily access my code, understand my development process, and explore the technologies I’m utilizing.

*   **Automated Workflow:** The entire process – from code analysis to blog post generation – is orchestrated by a GitHub Actions workflow. The workflow is triggered by a daily cron job, ensuring consistent updates and minimal manual intervention. [This workflow is actively monitored](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg). 

These features combine to create a continually evolving portfolio and blog, offering a real-time view of my technical journey.

## How It Works

The core of “nishadnyc.github.io” revolves around a daily automated workflow designed to generate fresh blog content. This process begins with a GitHub Actions workflow triggered by a cron job, executing once each day. This workflow pulls code from my GitHub repositories and feeds it to an AI model. The model analyzes the code to identify relevant insights and technical details. 

The resulting insights are then formatted into a blog post, which is automatically published to the website. This entire process is orchestrated through a series of interconnected components, primarily the GitHub Actions workflow and the AI model. The workflow handles the code retrieval and model invocation, while the model provides the content generation. You can track the progress of this daily build with the GitHub Actions badge [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/pages/pages-build-deployment/badge.svg). Furthermore, the daily blog generation workflow is also monitored [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml/badge.svg), ensuring seamless content updates.

## Use Cases

My project offers several practical benefits for developers and those interested in technical advancements. Primarily, it’s ideal for showcasing projects – you can easily highlight your GitHub repositories and demonstrate your coding skills. The daily blog content generation is particularly useful for staying informed about updates within my GitHub projects and the broader development landscape. I’ve leveraged the AI model to automatically translate code changes into insightful blog posts, saving time and ensuring consistent content. Furthermore, the automated workflow, as evidenced by the GitHub Actions badges, guarantees a continuous stream of fresh content. It’s a fantastic tool for developers to track my progress and engage with my work, and it can be used to demonstrate how AI can be used to generate technical content.

## Getting Started

To begin exploring my website, simply visit [https://nishadnyc.github.io](https://nishadnyc.github.io) in your web browser. The site is automatically deployed and maintained through GitHub Pages, ensuring you always see the latest version. 

The core of the site’s functionality lies in its automated blog generation. This process runs daily, leveraging an AI model to analyze my GitHub repositories and produce fresh blog content. You can observe this process in action using the GitHub Actions badges above. 

The daily generation workflow is triggered by a GitHub Actions workflow, resulting in a new blog post appearing every day. To understand the complete process, you can review the workflow configuration by visiting [https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml](https://github.com/nishadnyc/nishadnyc.github.io/actions/workflows/daily-blog-generation.yml).  The website showcases my projects and offers a glimpse into my technical expertise, designed to engage developers and those interested in my work.

## Conclusion

My project, “nishadnyc.github.io,” represents a fascinating blend of automation and personal branding, offering a dynamic way to showcase my technical skills and projects. The daily blog generation, driven by an AI model analyzing my code, ensures the site remains consistently updated with insights directly from my work. If you’re a developer interested in exploring how AI can be integrated into content creation or simply seeking a visually engaging portfolio, this site is definitely worth a look. The automated workflow, visible through the GitHub Actions badges, demonstrates a powerful and efficient way to share your expertise, and I encourage you to explore the potential of this approach. This innovative website offers a compelling demonstration of automated content generation and its application within a developer’s portfolio.