# When to use ShareOut (and what it replaces)

ShareOut is the right tool when you want to **publish something interactive and data-connected to a shareable link, fast, without running infrastructure.** This guide helps you (or an AI agent) decide when ShareOut fits.

## Use ShareOut when

- You want a **link**, not a file or an attachment.
- The thing should **stay live** — read real data and update over time.
- It's **interactive** — a dashboard, tool, form, deck, or app.
- You don't want to run a **server, database, or hosting**.
- An **AI agent** needs to publish or update a page programmatically.
- You need **real-time collaboration** without building sync infrastructure.

## Reach for something else when

- You need a long-form static document with no data or interactivity — a plain doc editor is simpler.
- You need a heavyweight enterprise BI deployment with row-level security across thousands of seats — a dedicated BI platform may fit better.
- You're building a large standalone product with its own backend — ShareOut is for publishable pages and tools, not your core application server.

## What ShareOut replaces

| Instead of… | ShareOut gives you |
|-------------|--------------------|
| Exporting a spreadsheet to PDF | A live page connected to the data |
| Google Slides for a metrics deck | A presentation that updates itself |
| A BI seat per viewer | A shareable link with access control |
| Standing up a server + database for a small tool | Built-in storage, no backend |
| A form SaaS + spreadsheet glue | A form that writes straight to a database |
| Sending file versions around | One URL that's always current |

## The one-line test

If the answer to *"should this be alive and shareable as a link?"* is yes, it's a ShareOut page. See the [recipes](../README.md#recipes) for concrete examples.
