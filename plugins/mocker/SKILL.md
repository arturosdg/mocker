---
name: mocker
description: >-
  Mock API responses in the browser through the mocker Chrome extension by
  editing YAML files in the project's .mocks/ folder (any folder, not
  necessarily a repo) and verifying matches via
  .mocks/.runtime/requests.json. Use when the user asks to mock the network,
  fake or intercept HTTP calls, return a fixed response for an endpoint,
  simulate a backend error (500, 401, timeout/delay), create or edit mock
  scenarios, make a response change after another call (flags: an item leaves
  a list after its POST), or check which requests were intercepted. Keywords:
  mocker, mock, mockear la red, escenario de mocks, interceptar llamadas,
  respuestas según la llamada.
---

# mocker — file-driven network mocks

mocker is a Chrome extension that intercepts `fetch`/XHR and serves responses
defined in YAML inside a `.mocks/` folder the user connects from the
extension — usually the app's repo, but any folder works. Your interface as an
agent is **files**: you write scenarios under `.mocks/` and read the log at
`.mocks/.runtime/requests.json`. There is no CLI and no server.

## Locate the project

A mock project is any folder with `project.yaml` inside a `.mocks/`
directory — it does **not** have to be a git repo or the folder you are
working in. Resolve it in this order and stop at the first hit:

1. `.mocks/project.yaml` in the working directory (or the repo root above
   it). This is the usual case when mocking the app you are developing.
2. The path saved in `~/.mocker/agent.json`
   (`{ "projectPath": "/abs/path/to/.mocks" }`) — check the directory still
   exists.
3. Ask the user: *"which folder did you connect in the mocker extension?
   (absolute path)"*. Chrome's File System Access API only gives the
   extension the folder **name**, never its path, so the extension cannot
   tell you and there is nothing to look up — asking is the only way.
   **Never scan the disk hunting for `.mocks/` folders.** Save the answer to
   `~/.mocker/agent.json` (append `.mocks` if the user gave you the parent
   folder) and reuse it from then on.

If the folder has no `project.yaml` yet, either create the layout yourself
(`project.yaml` with a `name`, an empty `scenarios/`, and a `.mocks/.gitignore`
containing `.runtime/`) or tell the user to click **New project** in the
extension settings and pick that folder — both produce the same result.

Before writing mocks, check the setup once: the extension must be installed
and the folder connected (green pill in the popup or the settings header). If
`.runtime/requests.json` is missing, the folder was never connected — say so
instead of guessing.

## File formats

```
.mocks/
├── project.yaml            # name + environments (optional)
└── scenarios/
    └── <id>.yaml           # one file = one scenario
```

`project.yaml`:

```yaml
name: my-app
order:                # optional: scenario order in the UI
  - empty-list
environments:         # optional: {{x}} variables for urls
  local:
    api: ''           # empty = the url stays a bare pathname
  staging:
    api: https://api.staging.example.com
```

Scenario (`scenarios/<id>.yaml`) — the file name is the id, kebab-case, and
is never renamed:

```yaml
name: Save error                # required
description: The POST fails     # optional
archived: true                  # optional: hides and deactivates it
mocks:
  - name: Broken save           # optional
    method: POST                # GET/POST/PUT/PATCH/DELETE/HEAD
    url: /api/items/            # see matching
    status: 500                 # required
    delay: 400                  # optional, ms
    headers:                    # optional
      x-custom: value
    response:                   # body: YAML/JSON or plain text
      errors:
        - internal error
```

Bodies use the API's raw shape (e.g. snake_case if the API responds
snake_case) — mocker transforms nothing.

## URL matching

Do not write the host unless you need it. A mock matches by full url,
`origin+pathname` or `pathname`, ignoring trailing slashes and the query
string:

- `/api/items/` matches `https://any-host/api/items/?page=2`
- `api/items` (no leading slash) matches as a pathname fragment
- `*` is a wildcard: `/api/items/*/photos/`
- `{{variable}}` resolves with the active environment — its strong case is
  separating two hosts that share a pathname; then use a full url with a
  host variable

