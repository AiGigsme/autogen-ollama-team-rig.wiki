# Troubleshooting

## The one gotcha: serve over localhost

Opening `index.html` straight from disk makes it a `file://` page, and browsers send `Origin: null`, which Ollama blocks by default. **Served over `http://localhost`, Ollama trusts it automatically — no Ollama config needed.** That's the entire fix:

```bash
python3 -m http.server 8000
```

Verify with:

```bash
curl -i -H "Origin: http://localhost:8000" http://localhost:11434/api/tags | grep -i access-control
```

You want an `Access-Control-Allow-Origin` header back. The Rig also detects how it was opened and shows these exact commands if you skip the step.

*Only* if you can't serve over localhost and must use `file://`, allow all origins and restart the app: `launchctl setenv OLLAMA_ORIGINS "*"`, then quit and reopen Ollama.

## macOS: `serve.command` does nothing / Gatekeeper blocks it

```bash
chmod +x serve.command                                   # if double-click does nothing
xattr -d com.apple.quarantine serve.command 2>/dev/null  # if macOS blocks it
```

## Live run doesn't match the exported script exactly

Expected on very long or unusual runs: the live runner is a JavaScript re-creation of AutoGen's round-robin loop (a browser can't execute Python). For everyday teams the behavior matches; for the literal library behavior, export the `.py` and run real AutoGen. See [[Architecture]].

## Teams stop sooner than expected

Termination is counted in messages, not rounds — a cap of 16 across 4 agents is ~4 turns each, and the task itself is message #1. The Rig's live diagram shows the math as you build.

Back to [[Home]].
