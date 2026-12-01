# rajaashok.github.io

**The Notebook** — essays on AI infrastructure, data engineering, and product sense.

Live at **[rajaashok.github.io](https://rajaashok.github.io)**

## Posts

| Post | URL | Published |
|---|---|---|
| LLM Inference at Scale, Walked Through | [/llm-inference-at-scale](https://rajaashok.github.io/llm-inference-at-scale) | November 2026 |
| Claude Code, Decoded: The Project Structure in 15 Seconds | [/claude-code-project-structure](https://rajaashok.github.io/claude-code-project-structure) | July 2026 |
| The Master System Design Template | [/master-system-design-template](https://rajaashok.github.io/master-system-design-template) | July 2026 |
| Proxy Servers: Two Roles and Three Modes | [/proxy-servers-two-roles-three-modes](https://rajaashok.github.io/proxy-servers-two-roles-three-modes) | July 2026 |
| How an AI Chat Response Travels | [/ai-chat-system-design](https://rajaashok.github.io/ai-chat-system-design) | July 2026 |
| The DNA of a Forward Deployed Engineer | [/forward-deployed-engineer-dna](https://rajaashok.github.io/forward-deployed-engineer-dna) | July 2026 |
| Autonomous Chief Analytics Officer: An Agentic Org Idea | [/autonomous-cao-agentic-org](https://rajaashok.github.io/autonomous-cao-agentic-org) | July 2026 |
| AI Engineer Roadmap: From Foundations to Real Impact | [/ai-engineer-bfs-roadmap](https://rajaashok.github.io/ai-engineer-bfs-roadmap) | July 2026 |
| AI Agent Project: The Complete Architecture Map | [/ai-agent-project-bfs](https://rajaashok.github.io/ai-agent-project-bfs) | July 2026 |
| RAG Debugging Decision Tree | [/rag-debug-decision-tree-flint](https://rajaashok.github.io/rag-debug-decision-tree-flint) | July 2026 |
| Chunking for RAG: Interview Questions and Best Practices | [/chunking-best-practices](https://rajaashok.github.io/chunking-best-practices) | July 2026 |
| Don't Memorize 300 Problems. Memorize This Decision Tree. | [/dont-memorize-300-problems](https://rajaashok.github.io/dont-memorize-300-problems) | July 2026 |
| Your Next Data Center Weighs Three Pounds | [/three-pound-data-center](https://rajaashok.github.io/three-pound-data-center) | July 2026 |

## Structure

Plain HTML with zero build step. Long-form posts remain self-contained; the two HackProduct roadmap projects share one small responsive stylesheet and publish their original portrait reels plus lossless final frames.

```
index.html                             → home / project and post index
llm-inference-at-scale.html            → LLM inference at scale interview walkthrough (memory math, KV cache, autoscaling, cost)
claude-code-project-structure.html     → Claude Code repo structure visual guide
proxy-servers-two-roles-three-modes.html → forward vs reverse roles, three operating modes, and proxy vs VPN
ai-chat-system-design.html             → AI chat request, inference, streaming, and operations architecture
forward-deployed-engineer-dna.html     → Hatch's animated FDE visual guide
autonomous-cao-agentic-org.html        → detailed autonomous CAO concept blueprint
ai-engineer-bfs-roadmap.html           → detailed AI engineer roadmap project
ai-agent-project-bfs.html              → detailed AI agent architecture project
rag-debug-decision-tree-flint.html     → static RAG debugging decision tree + documentation
chunking-best-practices.html           → post (served extensionless by GitHub Pages)
dont-memorize-300-problems.html        → post (served extensionless by GitHub Pages)
three-pound-data-center.html           → post (served extensionless by GitHub Pages)
assets/roadmap-project.css             → shared responsive styling for roadmap projects
assets/proxy-forward-reverse-reel.mp4  → 14-second forward vs reverse proxy story reel
assets/proxy-types-reel.mp4            → the five proxies (roles + modes) reel
assets/proxy-*-final.png               → poster frames for the proxy reels
assets/claude-code-project-structure-dark-reel.mp4 → 15-second Claude Code project structure reel
assets/claude-code-project-structure-final.png     → final frame for the Claude Code structure reel
assets/llm-inference-at-scale-reel.mp4 → 30-second hand-drawn (Excalidraw-style) inference whiteboard reel
assets/llm-inference-at-scale-final.png → lossless 1080 x 1920 final whiteboard frame
assets/ai-chat-system-design-reel.mp4  → 8-second AI chat data-flow reel
assets/ai-chat-system-design-final.png → lossless 1080 x 1920 portrait frame
assets/ai-chat-system-design-storyboard.png → four-phase architecture storyboard
assets/*-reel.mp4                      → original 1080 x 1920 animated reels
assets/*-final.png                     → lossless 1080 x 1920 final frames
assets/autonomous-cao-agentic-org-structure.png → original 1491 x 1055 CAO concept diagram
assets/forward-deployed-engineer-dna-reel.mp4   → centered 1080 x 1920 Hatch reel
assets/forward-deployed-engineer-dna-final.png  → lossless final FDE guide
```

## HackProduct roadmap projects

Both roadmap pages are designed as durable visual references rather than simple video embeds:

- Native HTML5 playback for the complete animated BFS reveal
- Exact final reel frame preserved as a lossless, uncropped 1080 x 1920 PNG
- Direct links to the original MP4 and full-resolution image
- Detailed explanation of every roadmap or architecture stage
- Production review questions that connect the visual to AI-engineering judgment
- Responsive layouts tested for desktop and phone screens

## Hatch visual guides

The Forward Deployed Engineer project introduces Hatch, the HackProduct mascot, as a visual guide. The page includes:

- The approved centered 8.4-second dark-theme reel
- A lossless 1080 x 1920 final frame
- Detailed explanations of all six FDE qualities
- A discover, build, and transfer operating model
- Hiring signals and warning signs
- Direct MP4 and full-resolution PNG links

## Agentic analytics concept

The Autonomous Chief Analytics Officer page is explicitly presented as an idea for an early-stage startup that has usable data foundations but cannot yet support a complete analytics organization. It includes:

- The original full-resolution agentic organization diagram
- A supervisor-led workflow and nine bounded specialist contracts
- Read-only access, least privilege, security trimming, and sandboxing guidance
- Deterministic analytics, model routing, context paging, and cost controls
- Faithfulness, completeness, consistency, freshness, and reproducibility gates
- A phased rollout that begins with one trusted brief instead of nine agents
- Failure modes, human accountability boundaries, and a measurable launch scorecard

## Adding a post

1. Drop `new-slug.html` in the repo root.
2. Add a post card to `index.html`.
3. Commit — GitHub Pages publishes automatically.

## About

Written by [Raja Ashok Bolla](https://github.com/rajaashok) — data engineering leader by day, building [hackproduct.com](https://hackproduct.com) by night: LeetCode-style practice for product sense.
