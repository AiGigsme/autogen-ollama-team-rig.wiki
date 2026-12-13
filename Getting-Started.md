# Getting started

**1. Install [Ollama](https://ollama.com) and pull a model**

```bash
ollama pull qwen3:8b            # solid general default
# ollama pull qwen2.5-coder:32b # the heavyweight for code
```

The Ollama desktop app keeps a server running on `localhost:11434` automatically — you don't need to start it by hand.

**2. Serve this repo over localhost** (don't double-click `index.html`)

```bash
python3 -m http.server 8000
```

On macOS you can instead double-click **`serve.command`** — it serves the folder and opens your browser. First time only, you may need to make it runnable and allow it past Gatekeeper:

```bash
chmod +x serve.command                                   # if double-click does nothing
xattr -d com.apple.quarantine serve.command 2>/dev/null  # if macOS blocks it
```

See the README for the rest of the quick start and context-aware setup help.

Back to [[Home]].
