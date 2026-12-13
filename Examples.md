# Examples — the 8 preset teams as runnable scripts

These are the Rig's preset teams exported as standalone AutoGen scripts in `examples/` — the same shape the in-app **Generated code** panel produces.

## Run them

```bash
pip install -r ../requirements.txt
ollama pull qwen3:8b          # most use this
ollama pull qwen2.5-coder:32b # test_autogen uses this
python content_team.py
```

Each script talks to your local Ollama on `localhost:11434`. These run from a terminal (the Python library, not the browser), so the `file://` CORS note in the README does **not** apply here.

| Script | Agents | Model | Output |
|---|---|---|---|
| `test_autogen.py` | Coder | `qwen2.5-coder:32b` | prints — single-agent smoke test |
| `multi_agent_test.py` | Coder → Reviewer | `qwen3:8b` | prints — minimal review loop |
| `coding_team.py` | Planner → Coder → Tester → Debugger | `qwen3:8b` | `weather_cli_tool.py` (final message) |
| `content_team.py` | Researcher → Writer → Editor → SEO → Publisher | `qwen3:8b` | `blog_post.md` (final message) |
| `lead_gen_team.py` | Researcher → Scraper → Analyzer → Email_Writer | `qwen3:8b` | `lead_generation_output.md` (transcript) |
| `youtube_team.py` | Idea → Script → Thumbnail → SEO | `qwen3:8b` | `youtube_video_package.md` (transcript) |
| `linkedin_team.py` | Idea → Writer → Editor → Optimizer | `qwen3:8b` | `linkedin_posts.md` (transcript) |
| `x_team.py` | Idea → Writer → Editor → Growth_Hacker | `qwen3:8b` | `x_twitter_content.md` (transcript) |

## Two save styles

- **Final message only** (`content_team`, `coding_team`) — saves the last agent's clean output (`result.messages[-1].content`). Use when one agent produces the finished artifact.
- **Full transcript** (the rest) — saves the whole conversation. Use when the deliverable is assembled across several agents.

Tweak the agents, task, model, or message cap in any file — or rebuild them visually in the Team Rig and re-export. Full table: `examples/README.md` in the repo. How the two paths work: [[Architecture]].

Back to [[Home]].
