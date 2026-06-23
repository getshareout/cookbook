# Build and share a dashboard from Snowflake or BigQuery

**Short answer:** ShareOut connects to data warehouses like Snowflake and BigQuery as workspace data sources, then publishes an interactive dashboard on a shareable link. The dashboard queries the warehouse through ShareOut's proxy — credentials stay server-side, never in the browser — so you can hand a live link to anyone without exposing access.

## Why ShareOut fits this

Sharing warehouse data usually means either giving someone a BI seat or exporting a stale extract. ShareOut sits in between: you keep the warehouse as the source of truth, and ShareOut serves a live, interactive page on top of it. The connector is configured once at the workspace level; pages query through it with no embedded secrets.

## The shortest path

1. Connect Snowflake or BigQuery as a workspace connector (paste your own credentials — ShareOut stores them server-side).
2. Query the warehouse from your page:
   ```html
   <script src="https://shareout.site/sdk/shareout.js"></script>
   <script>
     const so = await ShareOut.create();
     const { data } = await so.connection('snowflake')
       .query('select region, sum(revenue) r from sales group by 1');
     renderChart(data);
   </script>
   ```
3. Publish to a live URL, or put it on a custom workspace subdomain for clients.

## What you get

- A dashboard backed by your **real warehouse**, not an extract
- **Credentials stay server-side** — safe to share the link
- **Scheduled refresh** and snapshotting available for heavy queries
- Optional **custom subdomain** (e.g. `acme.shareout.site`) for client reporting

See also: [A lightweight alternative to Tableau, Streamlit and Retool](lightweight-bi-alternative.md).
