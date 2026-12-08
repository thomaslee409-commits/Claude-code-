# Global Robotics Intelligence & Career Atlas

A database of robotics universities, labs, open-source hubs and companies that is verified against primary sources and updated continuously. It also holds a **72-hour robotics briefing published every 3 days**, written for an undergraduate in Robotics Engineering who is focused on **Manipulation**, **Aerial Robotics / Drones** and **Embodied AI**.

## Layout

| Path | What it holds |
|---|---|
| `reports/YYYY-MM-DD_issue_NN.md` | Briefing issues: Part A (72-hour radar plus deadline watch), Part B (entity dossiers), Part C (3-day checklist) |
| `database/entities_index.json` | Every tracked entity, its status (`queued` / `profiled`), key links and dates, and the next-issue rotation |
| `database/news_log.json` | Every reported news item, tracked deadline and screened-out item. Used to avoid duplicates |
| `CLAUDE.md` | Standing instructions plus the per-issue workflow |

## Issues

| # | Date | Dossiers | Radar highlights |
|---|---|---|---|
| [01](reports/2026-12-08_issue_01.md) | 2026-12-08 | CMU Robotics Institute · PX4/Dronecode · Physical Intelligence | AMD acquires Robotec.ai · Gazebo next-gen renderer and browser (WebAssembly) builds · IEEE Humanoids 2026 · Ma'anshan embodied-AI challenge · RoVLA · ETH SSRF closes Dec 16 |
| [02](reports/2026-12-08_issue_02.md) | 2026-12-08 | ETH Zurich + UZH RPG · Hugging Face LeRobot · Skydio | Wing × DoorDash 2027 expansion · FAR (simple world action model) · StereoViT · Skydio and ANYbotics internships open |

## Verification policy

Every claim links to a primary source. Anything that can't be confirmed is marked `[Unverified / Not Public]`. Numbers that authors or companies report about their own work are labelled *(author-reported)* or *(company-reported)*.
