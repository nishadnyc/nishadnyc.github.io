---
layout: post
title: "san-andreas-online"
date: 2026-12-03 11:00:32 +0000
categories: projects
excerpt: "Working with the existing MTA:SA engine often involved tedious manual configuration and limitations..."
---

Working with the existing MTA:SA engine often involved tedious manual configuration and limitations in accessing core systems. Developers frequently wrestled with complex ASI files and external plugins just to achieve desired results, a process fraught with instability and requiring constant tweaking. The result was a frustrating barrier to creating truly immersive and dynamic multiplayer experiences. San Andreas Online (SA:O) seeks to remove this friction, directly exposing GTA’s native AI, traffic, and single-player NPCs, transforming them into a shared multiplayer world orchestrated by one authoritative client. This approach unlocks unprecedented levels of control and customization, allowing for the creation of highly realistic and detailed game modes.

## Project Facts

- **Repository:** [san-andreas-online](https://github.com/nishadnyc/san-andreas-online)
- **About:** San Andreas Online: experimental GTA: San Andreas multiplayer engine, based on Multi Theft Auto, focused on larger worlds, expanded engine limits and new Lua capabilities.

## Overview

San Andreas Online provides a dramatically expanded multiplayer experience based on the MTA:SA Neon engine. Typically, developers and modders utilize it to access and manipulate GTA:SA’s core systems – including its AI, traffic, and single-player NPCs – within a shared multiplayer environment. This allows for the creation of significantly more realistic and complex gamemodes than achievable with standard MTA:SA. The project’s core functionality centers around the "Neon" system, which empowers developers to directly script GTA’s internal systems via Lua, giving unprecedented control over elements like culling zones and object physics. The client renders all visuals itself, eliminating the need for external plugins, and a toggleable settings menu manages a vast array of options. A key resource for users is the comprehensive documentation and Lua API available on the official wiki, providing detailed information on AI scripting, world expansion, and the project’s underlying technologies. The project's Discord server offers community support, and the included server browser enables easy connection to active servers.

## Key Features

San Andreas Online offers a wealth of exciting possibilities for modders and experienced developers. Here are some of the core features driving the project:

*   **Native AI Integration:** A central element of SA:O is the integration of GTA’s single-player NPCs and traffic into a shared multiplayer world. This utilizes GTA’s original AI systems, synchronized via a single authoritative client, dramatically expanding the scope and realism of the gameplay experience.

*   **Advanced System Control:** The “Neon” system allows developers to directly script GTA’s internal systems using Lua, granting unparalleled control over elements like culling zones, object physics, and foliage manipulation. This opens doors to creating highly customized and dynamic gamemodes.

*   **Expanded World Limits & Resource Management:** SA:O significantly expands the playable world, moving from approximately -3,000 to +3,000 to a massive -10,000 to +9,999.  Furthermore, resources like vehicle audio and foliage are now managed by the server, enabling dynamic and visually rich environments.

## How It Works

San Andreas Online’s core functionality revolves around scripting GTA’s native AI, traffic, and single-player NPCs directly into a shared multiplayer world. This is achieved through the “Neon” system, utilizing Lua scripting via the integrated CLI. The system allows developers to manipulate GTA’s internal systems – like culling zones, object physics, and even foliage – offering unprecedented control and customization. A key component is the integration of GTA’s AI, traffic, and single-player NPCs into a shared multiplayer world, running on one authoritative client. The project renders all visual elements itself, eliminating the need for ASI files or external plugins, and utilizes a toggleable settings menu to manage various options. This design dramatically expands the possibilities for creating realistic and complex gamemodes. The CLI facilitates AI agent coding, and a comprehensive Lua API provides access to the engine’s full functionality. Importantly, SA:O maintains a close relationship with MTA:SA’s upstream project, sharing code and utilizing its existing infrastructure, ensuring ongoing stability and development.  This architecture allows developers to build advanced gamemodes and explore the full potential of the GTA:SA engine.

## Use Cases

San Andreas Online offers compelling opportunities for advanced gamemode development. Developers can utilize the Neon system to directly influence GTA’s core AI, creating incredibly realistic traffic patterns and NPC behaviors within a shared multiplayer environment. Furthermore, the project allows for extensive customization of draw distance, lighting, and physics, letting developers fine-tune the visual experience dramatically. Specifically, one could script dynamic foliage manipulation and leverage the native culling zones for optimized performance. I've seen developers create incredibly detailed, immersive worlds using the project’s capabilities, pushing the limits of what’s possible within the GTA:SA engine.  It’s ideal for creating complex roleplay scenarios or highly detailed, persistent worlds, and the integrated tools significantly reduce development time.  Ultimately, SA:O empowers developers to build truly unique and complex gamemodes, unlocking unprecedented creative potential.

## Getting Started

To begin using San Andreas Online, simply download and run the Windows client installer. This will automatically install the necessary files and set up the environment. Once the installation is complete, launch the client, and you’ll be presented with the Neon main menu. From there, you can browse available servers through the server browser or directly connect to a server using its provided URL. Server owners should utilize the separate server package for launching a dedicated server instance. Both downloads can be found at the top of this page and are regularly updated to reflect the latest released version. Remember to consult the documentation and Lua API for comprehensive guidance on features and advanced configurations.

## Conclusion

San Andreas Online provides a unique opportunity for experienced MTA:SA developers and modders to delve into the core mechanics of the GTA:SA engine, unlocking unprecedented levels of customization and control. With its innovative Neon system and comprehensive Lua API, you can script GTA’s internal systems, manipulate AI, and create truly immersive and dynamic gamemodes. I’ve built this project to be a playground for pushing the boundaries of what’s possible with MTA:SA, and I invite you to join the community and contribute to its ongoing development.  If you're looking to create the most advanced and realistic San Andreas Online experience imaginable, this project is the perfect starting point.