# Log Lens

Paste raw server logs (WSO2 / Java / generic) and instantly see errors, warnings,
failed API calls, root causes and stack traces. Light and dark mode.

Everything runs in the browser. Logs are never uploaded anywhere.

## Run locally

    python3 serve.py          # then open http://127.0.0.1:8000

No packages to install (Python 3 standard library only).

## Structure

    public/index.html   page
    public/style.css    theme + layout
    public/parser.js    log parsing, issue grouping, hints
    public/app.js       UI
    serve.py            local test server
    vercel.json         Vercel config (serves ./public)
