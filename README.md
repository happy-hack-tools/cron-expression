# Cron Expression Explainer — Happy Hack Tools

Explain any 5-field cron expression in plain English and see the next 5 run times.

## ▶ Use it live

**[https://tools.itsmeeamith.tech/cron-expression.html](https://tools.itsmeeamith.tech/cron-expression.html)**

No sign-up, no install — it runs in your browser.

## Features

- Plain-English breakdown of each of the five fields
- Next 5 scheduled run times computed for you
- Weekday and month names supported (MON, JAN…)
- Copy-ready explanation for runbooks and tickets

## How to use

Paste an expression like `30 2 * * 1-5`, hit **Explain cron**, and check the next runs match what you intended before deploying the job.

## Privacy

Your input is processed entirely in your browser — it is never uploaded, stored, or sent anywhere. The shared design script (`amith-design.js`) loads a public blog-post index from blog.itsmeeamith.tech for the Ctrl+K palette; it sends none of your input. The live site's analytics beacon is removed from this repo copy.

## Run it locally

This repo is the standalone source of the live tool — plain HTML, CSS and
JavaScript, no build step and no dependencies.

```bash
git clone https://github.com/happy-hack-tools/cron-expression.git
cd cron-expression
# then either open index.html in your browser, or serve it:
python3 -m http.server 8000
# → http://localhost:8000
```

Note: a few browser APIs (Web Crypto, clipboard) require a secure context,
so serving over `localhost` works better than opening the file directly.

## Tech stack

- Vanilla HTML / CSS / JavaScript (no framework, no build step)
- Shared Happy Hack design layer (`amith-design.css` / `amith-design.js`):
  animated network background, Ctrl+K palette, glass cards, reduced-motion safe
- Canonical/SEO tags point at the live tool so this copy never competes with it

## Part of Happy Hack Tools

One of 19 free browser tools for SOC analysts, security learners and CTF
players: **[https://tools.itsmeeamith.tech](https://tools.itsmeeamith.tech)**

Built by Amith Sandesh — [https://itsmeeamith.tech](https://itsmeeamith.tech)

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, learn from it.
