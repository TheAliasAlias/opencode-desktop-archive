# Archive Fold for OpenCode Desktop

An unofficial patch that adds a collapsible **Archive** fold to the OpenCode Desktop sidebar, so
archived chats have a home you can store them in and revisit.

## What it does

- A collapsible **Archive** fold, pinned under the sidebar's session list, in every sidebar layout
  (top tabs, side tabs, inbox) because it mounts once above the footer rather than per layout. It is
  a sibling of the scrollable session list, not a child, so a long list can never cover it.
- Lists the newest archived root sessions from every connected server, newest first, with the
  server label only when more than one server is connected.
- Clicking a row opens the chat and touches its project, exactly like a sidebar row.
- Rows carry the usual session context menu plus **Unarchive** at the top, which restores the chat
  to the sidebar list.
- The fold stays out of the way: it is collapsed by default, remembers whether you opened it, and
  shows a quiet empty line while nothing is archived, so it is always there to archive into.

| Path | Change |
|---|---|
| `packages/app/src/shell/titlebar/archive-fold.tsx` | new: the fold, its archived-session queries and the Unarchive action |
| `packages/app/src/shell/titlebar/titlebar.tsx` | mounts the fold once inside the sidebar column, above the footer |
| `packages/app/src/runtime/i18n/en.ts` | the fold's empty-state copy |

## Requirements

- OpenCode Desktop **2.4.3**.

OpenCode 2.4.3 already archives and unarchives chats itself (command palette, row menus, the
Inbox's Archived section). This patch adds only the fold; it reuses the stock `session.list({
archived: true })` API and the stock session update call, and adds no new endpoint.

## Install

Tested against OpenCode Desktop **2.4.3**. Apply the patch to the matching source and build:

```bash
curl -L -o opencode.tar.gz \
  https://codeload.github.com/anomalyco/opencode/tar.gz/refs/tags/v2.4.3
mkdir opencode && tar xzf opencode.tar.gz -C opencode --strip-components=1
cd opencode

git apply /path/to/archive.patch
bun install --frozen-lockfile
OPENCODE_CHANNEL=prod OPENCODE_VERSION=2.4.3 bun run --cwd packages/desktop build
```

The 2.4.3 port typechecks (`bun run --cwd packages/app typecheck`).

The patch touches only `packages/app`, so it composes with renderer- and main-process patches from
the same version, such as `opencode-prompt-enhancer` and `opencode-desktop-transparency`; apply
them together in one build.

### Installing into an existing packaged app

The fold is renderer-only, so only `out/renderer` changes:

1. Back up `resources/app.asar`.
2. Extract the existing asar.
3. Replace `out/renderer` with the `packages/desktop/out/renderer` produced by the build.
4. Repack the directory with `@electron/asar` and replace `resources/app.asar`.
5. Restart the app.

A published application update replaces `app.asar` and removes the customization, so reapply the
patch after an update.

## Behaviour notes

- The fold reads the newest 50 archived root sessions per server and refreshes when a session is
  archived, unarchived or deleted, wherever that happens.
- Opening a row does not remove it from the fold; it stays until you unarchive it.
- Fold state is stored under the app's local persistence as `sidebar.archive-fold`.

## Safety and privacy

- The patch contains no API keys, tokens, passwords, credentials, or local configuration.
- It adds no telemetry, analytics, or network requests; it uses the desktop app's existing
  authenticated local server.
- Archived session metadata stays on the same local OpenCode server as the rest of the history.

## Compatibility

This is a patch, not a fork. It is pinned to OpenCode Desktop 2.4.3 because it mounts into the
sidebar's internal layout. A later upstream release may need the patch adapted.

## License

MIT. See [LICENSE](LICENSE). OpenCode is © opencode and contributors and is licensed under the MIT
License; see [LICENSE-OPENCODE](LICENSE-OPENCODE) and [NOTICE](NOTICE). This project is unofficial
and is not affiliated with OpenCode.
