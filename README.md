# Kanban

Free online Kanban board for planning work, tracking tasks and keeping your team aligned. Organize cards, share boards and see what needs attention next. Connect compatible AI assistants and ask them to retrieve boards, create or update cards, move tasks, archive or restore cards, and add comments.
## Features

- **Authentication**: Sign in with Google or GitHub. Sign-in happens on a separate auth server (OAuth 2.0 authorization code flow with PKCE); the app never sees a provider password. New people are created the first time they sign in.
- **User Profile**: Personalized experience with display names and avatars.
- **Multi-Board Support**: Create, rename, and switch between multiple Kanban boards.
- **Collaborative Access**: Invite members to boards with role-based permissions (Owner, Editor, Viewer).
- **Drag and Drop**: Easily move cards between columns using SortableJS (available for Owners and Editors).
- **Dark Mode**: Seamlessly switch between light and dark themes.
- **REST API**: Your boards and cards are persisted in a PostgreSQL database via a REST API.
- **Responsive Design**: Works on desktops, tablets, and mobile devices.
- **Card Management**: Add, edit, and delete cards with priority levels, due dates, custom labels, and rich-text (WYSIWYG) descriptions.
- **Rich-Text Comments**: Card comments support the same WYSIWYG formatting (bold, lists, links, code blocks, etc.) as descriptions.
- **Column Management**: Create new columns, rename existing ones, and delete columns with an integrated card transfer mechanism to prevent data loss.
- **Optimistic UI**: Instant visual feedback for actions like moving cards, with background synchronization to the API.
- **Data Portability**: Export your entire board state to a JSON file and import it back to restore your data or move it between browsers.
- **Search Function**: Quickly filter cards across all columns by keyword (title, description, or labels).
- **AI Assistant Integration (MCP)**: Connect tested assistants Google Gemini, Anthropic Claude and xAI Grok. OpenAI ChatGPT and Cursor are not yet verified; they may work depending on their MCP support and configuration. Authorized assistants can use supported Kanban tools to list boards, inspect and manage columns/cards, move tasks, and work with comments using the user's existing permissions.



**Scope note:** The AI/MCP features described here connect assistants to the Kanban application through the separate Webtools Kanban MCP service. They do not configure or verify the separate Homelab Management MCP service, which has its own OAuth resource, `homelab.read` scope, identity allowlist and deployment. A successful Kanban connector test must not be treated as proof of Homelab MCP compatibility.

## Project Structure

```text
.
├── index.html          # Landing page and AI/MCP feature overview (links to the app)
├── kanban.html         # App shell; loads static UI partials before app initialization
├── privacy.html        # Privacy Policy, including OAuth and AI/MCP data disclosures
├── terms.html          # Terms of Use, including AI/MCP integration terms
├── CLAUDE.md           # AI development guidance
├── README.md           # Project documentation
├── LICENSE             # License information
└── src/
    ├── components/
    │   ├── auth-view.html
    │   ├── app-header.html
    │   ├── profile-menu.html
    │   ├── board-toolbar.html
    │   └── modals/
    │       ├── create-card-modal.html
    │       ├── card-detail-modal.html
    │       ├── delete-card-confirmation.html
    │       ├── about-modal.html
    │       ├── delete-column-confirmation.html
    │       ├── members-modal.html
    │       └── archived-cards-modal.html
    ├── css/
    │   └── style.css    # Custom styles complementing Tailwind CSS
    └── js/
        ├── bootstrap.js      # Loads partials before app.js
        ├── partial-loader.js # Fetches and inserts static HTML partials
        ├── app.js            # Small application controller and startup lifecycle
        ├── app/              # Extracted application feature modules
        │   ├── events.js     # DOM event wiring and UI interaction handlers
        │   ├── board-interactions.js # Board rendering, sorting and filtering
        │   ├── card-actions.js # Card CRUD, detail editing, comments and archive flows
        │   └── data-transfer.js # Board JSON import/export
        ├── config.js        # Environment-specific API, auth and OAuth callback configuration
        ├── api.js            # REST API client for data persistence (ApiClient class)
        ├── auth.js           # OAuth 2.0 code flow with PKCE and token handling
        ├── ui.js             # Stable UI facade and shared editor state
        ├── ui/               # Focused UI implementation modules
        │   ├── dom.js        # DOM references captured after partial loading
        │   ├── board-view.js # Board-level rendering and empty-state controls
        │   ├── board-cards.js # Column and card HTML rendering
        │   ├── app-state.js  # Theme and card-count UI helpers
        │   ├── modals.js     # Create-card, confirmation, About and archive modal lifecycle
        │   ├── members.js    # Profile header and board-member rendering
        │   ├── content-renderers.js # Board switcher, comments and archived-card rendering
        │   ├── inline-edit.js # Plain-text and rich-text inline editors
        │   └── card-detail.js # Card detail modal and comment composer
        ├── ui-security.js    # Plain-text escaping decorators for UI renderers
        ├── ui-edit-preservation.js # Retry-safe inline-edit behavior
        ├── ui-editor-lifecycle.js # Quill lifecycle cleanup for card details
        └── editor.js         # Quill wrapper and rich-text sanitizing/rendering helpers
```

