<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/svidas-logo-white-text.svg">
  <img alt="Svidas" src="images/svidas-logo-dark-text.svg" width="260">
</picture>

**Svidas protects websites and APIs, and tells you what to fix.** It is a web application
firewall, written in Rust and built in Europe, made for sites that were built quickly, often with
AI coding tools, by people who are not security experts.

Status: **early access. There is no public download yet.**

## What it is

- Svidas checks every visit before your site answers, and stops the ones that try to break in.
- It also checks what your site sends back, so secret keys and internal errors do not reach a
  stranger.
- It starts in log mode: it shows what it would block, and blocks nothing until you switch it on.

## Where it runs

The same engine runs everywhere:

- **Inside a Netlify site:** one file in your site's folder. Your site keeps its own address.
- **Windows app:** runs on your PC, with a dashboard.
- **Your own server:** in front of your site, with free automatic HTTPS certificates.
- **Cloudflare:** in front of any site, on Cloudflare's network.
- **Next.js and Express:** as an npm package inside your app.

## What it stops

- **Break-in attempts:** SQL injection (database commands typed into a form), cross-site scripting
  (planting a script in your page), command injection, tricks to read files on your server,
  Log4Shell, and requests that make your server fetch its own internal addresses.
- **Leaks:** when a page is about to send a secret key (Stripe, OpenAI, AWS and others), a database
  password or a raw error message, the visitor gets a plain error page instead.
- **Exposed files:** requests for files such as `.env` or the `.git` folder.
- **Open pages:** pages you mark as needing a login are checked for one.
- **Password guessing and bots:** limits per visitor, trap addresses that only scanners visit, and
  temporary blocks.
- **API misuse:** give it your API description and it refuses every call the API does not define.
  Without one, it drafts one from real visits.

## How it helps you fix things

- **A site checker** reports what anyone can already read on your site: secret keys in scripts,
  downloadable `.env`, `.git` and backup files, admin pages that open without a login, open
  Supabase tables. Each finding says how serious it is and how to fix it.
- **A fix prompt** turns what Svidas caught into a short ranked list to paste into your AI coding
  assistant.

## Attackers who change tactics

- It judges what a request would do, not which words it contains, so rewording an attack rarely
  helps.
- It remembers visitors: whoever keeps attacking is blocked for longer each time, from 5 minutes up
  to 24 hours.
- When one login attack is spread over many addresses, it recognises it as one attack.

## Results

- **99.7%** of 37,000 attacks blocked, and **0.067%** of 520,000 normal requests wrongly blocked
  (about 1 in 1,500), on open-appsec's public data.
- **93.7%** of attacks blocked and **0.05%** of normal requests wrongly blocked, on the public
  BlazeHTTP benchmark.
- When a caught attack was sent again in disguise, **98.2% to 100%** were still caught.
- Checking a typical request takes 10 to 20 millionths of a second.

### How we measured

We ran these tests ourselves, with blocking switched on: the open-appsec data with the default
settings, BlazeHTTP with the example settings file that comes with Svidas. Each dataset was split in
two. We improved Svidas while looking at one half only, and the numbers above come from the other
half.

- **open-appsec's WAF comparison data:** requests recorded while browsing real websites, plus sets
  of attacks. The half we report has 519,939 normal requests (348 wrongly blocked) and 36,962
  attacks.
- **[BlazeHTTP](https://github.com/chaitin/blazehttp):** the benchmark published by the makers of
  the SafeLine firewall, about 33,000 requests in all.
- **In disguise:** every BlazeHTTP attack Svidas caught, sent again in other encodings, in mixed
  case, with extra padding, and moved into a form or JSON.

Some sets go worse. Svidas blocks 21.8% of the OWASP Core Rule Set's own test requests, many of
which are a single suspicious word that Svidas lets through on purpose, and 26.5% of a nuclei list
that is mostly links to other sites.

## Limits

- No firewall stops everything, and Svidas does not fix your code for you.
- Very large floods need a big network, such as Cloudflare, in front.
- Inside Netlify, temporary blocks are weaker, so sites with logins are better off with Svidas in
  front.

## Privacy

Visitor addresses are shortened in the logs by default, and secrets are never written to a log.

## Licence

Free for one personal, hobby, non-profit or education site. More sites, and any site run by or for
a business, need a paid licence; businesses can try it free for 30 days. Svidas is proprietary
software. The name, the logo and the text here are not open source either.

## The name

From the Suda, a 10th-century Byzantine encyclopedia. For centuries scholars thought a man called
Suidas wrote it. We chose it because it is easy to say.

## This repository

It holds the downloads (once released) and the scripts that build them, not the source code.

- Found a security problem? See [SECURITY.md](SECURITY.md).
- How releases are made: [RELEASING.md](RELEASING.md).
