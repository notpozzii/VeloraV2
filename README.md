# Velora V2

Velora V2 is a web desktop built with SvelteKit. It brings a tabbed browser with a built-in web proxy, an app launcher, and ten optional widgets into a single page.

Open a reference page from the dock, place a note beside it, and start a focus timer. A second search opens in a new tab in Velora’s browser, so you can switch between sources without moving your notes.

## Using the desktop

- **Launch an app or search the web.** Press `Ctrl+K` or `⌘K` to open the launcher. If a query also matches an app, press `Ctrl+Enter` or `⌘Enter` to search the web.
- **Arrange your workspace.** Move, resize, and minimize app windows. Open the Apps or Games library from the launcher, or add a shortcut to a site you use often.
- **Add widgets.** Right-click the desktop and choose **Add widgets**. Use the arrow keys on a widget’s move or resize handle for fine adjustments. Velora saves widget positions and notes in your browser.

## How search works

A search can arrive while the browser is still starting. The [desktop](src/lib/utils/os/desktop.svelte) sends the query to the existing browser window and waits for a matching acknowledgment. If no window responds, the desktop opens a new one with the query.

The [search bridge](src/lib/utils/browser/desktop-search-bridge.js) acknowledges requests immediately and processes them in order once the [browser](src/routes/slate/+page.svelte) is ready. It tracks recent request IDs so a retry won’t open a second tab for the same search. If one navigation fails, the next search can still run.

## Local development

Use Node.js 24 and Bun 1.4.2. From the repository root, install the dependencies and start Vite.

```sh
bun install --frozen-lockfile
bun run dev
```

Open the local URL Vite prints. Web browsing and third-party apps depend on external services.

### Run the desktop tests

These tests use the Node.js test runner and do not require a running server.

```sh
node --test tests/desktop-search-request.test.mjs tests/desktop-search-bridge.test.mjs tests/desktop-widgets.test.mjs tests/dock-resize.test.mjs
```

## Contributing

For a bug report, include your browser and version, steps to reproduce the issue, and what you expected to happen. For search issues, mention whether Velora’s browser was already open. When fixing a bug, add a regression test in [tests](tests/) that fails before the fix and passes afterward.
