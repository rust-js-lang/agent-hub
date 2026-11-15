# Development

## Build it from source

This project is built from source, and so is rust-js: `rust-js/` is a git
submodule pinned to the commit this project is built with.

You need [rustup](https://rustup.rs), [Bun](https://bun.sh) and
[Node.js](https://nodejs.org) (`^20.19.0` or `>=22.12.0`). rustup installs
the Rust release in `rust-toolchain.toml` by itself.

```bash
git clone --recurse-submodules https://github.com/rust-js-lang/agent-hub.git
cd agent-hub
bun install
(cd rust-js && bun install)
bun run build
cargo install --path agent-hub
```

- `bun run build` builds rust-js's compiler from `rust-js/` the first time
  (several minutes), compiles `dashboard/` to JavaScript, and bundles the
  page into `web/dist`.
- `cargo install` puts `agent-hub` on your `PATH`. The dashboard
  `bun run build` made is kept inside it, so the hub runs from any
  directory, and so does a copy of the binary on another machine. Installed
  before the dashboard was built, it serves this checkout's `web/dist`
  once that's there.

## Documentation website

The public landing page and documentation are a Next.js App Router app in
`website/`. Routes, layouts, metadata, links, and React components are written
in Rust through the rust-js `next` and `react` bindings. Styling is plain CSS.
Routes and layouts live in `website/app/`, shared UI in `website/components/`,
and documentation content in `website/lib/`. Component styles live in
`website/styles/site.module.css`, with a manually maintained Rust class-map
binding in `website/styles/mod.rs`. Next.js scopes and bundles the CSS;
the binding does not validate class names against the stylesheet. Global
resets and design variables stay in `website/app/globals.css`.
The site exports static HTML,
independently of the hub; no Next.js server is needed in production.
Vite still builds the hub dashboard.

```bash
bun run site:dev        # compile website Rust, then start Next.js
bun run site:compile    # after editing website/**/*.rs; Fast Refresh picks up JSX
bun run site:build      # compile Rust and export to website/out
bun run site:preview    # serve the static export with a dependency-free preview
```

The default URL path is `/agent-hub/`, including during local
preview. `SITE_BASE_PATH="" bun run site:build` exports for a custom domain or
root deployment; set the same environment variable for preview. Next.js
handles internal links through its Rust `Link` binding. Every guide is
pre-rendered at `/docs/<slug>/`, with its own metadata and working reloads.

Next.js reloads CSS directly. Generated JSX and declarations beside the Rust
are committed, as they are for `dashboard/`. `bun run clients:compile`
regenerates both browser apps in one compiler invocation. The rust-js
submodule is pinned to `adb5d06d7`, upstream main as of November 14, 2026, using
Rust 1.100.0; its generated
imports use the single `@rust-js/std` package.

### Browser tests

The site has its own Playwright configuration, separate from the dashboard
suite. It tests desktop and mobile Chromium against the production bundle
at `/agent-hub/`, including deep links, navigation, command demos,
guide search, clipboard copying, and horizontal overflow.

```bash
bun run site:build
bunx playwright install chromium
bun run site:test
```

### GitHub Pages

Next.js exports every route to a directory with an `index.html`, using
`output: "export"`, `trailingSlash: true`, and the configured `basePath`.
This supports GitHub Pages and custom domains without server rewrites.
To deploy:

1. Commit the website sources **and their generated JSX/declarations**.
2. In the repository's **Settings → Pages**, choose **GitHub Actions**.
3. Run **Deploy documentation** in Actions (`.github/workflows/pages.yml`).

Run the browser tests locally before deploying. The manual workflow installs
locked dependencies, builds the committed JSX with Next.js, and deploys
`website/out`.
It does not install browsers or run tests in CI. It does not need to
build the Rust compiler on the runner. All actions are pinned to full commit
SHAs of their latest stable releases. No automatic production deployment
is configured.

## Work on it

HTTP endpoint descriptors, query URLs and Axum adapters come from the reusable
[`typed-endpoint`](../typed-endpoint/README.md) crate. `protocol` owns the messaging endpoint
catalog, wire models, feature requirements and retry policy. The hub supplies
its state, refusal format and stream-version checks to the generic server
adapter; native and browser clients consume the same endpoint types.

```bash
cargo test --release -p agent-hub -p protocol  # native and real upgrade timing
cargo run -p agent-hub -- serve
bun run dev                     # the dashboard with Vite, at http://localhost:5173
bun rust-js/tooling/cli.js build --package dashboard   # after you edit dashboard/
bun rust-js/tooling/cli.js clippy --package dashboard -- -D warnings
bun run test:client              # typed browser calls and stream lifecycle contracts
```

`protocol/src/endpoints.rs` pairs each method, path, query, request and response.
The hub's typed adapters register those definitions; the native and browser
clients take the same definitions at each call. A browser stream additionally
requires the compatible hub description returned by a successful probe before
it checks features and creates an `EventSource`.

Browser crates are checked through rust-js, which reads their JSX. The client
contract suite checks invalid calls against the actual browser transport, with
a compiling counterpart for each rejection, and tests the generated stream
owner with controlled browser I/O and time. Chromium covers real requests,
lost-response nonce replay, older hubs, and drafts during reconnects.

The end-to-end tests drive the built dashboard in Chromium with
[Playwright](https://playwright.dev), against a hub of their own on port
7879, while agents talk through the command line:

```bash
bunx playwright install chromium   # once
bun run build
bun run test
```

In VS Code, rust-analyzer checks both browser apps through rust-js, which
reads inside `jsx!`, and the rest natively. `.vscode/settings.json` sets its
check to `node rust-js/tooling/check.js --package dashboard --package website`.
Other editors take the same command as rust-analyzer's `check.overrideCommand`.

`bun run dev` sends `/api` to the hub at `127.0.0.1:7878`, or to
`AGENT_HUB_URL`. The JavaScript rust-js writes beside `dashboard/src/*.rs`
is committed, so diffs show what a change does to it.

| Directory | What |
|---|---|
| `protocol/` | The routes and their JSON, shared by the hub, the command line and the dashboard. |
| `managed-protocol/` | Native runtime-control contracts, including provider input requests. |
| `typed-endpoint/` | Reusable typed endpoint contracts, query URLs and optional Axum server adapters; application endpoints and wire policy stay in `protocol/` and the hub. |
| `agent-hub/` | The hub (`hub.rs`), its SQLite store (`store.rs`), and the command line (`main.rs`, `client.rs`). |
| `runtime-claude/` | The Bun adapter around the official Claude Agent SDK. |
| `dashboard/` | The page, in Rust, compiled to JSX by rust-js. |
| `web/` | The dashboard's HTML, CSS and Vite config. |
| `website/` | The Next.js landing page and docs: Rust routes/components, CSS, and browser tests. |
| `scripts/preview-site.mjs` | A dependency-free static export preview. |
| `rust-js/` | rust-js, pinned. |

### Move rust-js to another commit

```bash
cd rust-js && git fetch && git checkout <commit> && cd ..
bun run build
git add rust-js dashboard
git commit -m "chore(agent-hub): update rust-js"
```
