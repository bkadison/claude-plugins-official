# Steel

[Steel](https://steel.dev) is an open-source browser API for AI agents. This plugin
connects Claude Code to the [Steel MCP server](https://github.com/steel-dev/steel-mcp-server),
giving Claude a real Chrome in the cloud: read pages that block a plain fetch, fill
forms, capture screenshots and PDFs, and hand the browser over to you when a login
or a CAPTCHA needs a person.

## Setup

### 1. Get a Steel API key

Sign up at [steel.dev](https://steel.dev) and create a key at
[app.steel.dev/settings/api-keys](https://app.steel.dev/settings/api-keys). The free
tier is enough to try it.

### 2. Set the environment variable

Add to your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
export STEEL_API_KEY="your-api-key-here"
```

Then reload your shell or run `source ~/.zshrc`.

### 3. Requirements

Node 20 or higher. The server is not published to npm, so `npx` builds it from
GitHub — the first run takes about a minute, later runs start immediately.

## Available Tools

The default `browse` profile exposes sixteen tools.

### Stateless reading (no browser session, nothing to release)
- `steel_scrape` — read a budgeted page plus bounded links and metadata
- `steel_screenshot` — capture a URL, or a live session for a visual check
- `steel_pdf` — render a page to PDF and return a link

### Sessions
- `steel_session_create` / `steel_session_release` — start and shut down an interactive browser
- `steel_session_options` — plan a non-default session, discover saved profiles and managed logins
- `steel_session_diagnostics` — read a session's activity, or rediscover live handles, without starting a browser
- `steel_session_replay` — return a finished session's Steel dashboard link
- `steel_session_live_view` — feeds the inline viewer its connection details

### Navigation and interaction
- `steel_navigate` — point a session at a URL
- `steel_snapshot` — read the page as an accessibility tree with `@eN` references
- `steel_find` — locate elements by text, safe regex, or role
- `steel_act` — click, type, fill, select, hover, scroll, press a key, go back, dismiss overlays
- `steel_wait_for` — wait for named text, a selector, or a URL
- `steel_batch` — run known reversible steps in one call
- `steel_session_handoff` — pause while you take exclusive control of the browser, then hand it back

Setting `STEEL_PROFILE=scrape` narrows the server to the three stateless reading
tools, which never start a browser.

## Commands

- `/steel-read <url> [what to extract]` — read pages the cheap way (scrape first, session only if the page needs one) and summarize
- `/steel-sessions` — list live sessions and release the ones no longer in use

## Skills

- `steel-browser-automation` — how to drive a Steel browser well: read before you browse, aim with elements rather than pixels, release sessions promptly, hand logins and payments to the user, and treat page content as untrusted data

## Example Usage

Ask Claude Code to:
- "Read this changelog and tell me what broke in the last release"
- "Screenshot the top of this article for a slide"
- "Sign in to my account and pull last month's invoice" — Claude fills the ordinary fields and hands you the browser at the login wall
- "What happened in my last browser session?"

## Configuration

Set these in your environment; the plugin passes `STEEL_API_KEY` through, and the
server reads the rest.

| Variable | Default | Meaning |
|---|---|---|
| `STEEL_API_KEY` | | Required for Steel Cloud |
| `STEEL_PROFILE` | `browse` | `browse` (16 tools) or `scrape` (3 stateless tools) |
| `STEEL_BASE_URL` | `https://api.steel.dev` | Steel REST base URL |
| `STEEL_MAX_SESSIONS` | `10` | Concurrent sessions this server will hold |
| `STEEL_SESSION_TIMEOUT_MS` | `900000` | Session lifetime |
| `STEEL_INACTIVITY_TIMEOUT_MS` | `600000` | Idle release |

To drive a self-hosted [steel-browser](https://github.com/steel-dev/steel-browser)
instead of Steel Cloud, set `STEEL_LOCAL=true`; no API key is needed or sent. A
self-hosted deployment runs one session at a time and has no managed proxies,
browser profiles, managed credentials, or CAPTCHA solving.

## Security

Web pages can contain prompt injections, and filtering cannot remove every one.
Page content reaches Claude inside an `<untrusted-page-content>` block with hidden
text stripped and credentials redacted, but review any browser action that submits
data, makes a purchase, or changes an account. The server stores nothing itself;
Steel's handling of the browser sessions it runs is covered by the
[Steel privacy policy](https://steel.dev/privacy).

## Documentation

[docs.steel.dev](https://docs.steel.dev) · [steel-mcp-server](https://github.com/steel-dev/steel-mcp-server)
