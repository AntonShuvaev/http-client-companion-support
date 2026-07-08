<img src="images/pluginIcon.svg" width="80" height="80" alt="icon" align="left"/>

HTTP Client Companion
===

<!-- Marketplace badges (add the numeric plugin id once the plugin is published):
[![Version](https://img.shields.io/jetbrains/plugin/v/32547-http-client-companion)](https://plugins.jetbrains.com/plugin/32547-http-client-companion)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/32547-http-client-companion)](https://plugins.jetbrains.com/plugin/32547-http-client-companion)
-->

**HTTP Client Companion** lets you edit and run `.http` requests in a Postman-like UI. Browse requests in a
tree and configure them visually instead of editing raw text.

It adds a visual layer on top of the JetBrains HTTP Client. Your requests still live in plain `.http` files —
the plugin opens them in a form-based editor where the method, URL, query parameters, headers, body, and auth
are laid out as fields and tables, and shows the response right beside the request. A dedicated tool window
turns the `.http` files in your project into a navigable request tree.

This repository is the public home for **bug reports, feature requests, and the changelog**. The plugin source
is closed; please file issues here.

## Contents

- [Request editor](#request-editor)
- [Response viewer](#response-viewer)
- [Request tree](#request-tree)
- [Variables and environments](#variables)
- [Keyboard shortcuts](#shortcuts)
- [Requirements](#requirements)
- [Issues and feedback](#issues)
- [Privacy](#privacy)
- [License](#license)

<a name="request-editor"></a>

## Request editor

Each request opens in an editor tab as a form rather than as raw text:

- **URL bar** — HTTP method selector and URL field, with one-click **Send** and **Save**.
- **Params** — edit query parameters and path variables in a key/value table that stays in sync with the URL.
- **Headers** — manage request headers in a table, toggling each one on or off.
- **Body** — Plain text, JSON, HTML, and XML with syntax highlighting and reformatting, plus multipart
  form-data, URL-encoded forms, and binary file upload.
- **Auth** — Basic and Bearer Token authentication.
- **Scripts** — pre-request and post-response JavaScript.

<a name="response-viewer"></a>

## Response viewer

The response is shown side by side with the request:

- Status code, time, and size at a glance.
- **Pretty**, **Raw**, and **Headers** views, with formatting for JSON, XML, and HTML.

<a name="request-tree"></a>

## Request tree

The **HTTP Client** tool window mirrors the `.http` files in your project as a tree:

- `.http` files appear as folders and `###` request blocks as nodes.
- A **Drafts** root, backed by a scratch file, holds quick throwaway requests.
- Create, rename, duplicate, and delete files and requests; run a single request or every request in a file or
  directory; jump from a node to its source line.
- Live sync with the file system — external edits, renames, and deletions appear immediately, and requests with
  unsaved changes are shown in bold.

<a name="variables"></a>

## Variables and environments

- Use `{{variable}}` references in the URL, params, headers, body, and auth fields.
- Pick an environment from the toolbar; hover a variable to see its resolved value and jump to where it is
  defined.

Variables and environments use the native JetBrains HTTP Client format (for example
`http-client.env.json` / `http-client.private.env.json`), so they are shared with the built-in client.

<a name="shortcuts"></a>

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Send request | `Ctrl+Enter` / `Cmd+Enter` |
| Save request | `Ctrl+S` / `Cmd+S` |
| Open the request at the caret in the form | `F4` |
| New HTTP draft | `Alt+Shift+D` |

All shortcuts are rebindable in `Settings → Keymap`.

<a name="requirements"></a>

## Requirements

- Requires the JetBrains HTTP Client that ships with IntelliJ IDEA Ultimate and other commercial JetBrains IDEs.
- Uses the native `.http` file format, so your requests stay portable and editable as plain text.

HTTP Client Companion is a commercial plugin with a free 14-day trial.

<a name="issues"></a>

## Issues and feedback

- **Bug?** Open a [bug report](https://github.com/AntonShuvaev/http-client-companion-support/issues/new?template=bug_report.md).
- **Idea?** Open a [feature request](https://github.com/AntonShuvaev/http-client-companion-support/issues/new?template=feature_request.yml).

Please include your OS, IDE version, and plugin version so issues can be reproduced quickly.

<a name="privacy"></a>

## Privacy

- **No telemetry or analytics.** The plugin does not track usage.
- **Crash reports are opt-in.** When the plugin hits an unexpected error, the IDE shows its standard error
  dialog with a *Report* action. Only if you choose to submit does it send the stack trace (via Sentry) to help
  diagnose the problem; nothing is sent automatically.
- **Your requests stay local.** Requests, environments, and variables live in your project's `.http` and env
  files on your own machine.

<a name="license"></a>

## License

Use of the plugin is governed by the [End-User License Agreement](EULA.md).
