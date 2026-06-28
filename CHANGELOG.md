Change Log
----------
## 1.0.0
### Added
- Initial release.
- **Visual request editor in editor tabs** — set the method and URL, then edit query parameters, path variables, headers, body, and authentication through forms and tables instead of raw text.
- **Body types** — Plain, JSON, HTML, and XML with syntax highlighting and reformatting, plus multipart form-data, URL-encoded forms, and binary file upload.
- **Authentication** — Basic and Bearer Token.
- **Scripts** — pre-request and post-response JavaScript editors.
- **Response viewer** beside the request — status code, time, and size, with Pretty, Raw, and Headers views.
- **Request tree tool window** mirroring the project's `.http` files, with each file's `###` request blocks expanded as children.
- **Drafts root** backed by a `drafts.http` scratch file; "New HTTP Draft" appends a request and opens it in the form.
- **Tree actions** — New `.http` file, New draft, New request, Rename, Duplicate, Delete, Run, Run all in file/directory, and Jump to source.
- **Variables and environments** — `{{variable}}` references across the URL, params, headers, body, and auth, with an environment selector, resolved-value tooltips, and go-to-declaration.
- **Live sync** — the tree reflects files as they are created, renamed, deleted, or edited, and bolds requests with unsaved changes.
- Empty-state pane with quick links to create the first `.http` file or draft.
- Autoscroll toggles to keep the tree and the active request tab in sync.
- Keyboard shortcuts for sending and saving requests, opening the request at the caret (F4), and creating a draft (Alt+Shift+D), all rebindable in Settings → Keymap.
