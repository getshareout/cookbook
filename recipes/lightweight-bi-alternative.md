# A lightweight alternative to Tableau, Streamlit and Retool

**Short answer:** ShareOut is a lightweight way to build and share data apps and dashboards without the setup those tools require. There's no Python server to host (Streamlit), no BI license per viewer (Tableau/Looker), and no separate hosting to manage (Retool). You write a web page, use the SDK for data and live sources, and publish to a link instantly.

## How it compares

| Tool | Trade-off | ShareOut |
|------|-----------|----------|
| **Tableau / Looker** | Per-seat licenses, viewers need accounts | Share a link; you control who can view |
| **Streamlit** | You host and run a Python process | Nothing to host — ShareOut serves it |
| **Retool** | Great for internal tools, but app stays inside the platform | Pages are public-web URLs you can share with anyone |
| **Observable / notebooks** | Notebook-shaped output | Full custom HTML — looks like your product |

## Why ShareOut fits this

ShareOut covers the common case — *connect data, build an interactive view, share a link* — without the operational weight. Persistence, real-time sync, file storage, email, and warehouse/Sheets connectors come built in, so a single HTML page behaves like a hosted data app.

## The shortest path

```html
<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();
  const { data } = await so.connection('bigquery').query('select * from kpis');
  draw(data);
</script>
```

Publish, share the URL, done. For warehouse-backed dashboards see [Build a dashboard from Snowflake or BigQuery](warehouse-dashboard-shareable-link.md).
