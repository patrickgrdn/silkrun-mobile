# Silkrun Mobile

Prototype of an agent-first, mobile web version of the Silkrun workspace. It runs in the browser and can be added to an iPhone home screen as a web app.

This is a design prototype: the people, messages, emails and events in it are sample data, and actions that are not built yet show a "Not part of this demo yet" message.

## Live versions

| Mode | Link |
| --- | --- |
| Dark (default) | https://silkrun-mobile.vercel.app/ |
| Light | https://silkrun-mobile.vercel.app/light/ |

Colour mode in the profile view switches between the two.

## What is in it

- **Home**: agent card, search, notifications, profile, and sections for tasks, chats, mail and pins
- **Agent**: chat with the workspace agent
- **Ping**: chat list with search, a sidebar (Threads, DMs, Activity, Later, Drafts & sent, Unreads, Browse Channels, folders, channels, direct messages) and conversations
- **Inbox**: mail list, mail drawer and message view
- **Calendar**: week and month views
- **Apps**: grid of the workspace apps

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html` | Dark mode (single self-contained file) |
| `light/` | Light mode |

Each mode is one self-contained `index.html` with its web app manifest and icons. There is no build step in this repository; the files are generated from the design source and deployed by Vercel on every commit to `main`.
