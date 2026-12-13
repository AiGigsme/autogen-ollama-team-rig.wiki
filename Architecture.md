# Architecture — two paths, one team definition

From `docs/overview.md` ("What it actually is" / "Under the hood") in the repo.

## The two paths

1. **Generated code.** The Rig emits exactly the AutoGen you would write by hand — same imports, same `RoundRobinGroupChat`, same shape — with the fiddly details already correct: valid agent identifiers, proper string escaping, the right imports. Copy it or download the `.py` to run with the real library or drop into a pipeline.
2. **Live runner.** A faithful re-creation of the round-robin loop in JavaScript, because a browser can't execute Python. It maintains the same shared conversation, feeds each agent its system prompt plus everything said so far, appends the reply, and cycles in order until the message cap or stop word fires — calling your local Ollama chat endpoint per turn and streaming tokens back. For everyday teams the behavior matches the exported script; for very long or unusual runs, export the `.py` and run real AutoGen.

The live runner is for fast iteration (try a team, watch it work, tweak a system prompt, all in seconds and offline); the code export is for version control or a production pipeline. One team definition, both paths.

## Underneath

- **Ollama** runs the models locally and exposes them over a simple HTTP API (`localhost:11434`).
- **AutoGen** (Microsoft) orchestrates the agents: its `RoundRobinGroupChat` holds a shared conversation and cycles through the agents in order until a stopping condition is met. Note the cap counts *messages* (the task is message #1), not rounds — the Rig's diagram shows the turns-per-agent math as you build.
- Everything lives in the single `index.html` — it has no dependencies of its own.

See also [[Examples]] and [[Troubleshooting]].

Back to [[Home]].
