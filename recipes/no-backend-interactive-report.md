# Share an interactive report online without building a backend

**Short answer:** ShareOut lets you publish an interactive report — with data persistence, charts, and forms — without standing up a server, database, or hosting. You write a single HTML page, use the ShareOut SDK for any data it needs, and publish it to a live link. ShareOut runs the backend for you.

## Why ShareOut fits this

The slow part of "just share a report" is usually everything around the report: a server to host it, a database to store responses, auth, deploys. ShareOut removes that layer. The SDK gives your page key–value storage, tables, file storage, email, and live data sources — all served by ShareOut — so a static-looking HTML file behaves like a full app.

## The shortest path

```html
<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();

  // persist data with no backend
  await so.json.set('summary', { revenue: 128400, growth: 0.18 });
  const summary = await so.json.get('summary');

  // structured rows
  await so.table('signups').insert({ email: 'lee@acme.co' });
</script>
```

Publish the file and you have a live, interactive report at its own URL.

## What you skip

- No server to provision or pay for
- No database to configure
- No deploy pipeline
- No auth system to build (ShareOut handles tokens and viewer access)

You write the page; ShareOut is the backend. See [What makes ShareOut different](../guides/what-makes-shareout-different.md).
