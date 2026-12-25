---
layout: post
title: "ai-jekyll-posts-generation-action"
date: 2026-12-25 19:19:19 +0000
categories: projects
excerpt: "Imagine having a fresh, insightful blog post automatically generated for you, detailing the key feat..."
---

Imagine having a fresh, insightful blog post automatically generated for you, detailing the key features and potential uses of your public GitHub projects. This project streamlines that process, ensuring a consistent, well-formatted blog presence without demanding constant manual effort. It delivers precisely this automated content creation – a robust solution for Jekyll-based blog repositories seeking to leverage the insights within their public code. This action provides the means to effortlessly populate your blog with engaging articles derived directly from your GitHub projects, offering a powerful way to showcase your work and attract new audiences. It’s a simple, effective mechanism for continuously updating your blog with fresh, AI-generated content, offering a significant time saving for content creators. This project ultimately transforms your public repositories into a dynamic, informative source for your blog.

## Project Facts

- **Repository:** [ai-jekyll-posts-generation-action](https://github.com/nishadnyc/ai-jekyll-posts-generation-action)
- **About:** A GitHub Action that scans your public repositories, generates blog articles from their READMEs using Ollama Cloud AI, and publishes them as Jekyll _posts automatically.
- **Primary language:** JavaScript

## Overview

The “ai-jekyll-posts-generation-action” GitHub Action automates the creation of Jekyll blog posts from public GitHub repositories. My project is designed for Jekyll-based blog repositories where you want to automatically populate your blog with content derived from your public GitHub projects, without the need for external API keys or subscriptions. The action identifies new commits in your repositories and uses a local Ollama model – defaulting to `gemma3:4b` – to generate articles based on the content of the repository’s README. This results in dated Jekyll `_posts` markdown files complete with Jekyll frontmatter and a structured, AI-written article. The action efficiently manages this process by skipping unchanged repositories and failing loudly upon generation errors, while still committing and pushing completed articles for continuous updates. Ultimately, this provides a streamlined way to expand your blog with content directly from your open-source projects.

## Key Features

This action offers several core capabilities designed to streamline your Jekyll blog content creation:

*   **Automated Content Generation:** The action automatically generates Jekyll blog posts directly from your public GitHub repositories, leveraging a local Ollama model to create engaging content. It systematically scans your repositories for changes, triggering a new article whenever a new commit is detected.
*   **Ollama Integration:** The action seamlessly integrates with Ollama, utilizing a local model (defaulting to `gemma3:4b`) for content generation, eliminating the need for external API keys or subscriptions, reducing operational overhead.
*   **Structured Output:** The generated posts are meticulously formatted, including Jekyll frontmatter for easy integration into your Jekyll blog and a segmented AI-written article adhering to a fixed format, ensuring consistent and well-structured content across your blog posts. 

These features work together to provide a powerful and convenient solution for populating your Jekyll blog with fresh content derived from your GitHub projects.

## How It Works

The action initiates by installing and launching Ollama, defaulting to the `gemma3:4b` model, within a dedicated GitHub Actions runner. It then systematically scans the authenticated user’s public repositories for new commits since the last post generation. Upon detecting a new commit, the action fetches the repository’s `README.md` file. This `README.md` content is then transmitted to the local Ollama server for article generation. Ollama utilizes its AI model to produce a comprehensive blog post, structured around a predefined format including Jekyll frontmatter and distinct sections for enhanced readability. The generated post is subsequently written as a dated `_posts/YYYY-MM-DD-repo-name.md` file within the Jekyll repository. Furthermore, the action intelligently manages repository updates by removing posts for deleted repositories and preventing duplicate generation, ensuring a consistently updated blog. The action is designed to prioritize efficient operation and clearly reports any generation errors, continuing to commit and push completed articles despite failures, and the entire process is designed to provide a robust and automated solution for populating a Jekyll blog with content derived from GitHub repositories.

## Use Cases

This action is incredibly useful for Jekyll-based blogs that want to dynamically populate their content with insights from their own GitHub projects. It’s ideal for developers who maintain open-source repositories and want to automatically generate blog posts describing their projects' features, updates, or technical details. Specifically, this project is beneficial for creating content about internal tools, libraries, or even documentation – essentially, any project that has a well-written README.md file. Furthermore, it's a fantastic way to maintain a blog focused on a particular technology or framework, continually updating it with new developments from your own GitHub repositories, saving significant time and effort compared to manual content creation. The automation ensures a consistent flow of fresh content, perfect for showcasing your expertise and engaging your audience.

## Getting Started

To begin using the “ai-jekyll-posts-generation-action”, you’ll first need to enable write permissions to your Jekyll-based blog repository. Navigate to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**. Once this is enabled, you can add the provided workflow file to your repository. This file, named `.github/workflows/generate-posts.yml`, contains the YAML configuration for the GitHub Action. Ensure your repository has a Jekyll blog setup, such as a GitHub Pages site. Finally, you can trigger the workflow immediately using the **Actions** tab, selecting **Daily Repo Article Generator** and clicking **Run workflow**, or you can wait for it to execute automatically on the scheduled daily cron job (currently set to 8 AM UTC). This will initiate the automated scanning and article generation process.

## Conclusion

This action provides a remarkably simple and effective way to automatically populate a Jekyll blog with content derived from your public GitHub repositories, eliminating the need for complex API integrations or recurring costs. It’s a fantastic tool for developers and open-source contributors who want to easily share their projects and knowledge through a well-formatted blog. If you have a Jekyll-based blog and want a streamlined method for generating fresh content, I encourage you to explore this project – it’s a powerful and convenient solution for automated blog creation.