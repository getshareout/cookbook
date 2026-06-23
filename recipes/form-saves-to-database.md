# Make a form that saves responses to a database

**Short answer:** With ShareOut you publish a form as a web page and its responses are saved to a real database through the SDK — no backend, no form service, no spreadsheet glue. Each submission becomes a row you can read back, export, or display live on the same page.

## Why ShareOut fits this

A form is only useful if the responses go somewhere durable. Normally that means a form SaaS, a Google Sheet, or a server with a database. ShareOut gives the page its own table storage, so the form writes directly to a database that ShareOut runs for you — and you can show the results on the page instantly.

## The shortest path

```html
<form id="rsvp">
  <input name="email" type="email" required>
  <button>Submit</button>
</form>

<script src="https://shareout.site/sdk/shareout.js"></script>
<script>
  const so = await ShareOut.create();
  rsvp.onsubmit = async (e) => {
    e.preventDefault();
    await so.table('responses').insert({ email: rsvp.email.value });
    show('Thanks — saved.');
  };
</script>
```

## What you get

- Responses stored in a **real database table**, no backend
- **Read them back** to show counts, lists, or a live results view
- **Email notifications** on submit via `so.email`, if you want them
- Export or query the data any time

See [Create an event page that collects RSVPs](rsvp-event-page.md).
