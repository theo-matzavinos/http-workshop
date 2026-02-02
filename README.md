# HTTP 1.1 — From TCP to the Browser

A **2+ hour** Reveal.js slide deck for web frontend engineers. Covers TCP basics, HTTP 1.1 message format, connections (keep-alive), and how the browser uses HTTP (XHR/fetch, CORS), plus a short HTTP/2 contrast.

**Format:** Talk-only; no hands-on labs. Speaker notes are included (press `s` for speaker view in Reveal.js).

## How to run

- **Option 1:** Open `index.html` in a browser (file://). Assets (diagrams in `assets/`) are loaded relative to the HTML file.
- **Option 2:** Use a local server for best compatibility (e.g. `npx serve .` or `python -m http.server 8000`), then open `http://localhost:8000`.

## Structure

1. **Introduction** (~5 slides) — Why HTTP 1.1, learning path, no prerequisites
2. **TCP basics** (~6 slides) — Reliable byte stream, ports, three-way handshake
3. **HTTP 1.1 message format** (~15 slides) — Request/response, methods, status codes, headers, framing, examples
4. **Connections in HTTP 1.1** (~5 slides) — Keep-alive, connection lifecycle, pool, pipelining
5. **XHR and fetch** (~14 slides) — API → HTTP mapping, same-origin vs cross-origin, CORS (simple + preflight), credentials
6. **How the browser loads resources** (~4 slides) — Page load, same-origin, blocking, cross-origin img/script/link
7. **HTTP/2** (~5 slides) — Same semantics, binary framing, multiplexing, HPACK
8. **Wrap-up** (~2 slides) — Recap, further reading

**Diagrams:** `assets/tcp-handshake.svg`, `assets/http-connection.svg`, `assets/cors-preflight.svg`

## Tech

- [Reveal.js](https://revealjs.com/) 5.2.1 (CDN)
- Theme: night
- Plugins: notes, markdown, highlight

No build step; single `index.html` plus `assets/`.
