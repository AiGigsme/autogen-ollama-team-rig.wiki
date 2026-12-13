# How it works

Every AutoGen team is the same skeleton — a model client, a list of agents, a group chat with a stop rule, a task, a save line — so you end up cloning near-identical scripts and getting the details subtly wrong. The Team Rig writes that boilerplate for you and runs it, and it quietly handles the traps:

- **`str(result)` is not your deliverable.** Dumping the run object gives you the whole internal transcript wrapped in metadata. The Rig saves the *final agent's actual output* instead (or the clean transcript on request).
- **Termination is counted in messages, not rounds.** A cap of 16 across 4 agents is ~4 turns each (the task is message #1). A live diagram shows the math.
- **Agent names have rules** (no spaces/hyphens). The Rig sanitizes `Idea Generator → Idea_Generator` automatically and shows you the result.
- **Local browsers + Ollama need a handshake.** A `file://` page sends `Origin: null`, which Ollama rejects. The Rig detects how it was opened and tells you exactly how to fix it — which is why [[Getting-Started]] serves over localhost.

## Features

- **Visual team builder** — name, model (with RAM hints), task, and ordered agent slots with one-click role templates.
- **Live signal-chain diagram** — shows the round-robin loop and turns-per-agent as you build.
- **Code generator** — copy or download a clean, runnable AutoGen `.py` for any team.
- **Live runner** — streams each agent's turn from your local Ollama; collapsible reasoning blocks; stop mid-stream.
- **Clean exports** — final deliverable `.md`, full transcript `.md`, or structured `.json`.
- **8 preset teams** — content, coding, lead-gen, LinkedIn, X, YouTube, and two smoke tests. Load, run, remix. Runnable versions live in `examples/` in the repo.

Back to [[Home]].
