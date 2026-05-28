# Tideglass Atlas

A cinematic ocean-intelligence showcase inspired by the Dapeng Bay monitoring experience.

[Tideglass Atlas Live](https://siri17219-collab.github.io/tideglass-atlas/#monitoring)

## Overview

Tideglass Atlas is a visual-first marine monitoring demo that blends atmospheric interface design with interactive earth visualization. It is designed to feel closer to a digital exhibition piece than a conventional dashboard, combining glassmorphism panels, live-style status cards, map transitions, and a floating globe to frame ocean data as a story.

The project is suitable for:

- marine data storytelling demos
- smart city or smart coast concept presentations
- environmental monitoring interface exploration
- portfolio work for spatial, data, or product design

## Experience Highlights

- Immersive monitoring view with layered glass UI and a sculpted global earth scene
- Multi-mode navigation spanning monitoring, ecosystem, and chat-style surfaces
- Motion-rich presentation with transitions, hover states, live-style counters, and ambient depth
- Static deployment friendly architecture that runs directly on GitHub Pages

## Stack

- Plain HTML, CSS, and JavaScript
- Local static assets for reliable deployment
- Three.js for globe rendering
- GitHub Pages for public hosting

## Live Site

Public site:

`https://siri17219-collab.github.io/tideglass-atlas/#monitoring`

Repository:

`https://github.com/siri17219-collab/tideglass-atlas`

## Local Preview

Run a local static server in the project root:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://127.0.0.1:4173/#monitoring
```

## Project Structure

```text
.
├── assets/
│   ├── chat/
│   ├── ecosystem/
│   ├── monitoring/
│   └── vendor/
├── index.html
├── .nojekyll
└── README.md
```

## Notes

This project is a static recreation and presentation-oriented prototype. It currently focuses on visual fidelity, interaction feel, and public accessibility rather than production data integration.

If needed, the next step can be wiring the monitoring widgets and chat surface to real APIs.