## Frontend Environments

`src/js/config.js` is the single source of truth for frontend environment endpoints and the OAuth callback URL. It selects configuration by the exact frontend hostname:

- The homelab shared Pages frontend (`https://pages.ikoyski.top/kanban/`) uses the homelab API Gateway and auth server, with callback `/kanban/kanban.html`.
- Render (`webtools-test-kanban.onrender.com`) uses the Render test API Gateway and auth server, with callback `/kanban.html`.
- Local development (`localhost` and `127.0.0.1`) retains the existing production API/auth endpoints and resolves the callback against the local origin.

`api.js` and `auth.js` consume this configuration; they must not independently detect the hostname or construct the OAuth redirect URI. Unknown hostnames fail explicitly rather than silently selecting an environment.

## Tech Stack

- **HTML5**
- **Tailwind CSS** (via CDN)
- **JavaScript (ES6 Modules)**
- **SortableJS** (for drag-and-drop)
- **Quill** (WYSIWYG rich-text editor for card descriptions and comments)
- **DOMPurify** (sanitizes rich-text HTML before it's rendered)
- **OAuth 2.0 + PKCE** (Google and GitHub sign-in through the auth server)

## Rich Text (WYSIWYG)

Card descriptions and comments are edited with a [Quill](https://quilljs.com/) editor (bold,
italic, underline, strike, ordered/unordered lists, blockquote, inline code, code block, and
links). `src/js/editor.js` is the only module that talks to Quill/DOMPurify directly:

- `createRichEditor()` mounts an editor and returns `getHtml()` / `setHtml()` / `isEmpty()`.
- Saved content is a small, fixed subset of HTML (`normalizeEditorHtml`) — Quill's internal
  markup (e.g. `data-list` attributes, code-block containers) is converted to plain `<ul>/<ol>`
  and `<pre><code>` before it's sent to the API.
- Anything rendered back to the page — descriptions, comments, both from this API and from
  older plain-text data — goes through `toDisplayHtml()`, which runs DOMPurify with a fixed
  allow-list (`p, br, h1-h3, strong/b, em/i, u, s, code, pre, blockquote, ul/ol/li, a`, `href`
  only). Legacy plain-text content (saved before this feature existed) is detected and
  rendered as plain paragraphs rather than raw HTML.
- Card previews, the archived-cards list, and the search box use `toPlainText()`, a flattened,
  tag-free version of the content, so list views never show markup.
- The API itself stores and returns `description`/`content` as opaque strings — it does not
  know or care whether they're HTML. All sanitization happens client-side, at render time, so
  it stays effective even if the HTML in storage is ever edited directly or written by another
  client (see the backend's `CLAUDE.md`/`README.md` for the storage side of this).

## Getting Started

No installation or build process is required. For local development, serve the repository over HTTP:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` for the landing page or `http://localhost:8000/kanban.html` for the app. The app uses `fetch()` to load its HTML partials, so `kanban.html` must not be opened directly with `file://`.

## Development

This is a vanilla JavaScript project with ES6 modules and CDN-hosted dependencies. Static UI fragments are stored under `src/components/` and loaded at runtime by `src/js/partial-loader.js`. The bootstrap module waits for all (including nested) partials before importing the application controller. No frontend framework or build step is required.

- **Styling**: All layouts are built with Tailwind CSS.
- **State**: The application state is maintained as a central object and synchronized with a REST API.
- **Interactions**: UI events are handled via a mix of direct listeners and custom browser events.

## Screenshots

<img width="978" height="567" alt="kanban-darkmode" src="https://github.com/user-attachments/assets/4133b1c9-ab2a-4c53-8409-cba356ff90a4" />
<img width="980" height="567" alt="kanban-lightmode" src="https://github.com/user-attachments/assets/82134587-d91b-4054-82b9-b3da98e4d7bd" />
<img width="2720" height="2640" alt="kanban_request_flow_v3" src="https://github.com/user-attachments/assets/f5a2506c-9a20-4a75-b348-05a6c18b5a98" />
<img width="2720" height="2320" alt="kanban_platform_with_observability" src="https://github.com/user-attachments/assets/7759791f-c4e9-42f7-b1df-3aa25ef2c3f3" />

## Authentication and API Architecture

This repository contains the browser-based frontend only. Authentication and Kanban data APIs are provided by separate services:

- **Authentication server**: `https://auth.ikoyski.top`. The frontend uses the pre-registered public OAuth client `kanban-web` with the authorization-code flow and PKCE. Google and GitHub sign-in are handled by the authentication server; the frontend does not collect provider passwords.
- **Kanban API**: `https://api.ikoyski.top/kanban-backend`. The frontend calls versioned endpoints under `/v1/...` and sends the OAuth access token as a Bearer token. The backend remains responsible for authorization and persistence.
- **Browser token storage**: the access token and expiry are stored in local storage under `kanban-auth`. The temporary PKCE verifier and OAuth state are stored in session storage under `kanban-auth-pending` while the sign-in redirect is in progress. The profile is loaded from the authenticated API rather than decoded from the access token.

The frontend is not the MCP server. MCP support is provided by the separate Kanban MCP service, which validates the user's access token and forwards authorized operations to the Kanban API. The MCP service is designed to be stateless; it does not replace the backend's authorization checks or use a shared user identity. The available tools depend on the MCP service version and the connected AI client. The API Gateway supports both the modern MCP protocol (2026-07-28) and the established legacy Streamable HTTP protocol (2025-11-25), routing requests that carry the modern protocol-version header to the modern transport and using the legacy route for all other requests as the compatibility fallback.

## AI Assistant Integrations

Google Gemini, Anthropic Claude and xAI Grok have been manually tested against the MCP integration. OpenAI ChatGPT and Cursor have not yet been verified; compatibility depends on each client's MCP support and configuration. Users connect through the separate MCP endpoint and authorize access before the assistant can invoke available tools. After authorization, an assistant can invoke the MCP tools exposed by the service. These may include listing boards, reading board details, creating or updating cards, moving cards, managing columns, archiving/restoring cards and working with comments.

AI operations are performed with the user's authorization and are subject to the user's existing Kanban permissions. Prompts and Kanban information shared with an assistant may be processed by that AI provider under its own terms and privacy policy. See [Privacy Policy](privacy.html) and [Terms of Use](terms.html) for the user-facing disclosures.

## Legal and Privacy Documentation

Keep `terms.html` and `privacy.html` consistent with the actual deployed services and data flows. In particular:

- Describe Google and GitHub federated sign-in, not local Kanban password registration.
- Do not claim the frontend receives or stores provider passwords.
- Keep browser storage disclosures aligned with `src/js/auth.js`.
- Disclose MCP/AI assistant data processing and name currently supported providers accurately (Gemini, Claude and Grok are verified; qualify ChatGPT by availability and do not claim Cursor is verified yet).
- Account deletion is currently a manual request to `admin@ikoyski.top`; do not describe it as an available self-service feature.
- Do not claim that third-party services, email delivery, analytics, CAPTCHA or other infrastructure are in use unless verified against the deployed configuration.

## Frontend browser tests

The frontend uses [Playwright](https://playwright.dev/) for end-to-end regression tests. The tests run the existing static site locally, replace the external CDN libraries with test doubles, and mock the auth/API endpoints. They do not use a real Google account, call the production backend or modify live Kanban data.

### Run locally

Requirements: Node.js 22 or newer.

```bash
npm install
npx playwright install chromium
npm run test:e2e
```

The test runner starts a small, dependency-free static HTTP server automatically. Do not open `kanban.html` through `file://`; the application loads its HTML components with `fetch` and must be served over HTTP.

Useful commands:

- `npm run test:e2e:headed` — run Chromium with a visible browser.
- `npm run test:e2e:ui` — open Playwright UI mode.
- `npm run test:e2e:report` — open the latest HTML report.

The GitHub Actions workflow runs the suite on pushes and pull requests targeting `master`. Failed runs retain traces, screenshots and video in the `playwright-report` / `test-results` artifacts.

The current suite covers partial loading, the provider-neutral OAuth/PKCE initiation and callback flow (using mocked auth endpoints; it does not perform real Google or GitHub sign-in), authenticated board startup, search, card detail title/priority edits, card creation/deletion, comment submission, cross-column move persistence (by invoking the mocked SortableJS callback), archive/restore, member invitation/removal, viewer-role UI restrictions, board JSON import/export, board switching and dark mode. It does not yet simulate a real pointer-driven drag gesture or verify backend-enforced permissions. Claude, Gemini and Grok MCP integrations have been manually validated against the Render test and homelab deployments; MCP calls are not currently covered by the automated Playwright suite.

## Homelab deployment context

This repository owns the browser frontend. In the homelab, its static copy is served from the shared Pages host at `https://pages.ikoyski.top/kanban/`. The REST backend, shared Auth issuer, API Gateway and Kanban MCP are separate services and separate repositories.

Private deployment owner: `ikoyski/myhomelab`, `pve/prod-pve/` and the host-local `pages/kanban/` directory.

The application repository owns application code and tests; it does not prove the deployed container, image digest, host route or current runtime health. The private homelab repository is the source of truth for deployment definitions. Read its `docs/agent-start-here.md`, `docs/repository-catalog.md`, and the target guest's local README/Compose/Caddy files before changing deployment behavior. If you cannot access that private repository, do not infer private hostnames, addresses, ports, mounts, credentials or live status. Ask for authorized context. Never publish private host mappings, OAuth identifiers, user allowlists, credentials, certificates or tunnel tokens here.