## Responses that change during a session: flags

Use flags when a response must change after another call — e.g. the task
list stops returning a task once its POST `/complete/` happened, in any
order. Do not write one scenario per state: the combinations explode.

```yaml
mocks:
  # trigger: when it matches, it turns on a scenario flag
  - name: Complete task A
    method: POST
    url: /api/tasks/a1/complete/
    status: 200
    sets: a1-done              # a string or a list

  # per item: the item leaves the array while its flag is on
  - name: Task list
    method: GET
    url: /api/tasks/
    status: 200
    response:
      tasks:
        - $unless: a1-done     # mocker strips the key from the body
          id: a1
        - $unless: b2-done
          id: b2

  # per mock: it only matches while the condition holds
  - name: Task A detail, closed
    method: GET
    url: /api/tasks/a1/
    when: a1-done              # `unless:` is the opposite
    status: 404
```

- `sets` (string or list): flags the mock turns on when it matches. Its own
  response and every later request already see them.
- `when` / `unless` on a mock: it matches only if all `when` flags are on
  and no `unless` flag is on; if not, matching continues with the next mock.
  Put the "after" variant **above** the "before" one.
- `$when` / `$unless` on an object inside an array of `response` (any
  depth): the item is dropped when the condition fails; mocker strips both
  keys from the body. The array can be the whole body (`response: [...]`).
- An item can also **appear** after a call: `$when: a1-done` on it. Combine
  both on one item for a lifecycle (`$when: a1-done` + `$unless: b2-done`:
  the next task shows up when A closes and leaves when it closes itself).
- `sets` takes literal flag names, so a wildcard trigger
  (`/api/tasks/*/complete/`) cannot tell items apart: write one trigger mock
  per item that must change state.
- Pick as trigger the call that changes the state in the real backend (the
  `complete`/`end` POST), not the one before it: the app may still call
  something in between that must see the old state.
- Flags are per scenario and live in the browser session. They reset when
  the user turns the scenario on again, clicks the `⚑ n ↺` chip in the
  popup, or restarts the browser. You cannot reset them from the files: ask
  the user.
- Check them in `.mocks/.runtime/state.json`:
  `{ "updatedAt": "…", "flags": { "<scenario-id>": ["a1-done"] } }`.
- Flags need extension 1.3.0 or later. `state.json` only exists from that
  version: if it is missing while `requests.json` updates, ask the user to
  update the extension instead of falling back to one scenario per state.

## Workflow

1. Write or edit the scenario YAML. The extension picks up changes every
   ~30s, or instantly when the user opens the popup or the settings page —
   tell them "open the mocker popup" to force a sync.
2. **Activation is browser state, not yours**: ask the user to turn the
   scenario on with its switch in the popup. When two active scenarios mock
   the same url, the last activated one wins.
3. Before asking for a test, read `requests.json` for the urls you mock. If a
   recent entry was served by another scenario (`scenario` field), name it
   and ask the user to turn it off: otherwise it may keep winning.
4. Ask the user to use the app (or reload the tab), then verify in the
   runtime log.

## WebSocket pushes

`.mocks/websockets.yaml` holds saved server pushes the user can fire from the
popup (WebSockets view). You can write them like any other file:

```yaml
messages:
  - name: New task push
    url: centrifugo          # optional socket url filter
    channel: tasks:123       # optional; empty = raw frame
    data:
      count: 2
```

With a channel, the frame ships in the Centrifugo v2 push envelope; sending
is always a user click (the page must have a live, subscribed connection).

Presence events (`join`/`leave`) use a different envelope than publications,
so simulate them as raw frames: omit `channel` and put the full push envelope
in `data`:

```yaml
  - name: User joins (presence)
    data:
      push:
        channel: presence:demo
        join:
          info:
            user: '42'
            client: demo-client
            conn_info:
              name: Jane Doe
```

