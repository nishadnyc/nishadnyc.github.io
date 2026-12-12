---
layout: post
title: "ai-jekyll-posts-generation-action"
date: 2026-12-11 16:00:20 +0000
categories: projects
excerpt: "Imagine a constantly evolving blog, effortlessly populated with insightful articles generated direct..."
---

Imagine a constantly evolving blog, effortlessly populated with insightful articles generated directly from your project’s documentation. This project delivers precisely that: a seamless process for transforming your public GitHub repositories into engaging blog posts. It’s a solution for anyone struggling with the time-consuming task of manually writing blog content, particularly for those maintaining documentation-heavy projects. This action provides the automation needed to regularly update your blog with the latest information, ensuring your content remains fresh and relevant. By leveraging a local Ollama model, it eliminates the need for external API costs or subscriptions, offering a cost-effective and streamlined approach to content creation. This action turns your project's READMEs into polished, published articles, significantly reducing the effort required for blog maintenance.

## Project Facts

- **Repository:** [ai-jekyll-posts-generation-action](https://github.com/nishadnyc/ai-jekyll-posts-generation-action)
- **About:** A GitHub Action that scans your public repositories, generates blog articles from their READMEs using Ollama Cloud AI, and publishes them as Jekyll _posts automatically.
- **Primary language:** JavaScript

## Overview

The `ai-jekyll-posts-generation-action` is designed to automate the creation of blog posts from your public GitHub repositories. Typically, you’ll use this action to transform the documentation within your repositories – specifically the README files – into polished, dated Jekyll blog posts ready for publication on platforms like GitHub Pages. The action works by scanning your public repositories for recent commits, fetching the README.md content, and then utilizing a local Ollama model to generate a full blog article. The resulting post is then automatically committed and pushed back to your repository, scheduled for daily execution via a cron job or manual triggering. This streamlined process eliminates the manual effort of writing blog content, providing a valuable tool for developers and open-source maintainers to share their project knowledge effectively. This action handles all the underlying infrastructure, including the installation and running of Ollama, allowing you to focus solely on generating compelling content.

## Key Features

Here’s a breakdown of the core functionalities offered by the `ai-jekyll-posts-generation-action`:

*   **Automated Content Generation:** My project automatically generates blog posts from your public GitHub repositories. It scans your repositories for new commits and uses a local Ollama model to create fully AI-written articles based on the content of your README files.
*   **Intelligent Repository Selection:** The action intelligently skips repositories that haven’t changed since the last post generation and gracefully handles deleted repositories by removing outdated posts. This ensures a focused and efficient content creation process.
*   **Reliable and Robust Workflow:** The project is designed for reliability. It incorporates a robust error handling system, failing loudly upon generation errors to guarantee complete processing, and implements a segmented prompting strategy with validation checks and repair logic for high-quality articles.

These features combine to streamline your blog content creation process, saving you significant time and effort.

## How It Works

The action initiates a process designed to transform repository READMEs into publishable blog posts. First, it installs and starts Ollama locally within the GitHub Actions runner, utilizing the default `gemma3:4b` model. Next, the action fetches all public, non-archived repositories belonging to the authenticated user. It then iterates through these repositories, comparing the last commit date against any previously generated Jekyll posts. If a new commit is detected – indicating updated documentation – the action retrieves the repository’s `README.md` file. This `README.md` content is then sent to the local Ollama server to generate a full blog article. This article is meticulously formatted as a dated Jekyll `_posts` markdown file, complete with Jekyll frontmatter for metadata like title, date, and categories. Crucially, the action doesn’t simply concatenate the README; it utilizes a segmented prompting strategy with validation and repair logic to ensure a high-quality, consistent output. The generated post is then automatically committed and pushed back to the user's repository, ready for integration into their blog.

## Use Cases

This action provides significant value for Jekyll-based blogs that rely on documentation within their repositories. It’s particularly useful for developers maintaining technical documentation, project updates, or internal knowledge bases within GitHub repositories. Imagine a project using GitHub Pages to host documentation for an open-source library; this action can automatically generate blog posts summarizing new releases, feature updates, or bug fixes directly from the library’s README. Similarly, it’s ideal for individual developers documenting their personal projects or creating tutorials from their own code repositories. Furthermore, it streamlines the process of transforming technical blog posts from internal repositories into public-facing content, saving considerable time and effort compared to manual writing and formatting. Ultimately, this action empowers content creators to effortlessly publish engaging blog posts by leveraging the existing documentation within their repositories, making it a valuable tool for both individual developers and larger teams.

## Getting Started

To begin using the `ai-jekyll-posts-generation-action`, you’ll first need to ensure your Jekyll-based blog repository has workflow write permissions enabled. Navigate to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**. Next, create a `.github/workflows/generate-posts.yml` file within your Jekyll repository, utilizing the example workflow provided. Finally, you can either manually trigger the workflow through the **Actions** tab → **Daily Repo Article Generator** → **Run workflow** button or wait for the scheduled execution – currently set to run daily at 8 AM UTC – outlined in the workflow definition. This will automatically scan your public repositories, generate articles, and publish them to your blog.

## Conclusion

This action provides a powerful and automated way to transform your public GitHub repository documentation – specifically README files – into engaging blog content for your Jekyll-based site. It's ideal for developers, technical writers, and anyone who wants to easily share the insights contained in their projects. If you’re looking for a streamlined method to populate your blog with fresh, AI-generated articles directly from your code repositories, this project offers a compelling solution, and I encourage you to explore its capabilities to unlock a new level of content creation efficiency.