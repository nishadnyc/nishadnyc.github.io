---
layout: post
title: "ai-jekyll-posts-generation-action"
date: 2026-12-11 16:00:20 +0000
categories: projects
excerpt: "Imagine effortlessly expanding your Jekyll-based blog with high-quality articles, automatically gene..."
---

Imagine effortlessly expanding your Jekyll-based blog with high-quality articles, automatically generated from the open-source projects you follow. This project delivers precisely that: a streamlined way to populate your blog with engaging content directly extracted from public GitHub repositories. It achieves this by leveraging a local Ollama model to create comprehensive articles from the README files of these projects, ensuring a constant flow of fresh material for your readers. The result is a dynamically updated blog, reflecting the latest developments in the open-source world.

## Project Facts

- **Repository:** [ai-jekyll-posts-generation-action](https://github.com/nishadnyc/ai-jekyll-posts-generation-action)
- **About:** A GitHub Action that scans your public repositories, generates blog articles from their READMEs using Ollama Cloud AI, and publishes them as Jekyll _posts automatically.
- **Primary language:** JavaScript

## Overview

The “ai-jekyll-posts-generation-action” is a GitHub Action that automatically populates a Jekyll-based blog repository with content extracted from public GitHub repositories. It achieves this by leveraging a local Ollama model – currently defaulting to `gemma3:4b` – running within a GitHub Actions environment. The action identifies repositories with recent commits and, if a new commit is found, fetches the repository’s README, sends it to Ollama for article generation, and then publishes the resulting markdown file as a dated Jekyll `_posts` file. This streamlined process ensures that you can effortlessly incorporate fresh insights and discussions from open-source projects directly into your blog, saving significant time and effort in content creation. My project’s core strength lies in its smart update logic, which prevents duplicate posts, handles deleted repositories, and intelligently focuses on projects with new commits. It operates best with workflow write permissions and is designed to be run on a daily schedule or manually, providing a flexible and reliable way to build a vibrant and engaging blog.

## Key Features

This action offers several key capabilities for automating your Jekyll blog content:

*   **Automated Content Extraction:** The core functionality revolves around automatically pulling README files from public GitHub repositories, leveraging the power of a local Ollama model to transform them into comprehensive blog posts. This significantly reduces the manual effort involved in content creation.
*   **Smart Update Logic:** The action intelligently manages repository updates, skipping repos with no recent changes, gracefully handling deleted repositories by removing outdated posts, and preventing duplicate posts to ensure a consistent and relevant blog.
*   **Robust Generation Pipeline:**  The action employs a sophisticated generation process, including prompt segmentation, output validation, and a repair ladder, to guarantee the quality and coherence of the generated articles. This multi-layered approach addresses potential issues and ensures a polished final product, resulting in high-quality content ready for your Jekyll blog.

## How It Works

The action begins by establishing a local Ollama instance, running on `http://localhost:11434`, and loading the specified model, defaulting to `gemma3:4b`. The core process involves fetching public, non-archived repositories for the authenticated user. Each repository is then checked against existing posts to determine if a new commit exists. If a recent commit is detected, the action retrieves the repository’s `README.md` file. This `README.md` is then transmitted to the local Ollama server, prompting it to generate a full blog article. Once the AI generates the article, it’s written as a dated Jekyll `_posts/YYYY-MM-DD-repo-name.md` file within the repository. Critically, the action also removes posts for deleted repositories and avoids creating duplicate posts. The entire process is managed through a scheduled workflow, or can be manually triggered, ensuring a continuous stream of content extracted directly from open-source projects, with a robust retry mechanism in place to handle generation failures.

## Use Cases

This action offers significant value for Jekyll-based blogs looking to leverage open-source content. It’s particularly useful for developers and tech enthusiasts who want to populate their blogs with insights from active GitHub repositories. For example, you could automatically generate posts summarizing the features of new libraries, documenting updates to popular frameworks, or analyzing trends in open-source projects. It’s ideal for creating a continuous stream of content related to technologies you’re invested in, streamlining your research and writing process. Furthermore, it can be utilized to track the progress of specific projects, providing a valuable way to monitor development activity and generate informative articles based on those changes. The automation handles the tedious task of sifting through repositories, ensuring you receive timely, relevant content without manual effort.

## Getting Started

To begin using the automated repo article generator, you’ll need to enable write permissions to your Jekyll-based repository and add the provided workflow file. First, navigate to **Settings → Actions → General → Workflow permissions** within your repository and select **Read and write permissions**. Next, create a file named `.github/workflows/generate-posts.yml` within your Jekyll repository, using the example provided in the workflow definition. Finally, either trigger the workflow manually via the **Actions** tab → **Daily Repo Article Generator** → **Run workflow** button, or wait for the scheduled execution at 8:00 AM UTC. This will automatically begin the process of scanning your public repositories, generating blog posts, and publishing them as dated Jekyll `_posts` markdown files.

## Conclusion

This action provides a powerful and automated way to populate your Jekyll-based blog with insightful content extracted from open-source repositories. It’s perfect for developers, technical writers, or anyone interested in leveraging the wealth of knowledge available within the GitHub ecosystem. If you maintain a Jekyll blog and value efficiency, I strongly encourage you to experiment with this project – it offers a streamlined method to continuously enrich your content with fresh perspectives and insights, ultimately saving you valuable time and effort.  The `ai-jekyll-posts-generation-action` simplifies content creation and ensures a robust, reliable process for updating your blog with the latest developments in the open-source world.