## Verification: .mocks/.runtime/requests.json

Last 200 requests from tabs with mocking enabled:

```json
{
  "updatedAt": "2026-09-02T12:00:00.000Z",
  "requests": [
    {
      "at": 1788350000000,
      "origin": "https://localhost:3000",
      "method": "POST",
      "url": "https://localhost:3000/api/items/",
      "requestBody": "{\"name\":\"x\"}",
      "status": 500,
      "body": "{\"errors\":[...]}",
      "mocked": true,
      "scenario": "save-error",
      "mockName": "Broken save",
      "mockUrl": "/api/items/",
      "sets": ["save-failed"]
    }
  ]
}
```

- `mocked: true` + `scenario`/`mockUrl` → your mock matched. `sets` only
  appears when that mock turned flags on.
- No `mocked` → real traffic that passed through: if you expected a match,
  review method/url; if not, its real `body` is material for building the
  mock.
- The file only updates while the user browses with the extension connected;
  a stale `updatedAt` means no new traffic, not a failure.
- Every tab with mocking enabled writes to the same log. With several dev
  servers open (one per worktree, each on its own port), filter the entries
  by `origin` before drawing conclusions.
- Both logs are purged at the start of each browser session — everything in
  them belongs to the current session.

## Verification: .mocks/.runtime/websockets.json

Last 200 WebSocket frames from tabs with mocking enabled, both directions:

```json
{
  "updatedAt": "2026-09-02T12:00:00.000Z",
  "frames": [
    {
      "at": 1788350000000,
      "origin": "https://localhost:3000",
      "url": "wss://push.example.com/connection/websocket",
      "direction": "in",
      "data": "{\"push\":{\"channel\":\"tasks:123\",\"pub\":{\"data\":{\"count\":2}}}}"
    }
  ]
}
```

- `direction: "in"` = received from the server (raw material for saved
  messages in `websockets.yaml`); `"out"` = sent by the page (subscribe
  commands here reveal the channel names the app listens to).
- Frames injected by mocker itself are not captured.

## Setup, when something is missing

- **The extension is not installed**: it is loaded unpacked from the repo —
  `git clone` the repo, `npm install && npm run build`, then
  `chrome://extensions` → developer mode → **Load unpacked** →
  `extension/dist/`. Then Settings → **New project** (any folder) or
  **Import project** (an existing `.mocks/`).
- **This skill is not installed** (the user is reading it from a clone):
  the install is two commands the **user** types in an interactive Claude
  Code terminal — you have no tool for them, and copying `SKILL.md` into
  `~/.claude/skills/` by hand is not the install path:

  ```
  /plugin marketplace add arturosdg/mocker
  /plugin install mocker@mocker
  ```

- **The folder is connected but the log is empty**: Chrome expires the folder
  permission every browser session — the popup shows an amber pill and one
  click reconnects. Connecting mid-session dumps the traffic already captured
  into the log, so there is nothing to re-navigate.

## Common mistakes

- Mock not matching: wrong method, host typo (prefer bare pathnames), or a
  `{{variable}}` missing from the active environment (the UI flags it red).
- Scenario exists but does not intercept: its switch is off, it is archived
  (`archived: true`), or the domain is disabled (popup toggle / gray icon).
- Do not edit activation or touch `chrome.storage`: it is not yours.
- An item still shows after its trigger: the trigger and the list are in
  different scenarios (flags are per scenario), the flag names differ, or
  the flags were reset — check `.runtime/state.json`.
- A `when` variant never matches: it is below the plain mock for the same
  url, and the first match wins.
- Your url is answered by another scenario: `scenario` in `requests.json`
  names a different id. Another active scenario mocks the same url and was
  activated later — ask the user to turn it off.
- A "before" and an "after" scenario for one flow: the user has to switch
  them by hand at the right moment. Use flags in one scenario instead.
