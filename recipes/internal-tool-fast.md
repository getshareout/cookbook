# Build an internal tool with a shareable link, fast

**Short answer:** ShareOut lets you publish an internal tool — a tracker, an admin panel, a CRUD app — as a single web page with a shareable link, no backend required. The SDK gives you tables, JSON storage, files, and access control, so the tool stores real data and the right people can use it without you running any infrastructure.

## Why ShareOut fits this

Internal tools usually die in the gap between "a spreadsheet isn't enough" and "we don't have engineering time for an app." ShareOut closes that gap: the data layer is built in, so you write the UI and ship. Access can be restricted to specific viewers, and the tool lives at a URL you can drop in Slack.

## The shortest path

```html
<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();

  // a simple records table — your CRUD backend
  await so.table('tickets').insert({ title: 'Fix login', status: 'open' });
  const open = await so.table('tickets').find({ status: 'open' });
</script>
```

Publish, set who can access it, share the link.

## What you get

- A real **data store** (tables + JSON) with no database setup
- **Access control** — restrict to your team, or open it up
- **One URL** to share, editable any time
- Files, email and live sources available when the tool grows

See [Make a form that saves responses to a database](form-saves-to-database.md).
