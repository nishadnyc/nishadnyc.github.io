---
layout: post
title: "github-stats"
date: 2026-11-28 16:44:36 +0000
categories: projects
excerpt: "Let’s face it: your GitHub profile stats aren’t exactly a closely guarded secret. You’ve got your co..."
---

Let’s face it: your GitHub profile stats aren’t exactly a closely guarded secret. You’ve got your contributions, your repositories, your followers—a snapshot of your activity that’s publicly available. But what if you wanted a way to visually represent that data, and even see how many people were checking it out, without revealing individual visitors? That’s the problem this project solves. 

The github-stats project delivers a dynamically generated GitHub profile stats card, bringing your key metrics—contributions, repositories, followers, languages—to life alongside a visitor counter. Crucially, the visitor count is stored anonymously in a secret Gist, ensuring privacy while still providing a tangible measure of your profile’s engagement.  You can customize everything from the card’s size and accent colors to the theme and even the avatar, all controlled through simple URL parameters. The entire system is designed to operate without external dependencies, relying solely on Python 3.  It’s a lightweight solution for developers and GitHub users seeking a visually appealing, automatically updated stats card for their own profiles. Deployment is straightforward—either through Vercel or Docker—requiring only a Gist ID, a GitHub personal access token, and an optional timezone setting.  This project is designed to operate responsibly within GitHub’s API rate limits, making it suitable for even high-traffic profiles.  It's a personal tracker, intended for visualizing your own GitHub presence.

## Project Facts

- **Repository:** [github-stats](https://github.com/nishadnyc/github-stats)
- **About:** Dynamic Fancy Github Stats Card Generator for your profile readme or any repo
- **Primary language:** Python
- **Topics:** github-profile-card, github-profile-readme, github-stats-card, github-stats-generator

## Overview

The github-stats project provides a dynamically generated GitHub profile stats card that not only displays your contributions, repositories, followers, and languages, but also counts the number of visitors to your profile – all without identifying individual users. My project leverages the GitHub public API at runtime to gather this data, storing only the count itself within a secret Gist. This design prioritizes privacy and efficiency, operating entirely within GitHub’s API rate limits. The card’s visual appearance – including size, accent colors, theme, and even a custom avatar – is completely customizable via URL parameters. Essentially, it’s a convenient way to track the views of your GitHub profile, offering a visually engaging and automatically updated representation of your activity. Deployment is straightforward via Vercel or Docker, requiring only a Gist ID, a GitHub personal access token, and an optional timezone configuration.  This streamlined approach, utilizing only the Python 3 standard library, makes it accessible for developers and GitHub users alike, allowing them to easily monitor the interest in their projects.

## Key Features

This project delivers a dynamic and visually appealing GitHub profile stats card, and it does so with a clever visitor counting system. Here are the core features:

*   **Dynamic Profile Stats:** The card automatically pulls data about your GitHub profile, displaying your contributions, the number of repositories you've created, the number of followers you have, and the top programming languages you use. This information is fetched in real-time via the GitHub public API, ensuring your stats are always up-to-date.

*   **Customizable Appearance:** You can tailor the card's appearance extensively through URL parameters. You can adjust the size (small, medium, or large), choose accent colors, select a light or dark theme, and even upload a custom avatar to replace the standard GitHub avatar, giving you full control over the card's look and feel.

*   **Secret Visitor Counting:** The most unique aspect is the integrated visitor counter. This counter operates completely independently of the stats, storing the number of times the card has been loaded in a secret Gist.  The count increments with each load, providing a silent and unobtrusive measure of your profile's visibility, all without collecting any personally identifiable information. This is achieved by reading and writing to this Gist, managed silently by my project.

## How It Works

The github-stats project operates by dynamically fetching a user’s GitHub profile statistics and displaying them in a visually appealing card. At its core, the project utilizes the GitHub public API at runtime to gather data like contributions, repositories, followers, and languages. This data is then stored solely in a secret Gist, containing only the current visitor count – a single, immutable JSON object. 

The process begins with a request to generate the stats card. The Python 3 standard library is employed to make API calls to GitHub, retrieving the desired data. Crucially, each time the card is loaded, the server reads the visitor count from the secret Gist, increments it, and then writes the updated count back to the same Gist. This mechanism ensures the visitor count is continuously updated without relying on any external data sources. 

The card’s appearance – including its size, accent colors, theme, and avatar – is customizable via URL parameters. This allows for a personalized user experience.  The system is built to operate reliably within GitHub’s API rate limits, designed for sustained functionality even with a significant influx of requests, and it’s primarily intended for personal tracking of profile views. The core component is a simple, self-contained system that leverages the GitHub API efficiently, ensuring that only the visitor count is ever persisted.

## Use Cases

The github-stats project offers a versatile way to showcase your GitHub presence. For example, you could easily embed a card in your profile README to track the number of times your profile is viewed, giving you a tangible sense of engagement with your work. Developers might use it to monitor the popularity of a specific repository, seeing how many people are visiting its details. Furthermore, you could tailor the card's appearance – choosing a specific accent color, theme, or even using a custom avatar – to perfectly match your brand or personal style. It’s also a fantastic tool for self-assessment, allowing you to gauge the interest in your open-source projects or personal portfolio.  With customizable parameters, you can even create distinct cards for different projects, comparing their visibility. Ultimately, this project provides a simple and effective mechanism for visually tracking and celebrating your GitHub activity, creating a personalized and engaging profile experience.

## Getting Started

This project allows you to display a dynamic GitHub profile stats card that also counts your visitors—without identifying them. To get started, you’ll need a GitHub personal access token (classic) and a secret Gist to store the visitor count. Let’s walk through the setup.

First, create a secret Gist on GitHub. Name it `counter.json` and set its content to `{}`. Copy the long hex string from the Gist's URL – this is your `GIST_ID`. Second, create a GitHub personal access token (classic) with only the `gist` scope and no expiry.  Finally, you'll need to set two environment variables: `GIST_ID` and `GH_TOKEN`. You can do this when deploying your project via Vercel or Docker, specifying these values in the environment variables section of your hosting platform. 

You can customize the card’s appearance using URL parameters, such as `?size=lg&accent=#8b00d6` to create a large purple card, or `?bg=#f6f8fa&text=#1f2328&accent=#0969da&border=#d0d7de&glow=#0969da&streak=#cf222e` to set a light theme. The card will dynamically update its statistics, providing a live view of your GitHub profile. Deploying your own instance is straightforward through Vercel or Docker, ensuring a continuously updated stats card.

## Conclusion

The github-stats project offers a delightful and surprisingly accurate way to track views of your GitHub profile, providing a unique and engaging metric for developers and GitHub users alike. If you’re interested in a visually appealing, automatically updated stats card that doesn’t rely on external dependencies or complex configurations, I encourage you to give it a try – particularly if you value a tangible sense of your profile’s reach. With simple customization options and straightforward deployment, this project delivers a valuable, personal tool for monitoring your GitHub presence, and it’s ready to build your own personalized stats card today.