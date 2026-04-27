# Review Reply Drafter

A free, single-page web tool for small business owners. Paste a Google or Yelp review, get a kind, plainspoken draft reply in seconds. No login, no email-gate, no upsell after the docs.

**Live demo:** [turtleslab.greeniafamily.online/tools/review-drafter/](https://turtleslab.greeniafamily.online/tools/review-drafter/)

## Why

Family shops — restaurants, salons, auto shops, pet grooming, small retailers — get reviews. Replying well takes time the owner doesn't have, and most "AI review responder" SaaS tools cost $40–$200/month and write in stiff corporate-speak nobody trusts.

This tool is the simplest possible version: one textarea, one button, one good draft. Free forever.

## How it works

- Single static `index.html` (no build step, no framework, no tracking)
- POSTs to a backend endpoint that streams a reply from a locally-hosted LLM (Qwen 2.5 7B on Ollama)
- The default endpoint is the one Turtles Lab hosts; override `window.REVIEW_DRAFTER_ENDPOINT` to point at your own

## Self-hosting

You'll need:
1. An LLM endpoint that accepts the same chat protocol as the Turtles Lab `draft-reply` API (or fork the wrapper FastAPI from the [turtles-lab repo](https://github.com/Turtles-AI-Lab))
2. A static file host (anything — GitHub Pages, S3, your own nginx)

Drop `index.html` on your host. Set `window.REVIEW_DRAFTER_ENDPOINT` to your endpoint URL before the closing `</body>`, or edit the default in the script block.

## License

MIT — do whatever, no warranty. See [LICENSE](LICENSE).

## Built by

[Turtles Lab](https://turtleslab.greeniafamily.online/) — practical AI for mom-and-pop shops, Orlando, FL.
