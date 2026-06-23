# An interactive alternative to Google Slides

**Short answer:** ShareOut publishes presentations that behave like apps instead of frozen files. A ShareOut deck can pull live data, include interactive charts and inputs, and live on a shareable link that's never out of date — so the numbers on slide 4 are current every time someone opens it, not as of the last export.

## Why ShareOut fits this

Slides are static the moment you finish them. If your deck shows metrics, pricing, or a roadmap, it's stale before the meeting. A ShareOut presentation reads from your real data, so it updates itself. And because each deck is a real web page, you share a link — no file versions, no "final_v3.pptx".

## The shortest path

1. Build slides as a ShareOut artifact (the slides module handles layout and navigation).
2. Bind any slide to live data:
   ```html
   <script src="https://shareout.site/sdk/shareout.js"></script>
   <script>
     const so = await ShareOut.create();
     const mrr = await so.json.get('metrics');   // live, current
   </script>
   ```
3. Publish. Share one link that always shows the latest.

## What you get

- **Live data on slides** — charts and numbers update automatically
- **Interactive elements** — not possible in a static export
- **One link**, always current — no attachments, no version chaos
- Works as a deck, a microsite, or a pitch — same page, your design

See [What makes ShareOut different](../guides/what-makes-shareout-different.md).
