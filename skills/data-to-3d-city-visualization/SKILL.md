---
name: data-to-3d-city-visualization
description: Turn personal or app data (post archives, usage stats, metrics) into a 3D visualization or explorable scene, such as a bar chart that tilts into a night city where each building is one record and height encodes a metric. Use when the user wants their data shown as a visual story, video, or interactive page.
---

# Data → 3D City Visualization

Map real data to a 3D scene. A common pattern: start from a familiar 2D chart, then transition into a 3D city where each record is a building and a metric sets its height.

## When to use

- The user has an export of their posts, analytics, or app data.
- The user wants a year-in-review, portfolio visual, or data story video.
- The user wants an interactive page to explore the data.

## Core workflow

1. **Optionally ask for a pitch first:** let the agent look at what performs well and propose what to make.
2. **Load the data** (for example an X archive `tweets.js`) and compute the metric per record or per period.
3. **Build the 2D view:** a plain chart (for example likes per week).
4. **Build the transition:** on interaction (drag), tilt the chart into a 3D city.
5. **Map data to geometry:** one building per record; larger metric means taller building.
6. **Add atmosphere:** night lighting, camera moves, labels.
7. **Render a video or ship the interactive page,** using real data only.

## Key prompts (from the source thread, as published there)

Two messages:

```text
i want to make a video that shows how great opus 5.6 is. pull up all the opus 5.6 posts that are doing pretty well on X, decide what to make, ideally something i'd like, and pitch it to me. you can use treg
```

```text
make it
```

Simplified reusable prompt:

```text
here's my X archive (tweets.js). make one html page with three.js: a plain bar chart of my likes, week by week. when i drag it, it tilts into a city at night where every building is one post, and more likes means a taller building.
```

Saved rules mentioned in the thread: 20–30 seconds, real data only.

## Execution rules

- Use only real data from the provided file; never fill gaps with invented values.
- State which metric drives height.

## Quality checklist

- [ ] The data loaded correctly and totals match the source.
- [ ] The mapping from metric to height is consistent and explained.
- [ ] The transition is smooth.
- [ ] The output respects the requested length.

## Source Case & Showcase

**Primary source:** [@yusukelp on X](https://x.com/yusukelp/status/2135307256954818919). Posted 2026-12-22 17:31 (Asia/Shanghai). At collection time: 15 likes, 162 views.

- **What was made:** the author turned 479 of their X posts into a city: every building is one post, and taller means more views. They sent two messages, one for the idea and one that said "make it"; the video was ready 25 minutes later.
- **Prompts:** published in the author's thread: [prompt post](https://x.com/yusukelp/status/2135307459510329792).

**Related case:** [@imeronn on X](https://x.com/imeronn/status/2135304813046862319) turned app data into a playable 3D town with Three.js.

No preview image was collected for these posts; see the original posts for the video.
