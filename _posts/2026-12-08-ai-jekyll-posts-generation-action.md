---
layout: post
title: "ai-jekyll-posts-generation-action"
date: 2026-12-08 04:08:26 +0000
categories: projects
excerpt: "I built the “ai-jekyll-posts-generation-action” to streamline content creation for Jekyll blogs, spe..."
---

I built the “ai-jekyll-posts-generation-action” to streamline content creation for Jekyll blogs, specifically for those who maintain open-source projects. The problem I was trying to solve was the tedious and time-consuming process of manually writing blog posts about these projects. Many open-source developers have valuable insights and updates within their repository README files, but translating those into polished blog content requires significant effort. My action automates this process, leveraging the power of a local Ollama model to generate well-formatted markdown posts directly from these repositories, eliminating a major bottleneck for Jekyll blog users. It’s a simple, efficient way to keep your blog fresh with content from the projects you care about.

## Project Facts

- **Repository:** [ai-jekyll-posts-generation-action](https://github.com/nishadnyc/ai-jekyll-posts-generation-action)
- **About:** A GitHub Action that scans your public repositories, generates blog articles from their READMEs using Ollama Cloud AI, and publishes them as Jekyll _posts automatically.
- **Primary language:** JavaScript

## Overview

The “ai-jekyll-posts-generation-action” is a GitHub Action designed to automate the creation of Jekyll blog posts from public GitHub repositories. My project leverages a local Ollama model (defaulting to `gemma3:4b`) running within a GitHub Actions runner to generate blog articles directly from repository README.md files. It identifies repositories with recent commits compared to existing posts, fetches the README, and then utilizes Ollama to produce a formatted markdown post file, dated according to the commit date. This action automatically publishes these generated posts to a Jekyll-based blog repository, ensuring content is regularly updated. A key feature is its ability to avoid duplicates by only generating posts for repositories with new commits since the last post. The action also manages deleted repositories by removing associated posts. It operates by installing Ollama, fetching repositories, using the Ollama model to generate content, and then committing the generated markdown files back to the repository. It’s targeted towards Jekyll blog users who want to automatically generate content from their open-source projects. The action relies on write permissions to the repository and uses a cron schedule or manual trigger to run.

## Key Features

Here are some of the core features of my GitHub Action:

*   **Automated Content Generation:** I automatically scan your public GitHub repositories and leverage a local Ollama model to generate blog posts from their README files. This eliminates the manual effort of writing content.
*   **Smart Updates & Duplication Prevention:** I intelligently identify repositories with new commits since the last post was generated. This ensures that you only receive fresh content and avoids duplicate posts across your blog.
*   **Repository Management:** I proactively manage deleted repositories by automatically removing associated posts, maintaining a clean and up-to-date blog. 

These features, combined with my streamlined process of installing Ollama, fetching repositories, generating content, and committing markdown files back to your repository, allow you to efficiently create and maintain a Jekyll-based blog from your open-source projects.

## How It Works

The action begins by establishing a local Ollama instance, defaulting to the `gemma3:4b` model, running on a designated port (typically 11434). It then systematically pulls public, non-archived repositories from the authenticated user’s GitHub account. A core element is comparing each repository’s last commit date against any existing post associated with that repository. If a new commit has occurred since the last post, the action retrieves the repository’s `README.md` file. This `README.md` content is then sent to the running Ollama server, prompting the model to generate a fully formatted markdown blog post. This generated post is then written to the Jekyll blog repository as a dated `_posts/YYYY-MM-DD-repo-name.md` file. Finally, the action removes any posts for repositories that have been deleted, ensuring a clean and consistent blog.  The entire process is designed to avoid duplication and ensures that only the most up-to-date content is published.

## Use Cases

This action provides several valuable use cases for Jekyll blog users. It’s particularly useful for developers who maintain open-source projects and want to automatically document their work without significant manual effort. You can use it to generate posts about new features in your projects, updates to existing code, or even just a general overview of what your project does. Furthermore, it's ideal for quickly capturing information from a repository’s README, ensuring that your blog stays consistently updated with the latest developments. For instance, you could use it to automatically generate a post summarizing the key changes in a popular library or framework, or to document the architecture of a complex project. The action's intelligent duplicate detection and removal of outdated content further streamlines the process, guaranteeing your blog remains a reliable and current resource. It is a great way to keep your blog relevant and engage with the community around your open-source projects.

## Getting Started

To begin using this action, you’ll need a Jekyll-based blog repository, such as one hosted on GitHub Pages, and ensure you have write permissions to that repository. First, create a `.github/workflows/generate-posts.yml` file in your Jekyll repository, using the example workflow provided. Next, navigate to **Settings → Actions → General → Workflow permissions** within your repository and select **Read and write permissions**. Finally, you can either manually trigger the workflow by clicking “Run workflow” in the Actions tab or wait for it to run automatically based on the scheduled cron job (daily at 8 AM UTC). Once the workflow is running, it will automatically scan your public repositories, generate blog posts from their READMEs, and publish them as dated Jekyll `_posts` markdown files.

## Conclusion

This action provides a powerful and automated way for Jekyll blog users to dynamically update their content by leveraging the capabilities of local Ollama models. If you’re a developer or open-source enthusiast maintaining a Jekyll blog and want to automatically capture updates from your projects, I highly recommend giving this action a try. It’s a simple yet effective solution that streamlines content creation and ensures your blog remains current with the latest developments in the projects you follow.  With minimal configuration and built-in safeguards against duplicates and deleted repositories, this action is ready to enrich your Jekyll blog with fresh, AI-generated content.