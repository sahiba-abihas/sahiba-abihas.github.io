---
layout: page
title: Git Lumina
description: An interactive repository visualizer, built at NexHacks
img: assets/img/project-git-lumina.jpg
importance: 1
---

**[Try it out](https://ml72.github.io/Git-Lumina/)** · **[GitHub repo](https://github.com/ML72/Git-Lumina)**

Getting up to speed on an unfamiliar codebase takes forever. AI coding assistants can explain code, but usually as a wall of text. Git Lumina turns a repository into an interactive graph you can actually explore. Each file is a node, and imports, references and function calls are the edges between them.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/project-git-lumina.jpg" title="Git Lumina graph view" caption="Git Lumina visualizing its own codebase" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

**What it does**

- Upload a ZIP file or paste a GitHub URL, and Git Lumina parses the project into a graph. It handles more than 10 languages and formats, including TypeScript, JavaScript, Python, Java and C++.
- An AI guide called Cortex generates "Quests" that walk you through a project's entry points, main logic and utilities, flying the camera over to the most important files as it goes.
- Click any file to see what it depends on and where it's used.
- Navigate with your mouse, or hands-free with webcam gesture controls.

**How we built it**

React and TypeScript with Vite, Redux Toolkit for state and Material UI for the interface. The graph is rendered with Reagraph (WebGL), the Quests come from OpenAI models, and the gesture controls use MediaPipe. The hardest parts were parsing dependencies correctly across languages, and tuning the webcam controls so flying around in 3D felt smooth instead of disorienting.

Built at NexHacks with Maxwell Lee, Michael Li and Erica Han.
