# Newtake Plugin

Newtake is an AI visual canvas: start from an idea, a script or a reference image and build the
result on a canvas you keep editing. This plugin connects Google Antigravity and OpenAI Codex to the
official Newtake remote MCP server at `https://mcp.newtake.ai/mcp` and ships four production
workflow skills.

## Features

- **Remote MCP Server (`https://mcp.newtake.ai/mcp`)**:
  - Sign in with your Newtake account via OAuth 2.0 + PKCE and work inside your own projects.
  - List, create, and open Newtake projects and canvases.
  - Discover live image, video, and audio models (`search_models`, `get_model`, `recommend_video_models`).
  - Create and arrange canvas nodes, write and edit scripts, and inspect timelines, groups, and media.
  - Submit and monitor image, video, and audio generation tasks (`generation_submit`, `generate_video`, `task_status`).
- **4 Bundled Skills**:
  - `newtake-use` — General visual & audio creation entry: generate images, videos, and audio, compare or benchmark models, read and edit canvas nodes, manage scripts/storyboards/timelines, and route specialized workflows.
  - `newtake-to-treatment` — Turn finished canvas work (images, video, audio, script, storyboard) into a paginated 16:9 HTML director treatment (`index.html` + `assets/` + ZIP).
  - `newtake-blender-live-action` — Narrative script and scene references → Newtake scene/character sheets → Blender 3D white-model camera previs → Seedance 2.5 live-action video.
  - `music-driven-product-ad` — Zen Piano soundtrack recording + 20-second one-take horizontal cross-section product ad in Seedance 2.5.

## Installation

### Google Antigravity

Install from the Antigravity Marketplace (`Customizations` → `Marketplace` → search **Newtake**) or via the Antigravity CLI:

```bash
agy plugin install /path/to/marketplace/plugins/newtake
```

When prompted, complete the Newtake OAuth sign-in in your browser.

### OpenAI Codex

```bash
codex plugin marketplace add https://github.com/newtake-ai/marketplace.git --ref main
codex plugin add newtake@newtake
```

## Example Prompts

- `"Show me my Newtake projects and canvases, then generate an image or video with the best available model"`
- `"Turn my Newtake canvas work into a 16:9 paginated director treatment"`
- `"Turn my script and scene references into Newtake images, Blender previs and a Seedance 2.5 live-action video"`

## License

MIT (see `LICENSE`). Bundled score `mendelssohn-wedding-march` in `skills/music-driven-product-ad` is CC BY-SA 4.0 (© 2017 Alexander Brock, Mutopia Project).
