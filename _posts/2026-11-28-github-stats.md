---
layout: post
title: "github-stats"
date: 2026-11-28 16:44:36 +0000
categories: projects
excerpt: "I created github-stats to solve a simple problem: giving people a beautiful, informative snapshot of..."
---

I created github-stats to solve a simple problem: giving people a beautiful, informative snapshot of their GitHub activity without needing a complicated server setup. I noticed that many GitHub users wanted a visually appealing way to see their contributions, repositories, followers, and top languages, and I wanted to provide a tool that delivered exactly that. The core idea is straightforward – I use the GitHub public API to fetch the stats in real-time, storing only the visitor count in a secret Gist to avoid unnecessary data overhead. 

The result is a card that dynamically displays all this information, and with optional visitor tracking, it offers a truly personalized GitHub profile summary. Customization is key too; you can adjust the size, accent color, theme, and even use a custom avatar, all controlled through URL parameters. This project is designed for simplicity and efficiency, prioritizing accuracy and minimizing the need for extensive server-side infrastructure. Ultimately, github-stats delivers a personalized GitHub profile summary with real-time visitor tracking, making it a powerful tool for any GitHub user.

## Project Facts

- **Repository:** [github-stats](https://github.com/nishadnyc/github-stats)
- **About:** Dynamic Fancy Github Stats Card Generator for your profile readme or any repo
- **Primary language:** Python
- **Topics:** github-profile-card, github-profile-readme, github-stats-card, github-stats-generator

## Overview

github-stats is a dynamic GitHub profile stats card generator designed to provide you with a clear, visually appealing summary of your GitHub activity. My project essentially fetches your contribution data, repository information, follower count, and top languages directly from the GitHub public API at runtime, storing only the visitor count in a secure Gist. This means your card is always up-to-date and reflects your most recent activity. The project is targeted towards GitHub users seeking a streamlined way to visualize their profile metrics without the need for complex server-side infrastructure. 

You can customize the appearance of your card extensively using URL parameters, controlling elements like size, accent color, theme, and even incorporating a custom avatar. The visitor counting mechanism utilizes a secret Gist to track impressions, updating the count each time the card is loaded.  This approach allows for accurate visitor tracking without requiring any personal data to be collected.  The project is deployable through Vercel or Docker, offering a straightforward setup process requiring only the specification of the Gist ID and GitHub token environment variables. Ultimately, github-stats delivers a personalized GitHub profile summary with real-time visitor tracking, providing an engaging way to showcase your GitHub presence.

## Key Features

Here’s a breakdown of the core features that make `github-stats` so versatile:

*   **Dynamic Profile Stats:** The project automatically fetches your GitHub data – including contributions, repositories, followers, and top languages – to generate a real-time summary of your activity. This means you always have the most up-to-date information about your GitHub profile.

*   **Customizable Styling:** You can tailor the appearance of your stats card significantly. Using URL parameters, you can adjust the size (small, medium, or large), accent color, theme, and even replace your GitHub avatar with a custom image, ensuring the card perfectly matches your personal style.

*   **Visitor Tracking (Optional):** With a simple configuration, the project tracks the number of visitors who view your profile. This count is stored in a secret Gist, providing an intriguing insight into your GitHub profile’s popularity. The system is designed to prioritize privacy, ensuring no personal data is collected beyond the count itself.

## How It Works

The github-stats project dynamically generates a GitHub profile statistics card, displaying data like contributions, repositories, followers, and top languages. The core of this process relies on fetching data from the GitHub public API at runtime – this is what provides the up-to-date information for your profile. All that's stored is a single count within a secret Gist.

When a user requests a card, the system first retrieves the current visitor count from this secret Gist. Then, it dynamically creates the card’s markdown content using this count and the fetched GitHub data. The visitor counting mechanism operates by continuously reading and writing this single JSON file within the secret Gist.  Each time a user views the card, the server reads the current count from the Gist, increments it, and writes the updated count back to the Gist. This simple, persistent update creates the visitor count effect. The system utilizes a classic GitHub token for API access, streamlining data retrieval and ensuring a consistent workflow.  Deploying this project is straightforward, requiring only specifying environment variables for the Gist ID and GitHub token, allowing for flexibility across Vercel or Docker environments. Ultimately, the project delivers a personalized GitHub profile summary with a constantly updating visitor counter, all while prioritizing simplicity and efficient data storage.

## Use Cases

github-stats is incredibly versatile for anyone wanting a dynamic, personalized overview of their GitHub activity. I’ve found it particularly useful for developers who want a quick snapshot of their contributions, repositories, and follower count directly within their profile README. It's fantastic for sharing a visual representation of your GitHub presence with potential employers or collaborators – you can easily customize the look and feel with different sizes, accent colors, and even a custom avatar to make your card truly stand out. 

Beyond individual developers, it’s also great for open-source projects. Project maintainers can use it to showcase their community engagement and highlight key metrics. Furthermore, it’s a simple way for anyone to track their own activity over time, visualizing their streak and contributions with a single glance. The visitor counting feature adds an intriguing layer, though it’s important to remember that it relies on a secret Gist and provides an approximation rather than precise tracking. Ultimately, github-stats delivers a personalized GitHub profile summary with real-time visitor tracking.

## Getting Started

To get started with your personalized GitHub stats card, you’ll need to set up a few things. This project is designed for simplicity, and the process is straightforward. First, you’ll need a GitHub token – a classic token with the `gist` scope, and importantly, no expiry. This token allows the project to access the GitHub public API and store the visitor count in a secret Gist. You can generate this token within your GitHub settings under Developer settings, Personal access tokens, Tokens (classic), and by generating a new token with only the `gist` scope selected.  Finally, you need to set up two environment variables: `GIST_ID` – the long hex string from your secret Gist URL – and `GH_TOKEN` – the token you just created.  You can deploy this project via Vercel or Docker, simply specifying these two environment variables.  Once that's done, you can embed the generated markdown into your GitHub profile README.  With those steps complete, your stats card will dynamically display your contributions, repositories, followers, and top languages, alongside an optional visitor counter, and you can customize its appearance with URL parameters like size and accent color.

## Conclusion

Ultimately, github-stats delivers a personalized GitHub profile summary with real-time visitor tracking, achieved through a simple yet powerful system. This project is ideal for any GitHub user seeking an easily customizable and informative display of their activity, without needing complex server infrastructure. If you’re looking for a concise way to visualize your contributions, followers, and top languages while simultaneously tracking visitor engagement, I encourage you to deploy and experiment with this project – its efficient data storage and extensive customization options ensure a truly personalized experience. With just a few environment variables and a simple markdown integration, you can elevate your profile with this engaging and accurate profile summary.