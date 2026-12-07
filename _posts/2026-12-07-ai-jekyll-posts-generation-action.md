---
layout: post
title: "ai-jekyll-posts-generation-action"
date: 2026-12-07 16:12:26 +0000
categories: projects
excerpt: "Automatically Generate Blog Posts from Your GitHub Repositories As a technical writer, I’ve been ta..."
---

# Automatically Generate Blog Posts from Your GitHub Repositories

As a technical writer, I’ve been tasked with documenting a fascinating GitHub Action designed to automate the creation of blog content directly from your public repositories. This project, aptly named “Daily Repo Article Generator,” streamlines the process of transforming your project’s README files into polished, dated blog posts, leveraging the power of the Ollama language model. Let’s explore how it works and its potential.

## What is the Project?

At its core, this GitHub Action aims to bridge the gap between your open-source projects and a readily available blog. It scans your public repositories for updates, extracts the information from their READMEs, and utilizes Ollama to generate full-fledged blog articles. The beauty of this system is that it operates entirely locally within the GitHub Actions environment, eliminating the need for external API keys or subscriptions. 

## Key Features

*   **Automated Content Generation:** The core functionality is automatic. The Action continuously monitors your repositories for updates, triggering article generation whenever a new commit is detected in a repository’s README.
*   **Ollama Integration:** The project relies on the Ollama language model, running locally inside the GitHub Actions runner. This makes the process fast and avoids external service costs.
*   **Jekyll Post Formatting:** The generated content is formatted as dated Jekyll markdown files, ready to be published directly to a Jekyll-based blog (like GitHub Pages).
*   **Smart Updates:** The Action intelligently manages updates: 
    *   It skips repositories that haven't been updated since the last generated post.
    *   It removes posts for repositories that have been deleted.
    *   It avoids creating duplicate posts, ensuring only updated content is published.
*   **Error Handling:** If a generation fails for a specific repository, the entire workflow fails, clearly indicating an issue. 

## Potential Use Cases

This project is incredibly versatile. Here are a few ways you could utilize it:

*   **Project Documentation:** Automatically create blog posts summarizing the features and usage of your projects.
*   **Tutorials & Guides:** Generate step-by-step guides based on your project's README content.
*   **Community Updates:** Keep your audience informed about the latest developments in your projects. 
*   **Personal Blog:**  Easily populate your blog with content derived from your open-source contributions.



## How it Works (Technical Overview)

The Action follows a straightforward process:

1.  **Ollama Setup:** It first installs and starts Ollama locally on the GitHub Actions runner, exposing it at `http://localhost:11434`.
2.  **Model Loading:** It then pulls the specified local Ollama model (currently `gemma3:4b` by default).
3.  **Repository Scanning:** The Action retrieves all public, non-archived repositories associated with the authenticated user.
4.  **Comparison with Existing Posts:** It compares each repository's last commit date with the existing post date for that repository.
5.  **README Fetching & Article Generation:** If a repo has a new commit, it fetches the `README.md` file and sends it to Ollama for content generation.
6.  **Post Creation:** Finally, it creates a new Jekyll markdown file (`_posts/YYYY-MM-DD-repo-name.md`) containing the generated article, frontmatter, and excerpt.
7.  **Cleanup:**  The action removes posts for deleted repositories.

## Workflow Details and Requirements

*   **Jekyll Blog:** The project is designed to integrate seamlessly with Jekyll-based blogs, such as those hosted on GitHub Pages. 
*   **Workflow Permissions:** The workflow requires “Read and write permissions” to the repository.
*   **YAML Configuration:** The workflow is defined in a YAML file (`.github/workflows/generate-posts.yml`). It schedules daily execution at 8 AM UTC.
*   **Inputs:** The workflow accepts several inputs, including the GitHub token, Ollama API key (though currently unused), the Ollama model name, and the Ollama host URL. 

## Setup Instructions

1.  **Enable Write Permissions:**  Navigate to **Settings → Actions → General → Workflow permissions** and select “Read and write permissions.”
2.  **Add the Workflow File:** Create a file named `.github/workflows/generate-posts.yml` in your Jekyll repository. The example YAML provided in the README is a good starting point.
3.  **Triggering:**  You can manually trigger the workflow through the **Actions** tab -> **Daily Repo Article Generator** -> **Run workflow**. Alternatively, the workflow will automatically execute according to its scheduled timing. 

## Generated Post Format

The generated posts adhere to a standardized Jekyll format:

```markdown
---
layout: post
title: "your-repo-name"
date: 2026-09-10 13:23:14 +0000
categories: projects
excerpt: "First 100 characters of the generated article..."
---

## Full article content here...
```

## Conclusion

This GitHub Action offers a compelling solution for automatically generating blog content from your projects. Its reliance on local Ollama and intelligent update logic makes it a powerful and efficient tool for developers and open-source contributors. 
