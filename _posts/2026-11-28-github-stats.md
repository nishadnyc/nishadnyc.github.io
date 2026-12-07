---
layout: post
title: "github-stats"
date: 2026-11-28 16:44:36 +0000
categories: projects
excerpt: "GitHub Profile Statistics Card: An Overview This project, titled “github-stats,” provides a visuall..."
---

## GitHub Profile Statistics Card: An Overview

This project, titled “github-stats,” provides a visually appealing way to display your GitHub profile statistics, alongside a visitor count – without collecting or storing any personally identifiable information. It’s designed to be easily integrated into your GitHub profile README and offers a flexible way to customize the appearance of your card. 

**Purpose:**

The core purpose of this project is to generate a dynamic, visually rich card that showcases key metrics related to your GitHub activity. These metrics include:

*   **Streak:** Your consecutive days of contributing code.
*   **Contributions:** The total number of commits you’ve made to public repositories.
*   **Repositories:** The number of repositories you’ve created.
*   **Followers:** The number of people following your GitHub profile.
*   **Top Languages:** A breakdown of the programming languages you’ve used most frequently.
*   **Visitor Count:** A real-time count of GitHub profile views, achieved through a clever mechanism that doesn't identify individual visitors.

**Key Features:**

*   **Dynamic Generation:** The card's content is pulled from the GitHub public API at the time of rendering, ensuring accurate and up-to-date statistics.
*   **Customization:** The project offers extensive customization options through URL parameters. You can control the card’s size (small, medium, large), accent color, theme, avatar, tagline, and even which stats are displayed.
*   **Visitor Counting:** The visitor count mechanism is unique. It relies on a secret Gist that stores the total count, incrementing each time someone views your profile. No IP addresses or user data are ever collected.
*   **Multiple Deployment Options:** The project can be deployed on platforms like Vercel or Docker, or run locally for development purposes.
*   **Minimal Dependencies:** The code utilizes only the Python 3 standard library, minimizing complexity and dependencies.

**Potential Use Cases:**

This tool is perfect for a wide range of users including:

*   **Open Source Contributors:** Displaying your contribution metrics to showcase your involvement in open-source projects.
*   **Developers:** Monitoring your activity and progress on GitHub.
*   **Portfolio Builders:** Creating a visually compelling presentation of your development skills and achievements.
*   **Personal Branding:** Enhancing your GitHub profile with an attractive and informative statistics card.

**Card Customization**

The card can be modified using several URL parameters. These parameters will change the look of your card. Here’s a summary:
*   **size**: Changes the size of the card from small, medium or large.
*   **accent**: Changes the accent color of the card.
*   **bg**: Changes the background color of the card.
*   **text**: Changes the text color of the card.
*   **border**: Changes the border color of the card.
*   **glow**: Changes the glow color of the card.
*   **streak**: Displays or hides the streak counter.
*   **img**: Allows you to put a custom image for your card.
*   **username**: Allows you to change the username that is displayed on the card.
*   **hide**: Allows you to hide certain counters from the card.

**Further Details**

The project utilizes a secret Gist for storing the visitor count. This Gist is updated every time someone loads your card, contributing to the overall count. The counter itself is never stored, ensuring privacy.  The project relies on a classic token to access the GitHub API and write to the secret Gist.

To further improve the project, I would suggest implementing error handling for cases where the GitHub API is unavailable or the Gist cannot be accessed. It would also be beneficial to add logging to track API requests and potential issues.
