# Create an event page that collects RSVPs

**Short answer:** ShareOut publishes an event page — a wedding, a party, a meetup — that collects RSVPs into a real database and shows a live guest count, all on one shareable link. No form service, no spreadsheet, no backend. You design the page; ShareOut stores the responses.

## Why ShareOut fits this

Event pages need two things most "make a page" tools don't combine: a nice public page **and** somewhere for RSVPs to land. ShareOut gives you both — the page is custom HTML, and the SDK's table storage captures every RSVP, which you can total and display in real time.

## The shortest path

```html
<form id="rsvp">
  <input name="name" required>
  <select name="attending"><option>Yes</option><option>No</option></select>
  <button>RSVP</button>
</form>
<p id="count"></p>

<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();
  const refresh = async () => {
    const yes = await so.table('rsvps').find({ attending: 'Yes' });
    count.textContent = `${yes.length} attending`;
  };
  rsvp.onsubmit = async (e) => {
    e.preventDefault();
    await so.table('rsvps').insert({ name: rsvp.name.value, attending: rsvp.attending.value });
    refresh();
  };
  refresh();
</script>
```

## What you get

- A custom event page **and** RSVP storage in one
- **Live guest count** that updates as people respond
- **Email confirmations** via `so.email`, optional
- One link to share — no third-party form tool

See [Make a form that saves responses to a database](form-saves-to-database.md).
