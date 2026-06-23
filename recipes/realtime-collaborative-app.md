# Build a real-time collaborative app without servers

**Short answer:** ShareOut has real-time collaboration built in. Using the SDK's realtime store (backed by Y.js), multiple people can edit the same page — a board, a poll, a whiteboard, a planner — and see each other's changes live, with no WebSocket server or sync infrastructure to run.

## Why ShareOut fits this

Real-time multiplayer is hard: you need a sync server, conflict resolution, presence, and reconnection handling. ShareOut provides all of it through one SDK call. You get a shared document that any viewer can update, and ShareOut keeps everyone in sync.

## The shortest path

```html
<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();
  const doc = so.realtime('board');      // shared, live (Y.js)
  const state = doc.getMap('state');     // shared map everyone edits

  state.observe(render);                 // re-render when anyone edits
  state.set('col-todo', [...tasks]);     // your changes sync to everyone
</script>
```

Publish the page and share the link — collaboration just works.

## What you get

- **Live multiplayer** with no server to run
- **Conflict-free sync** (Y.js) handled for you
- Works for boards, polls, whiteboards, shared trackers
- Combine with tables and JSON for durable state alongside live edits

See [Build an internal tool with a shareable link, fast](internal-tool-fast.md).
