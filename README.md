# Dashboard Visualization Tools

A collection of lightweight, offline-ready dashboard components and visualization templates designed for secure, internal environments.

## Features
- **Offline-Ready**: Built with localized ECharts dependencies (no external CDN required).
- **Responsive Layouts**: Modular grid-based layouts (3-column, multi-row).
- **Reusable Skills**: AI-assisted component generation (KPI cards, heatmaps, charts).
- **Customizable**: Parameterized components for flexible data integration and styling.


## Visual Themes & Styles
We offer a curated set of visual styles to ensure your dashboard matches your desired aesthetic.

| Theme | Description |
| :--- | :--- |
| **Electric Studio** | Professional, deep blue base with vibrant cyan accents, high-tech standard. |
| **Neon Cyber** | Futuristic, high-contrast, vibrant magenta and black aesthetics. |
| **Swiss Modern** | Minimalist, Bauhaus-inspired, clean typography, geometric clarity. |
| **Terminal Green** | Retro-inspired, developer-centric, hacker aesthetic. |

*Usage: Simply pass the theme name to our component skills to apply the style automatically.**

## Quick Start
1. **Download**: Clone or download this repository.
2. **Assets**: Ensure \ssets/echarts.min.js\ is present.
3. **Usage**: Use the \demo/dashboard_cn.html\ or \dashboard_en.html\ as your starter template.
4. **Integration**: Customize charts by modifying the \window.onload\ script block or by leveraging the pre-defined skills.

## Skills Integration
This project includes modular skill definitions in \.codex-plugin/skills/\.
- \heatmap-chart.yaml\: Parameterized heatmap generation.
- \iz-theme.yaml\: Visual theme management.

## License
MIT

## Project Structure
| Path | Description |
| :--- | :--- |
| /.codex-plugin/ | Plugin configuration and AI Skill definitions. |
|   /skills/ | Modular AI-assisted components (e.g., heatmap-chart.yaml, iz-theme.yaml). |
| /assets/ | Local static resources (e.g., echarts.min.js). |
| /demo/ | Dashboard templates (dashboard_cn.html, dashboard_en.html). |
| /docs/ | Project documentation and layout guides. |
| README.md | Project overview and usage instructions. | | Project overview and usage instructions. |


