# Profile README Customization & Services Guide

This repository powers the GitHub profile README for **[@prasanthkum22-PRO](https://github.com/prasanthkum22-PRO)**.

## File Inventory

| File | Purpose |
| :--- | :--- |
| `README.md` | Main GitHub profile page rendered on `github.com/prasanthkum22-PRO`. |
| `banner.jpg` | Custom dark obsidian-to-violet photo banner currently active in the hero section. |
| `assets/banner.svg` | Vector-only engineering banner alternative (swap `src="./banner.jpg"` → `src="./assets/banner.svg"` if you prefer a minimal chip graphic). |
| `assets/divider.svg` | Reusable semiconductor PCB trace separator used between README sections. |
| `assets/vlsi-flow.svg` | Dark-mode RTL-to-GDSII pipeline illustration for the **AI Shape Classifier** spotlight. |

## How to Customize

1. **Swap the hero banner:** In `README.md`, change `<img src="./banner.jpg" ... />` to `<img src="./assets/banner.svg" ... />` (or replace `banner.jpg`).
2. **Update the About Me card:** Edit the `const prasanth = { ... }` block in Section `01`.
3. **Update Featured Projects:** When `Avenito-` or new repositories are ready, replace their card copy and badges in Section `04` and pin your top 6 repos from your GitHub profile page.
4. **Update VLSI metrics:** If you run full FEOL DRC sign-off or additional simulation vectors in `AI-Shape-Classifier-RTL-to-GDSII`, update the honesty note and table in Section `03` and `assets/vlsi-flow.svg`.
5. **Keep color consistency:**
   - Background: `#0D1117`
   - Surface: `#161B22`
   - Primary purple: `#A855F7`
   - Accent violet: `#7C3AED`
   - Cyan highlight: `#22D3EE`
   - Text: `#E6EDF3`

## External Services Used

| Service | Usage |
| :--- | :--- |
| [Shields.io](https://img.shields.io/) | Tech stack, domain, action, and follower badges. |
| [Readme Typing SVG](https://readme-typing-svg.demolab.com/) | Animated hero subtitle (`JetBrains Mono`, `#22D3EE`). |
| [GitHub Profile Views Counter](https://komarev.com/ghpvc/) | Live profile view counter badge (`prasanthkum22-PRO`). |
| [GitHub Readme Stats](https://github-readme-stats.vercel.app/) | Contribution summary and top languages cards. |
| [GitHub Readme Streak Stats](https://streak-stats.demolab.com/) | Contribution streak card. |
| [GitHub Readme Activity Graph](https://github-readme-activity-graph.vercel.app/) | Contribution timeline graph. |
| [Capsule Render](https://capsule-render.vercel.app/) | Gradient waving footer graphic. |
| GitHub Raw (`raw.githubusercontent.com`) | Verified screenshots from `AI-Shape-Classifier-RTL-to-GDSII` and `Fingerprint-Attendance-System`. |
