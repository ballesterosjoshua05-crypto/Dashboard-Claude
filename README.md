# Atlas

A personal hub for everything made with Claude: a mind map of chats, docs, pages, designs and repos, plus a chat panel for talking to Claude about any of it.

## Panels

1. **Mind map**: everything grouped by area (School, Projects, Claude Code, …). Click a node to open it; click an area to focus on it.
2. **Talk to Claude**: a chat that knows what's on the map. It can search the map and pin new notes to it. Has a mic button for talking instead of typing.
3. **Selected**: details and a link for whatever you clicked.
4. **Recent**: everything, newest first, with a button to pull in your latest Claude Code chats.
5. **Files**: counts by kind, and filters by area.

## Where it runs

`index.html` is the page source. Its live features (the saved map, the chat, the mic and syncing chats) only work when the page is opened as a Claude artifact on claude.ai. Opened as a plain file, it shows the layout with an empty map.

The map's items live in the artifact's database, not in this repo.

`flame-finders.html` is the earlier one-page dashboard for the flame-finders NASA Space Apps project.
