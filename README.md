# Currents

**AppADay #065 &middot; Category: Data Viz (D) &middot; 2026-07-11**

Turn a list of source-to-target amounts into a proportional Sankey diagram.

## What it does

Currents takes flows written as *from &rarr; to &rarr; amount* and lays them out as a Sankey diagram: nodes sized by throughput, ribbons sized by value, and columns arranged automatically by how deep each node sits in the graph. The diagram redraws live as you edit, and every ribbon runs a gradient from its source colour to its target colour so direction reads at a glance. Hover or tap any ribbon or node to dim everything else and trace that path through the flow.

It is a single self-contained `index.html` with no dependencies and no build step.

## Using it

Edit the flow rows in the side panel, or load one of three presets: a multi-tier **monthly budget**, **a day in hours**, or an **admissions funnel**. Give the diagram a title and an optional unit (for example `$` or `h`) that is folded into every label. Your work is saved in the browser automatically.

Export the finished diagram as **SVG** or **PNG** for sharing, or drop it into a slide.

## Importing data

The **Import data** button opens a modal that accepts a three-column table pasted directly, dropped as a file, or chosen from disk:

- **CSV / TSV** with columns `source, target, amount`. The delimiter (comma, tab, or semicolon) is detected automatically, quoted fields are handled, a header row is optional, and amounts like `$1,200` or `4h` are read correctly.
- **JSON** as either a plain array of `[source, target, amount]` rows or an array of `{ source, target, value }` objects. Common key aliases (`from` / `to`, `amount` / `weight` / `hours`) and the d3-style `{ "links": [...] }` shape are accepted.

A live preview reports how many flows were found before you commit, and you can either replace the current diagram or append to it.

## How the layout works

Node columns are assigned by longest-path depth (cycle-safe), pure sinks are pulled to the final column the way d3-sankey aligns them, and node ordering is refined with several barycenter sweeps to reduce ribbon crossings. Everything is drawn as SVG, so it stays crisp at any size and exports cleanly.

## Tech

Vanilla HTML, CSS, and JavaScript. SVG for the diagram, Canvas only for PNG rasterisation on export, and `localStorage` for persistence. Fonts are Space Grotesk, Inter, and Space Mono via Google Fonts.

## Part of AppADay

One complete, functional, mobile-friendly web app every day.
[augustineiacopelli.github.io/appaday](https://augustineiacopelli.github.io/appaday/)
