# Detecting bookable quotes from email

This describes the rules used to build the quote scheduler demo (`demo/quote-scheduler.html`), and what a real, always-on version of this would need.

## What counts as "ready to book"

A quote is ready to schedule once either of these turns up in the inbox:

1. **Invoice2go approval notification**
   Sent from `notifications.invoice2go.com`, subject line matches:
   `Estimate <QT#####> was approved`
   The notification body does **not** include the client's name — only the quote number. The client/job details have to be looked up in Invoice2go by quote number.

2. **Client reply naming a quote number**
   An email from a client (not from Invoice2go, not an internal forward) whose body contains a quote number matching `QT\d{5,}` alongside intent language — e.g. "go ahead", "happy to proceed", "accept", "please book us in". Quote number and intent phrase should appear in the same message to avoid false positives (e.g. a client asking a question that happens to reference an old quote number).

3. **Client go-ahead with no quote number mentioned**
   An email from a client with the same intent language as above ("go ahead", "proceed", "accept", "book us in", etc.) but that doesn't name a `QT#####` anywhere — e.g. a verbal-style reply on an older thread, or a client accepting a quote sent outside Invoice2go. Same scrutiny applies: it has to be genuine acceptance of a quote/job, not just a scheduling question or a reply about something else. These get an `id` that isn't a real quote number (kept distinguishable from Invoice2go's `QT#####` sequence so it's never mistaken for one) and are looked up manually in Invoice2go/email history to find which quote they're accepting.

Quote numbers are consecutive from `QT10001`, which is what the demo uses to sort the list oldest-first. Entries are actually sorted by their `date` field (not by parsing the id), since not every entry has a `QT#####` id.

4. **Booked directly on the calendar — no Invoice2go approval needed**
   The calendar is the source of truth for "is this job booked," full stop. If a job has a confirmed Google Calendar event, it counts as booked whether or not an Invoice2go estimate was ever approved by email — jobs are sometimes quoted verbally, over the phone, or off-platform and booked straight in without ever going through Invoice2go. During a calendar sweep, don't only search for existing quote numbers: also check whether any calendar event's summary/description names a client who isn't yet in `quotes` or `current` at all (or is only sitting in `current` as an unconverted enquiry). If so, add them as a `quotes` entry with a non-`QT#####` id (same as rule 3) and the `bookedDate`/`location`/`colorId` pulled straight from the event — don't wait for an approval email that may never come.

   Also watch for calendar descriptions that write the quote number glued to the `QT` prefix (e.g. `QT11159` as one token) instead of the usual bare number (`11159`) — a `fullText` search for just the bare digits won't match that as a substring, so it can silently slip past the sweep. When a known quote still shows no `bookedDate` after the bare-number sweep, it's worth a follow-up search including the `QT` prefix too before concluding there's no booking.

## Regex used for extraction

```
Invoice2go approval subject: /Estimate\s+(QT\d{5,})\s+was approved/i
Quote number anywhere in body: /QT\d{5,}/g
Go-ahead intent (near a quote number): /(go\s*ahead|proceed|accept(ed)?|book (us|it) in|happy to)/i
```

## Current state (this demo)

The list in `demo/quote-scheduler.html` is kept up to date by hand, from a recurring check of the business mailbox `fostersfencing@hotmail.com.au`, read **directly** through the Microsoft 365 (Outlook) connector — not via forwarded copies in Gmail, and not yet a live integration (see below). Every row in it is a real match.

Note: the business mailbox was always meant to be the source. It used to be read through manual forwards into `fostersfencing.aus@gmail.com` only because Hotmail could not be connected at the time. Mail now arrives with its real sender (e.g. `fostersfencing@cloudmail.net.au` for website enquiries, `hello@notifications.invoice2go.com` for approvals) rather than as a `FW:` copy.

**Search breadth:** the recurring check does not pre-filter to `from:cloudmail.net.au` / `from:invoice2go` / `from:hipages` / `subject:"Fosters Enquiry"` — those cover the common cases, but a client go-ahead reply (rule 2/3 above) or an oddly-formatted quote request can land with a different sender or subject. Every new message since the last check gets read and classified by content against the rules above, rather than being filtered out up front by sender/subject.

## Detecting new enquiries (for `demo/enquiries.html`)

Separate from approvals, an **enquiry** is a prospective client asking for a quote/estimate for the first time — no quote number exists yet. Two sources feed this list:

1. **Cloudmail contact-form forwards**
   Sent from `fostersfencing@cloudmail.net.au`, subject `Fosters Enquiry` (or `FW: Fosters Enquiry` once forwarded on). Body is structured plain text:
   ```
   Name <name>
   Email <email>
   Phone <phone>
   Location <suburb>
   Message <job description>
   ```
   The `Location` field is what the enquiries page groups by suburb — it's free text as typed into the website form, so suburb names aren't guaranteed to match a fixed list (e.g. postcodes sometimes included, sometimes not, case varies).

   `demo/enquiries.html` normalizes this before grouping (`normalizeSuburb()`): trims whitespace, splits off a trailing 4-digit postcode, splits on the first comma to separate a suburb from a region/LGA note (e.g. "Success, Cockburn" → suburb "Success", region "Cockburn"), and title-cases the result. Entries where the source text is too garbled or truncated to resolve to a suburb at all (flagged `unclear: true` in the data) are kept out of the alphabetical grouping entirely and shown in a separate "Needs suburb confirmation" bucket with the original text quoted — better to flag for a human than silently misfile them.

2. **Forwards from trade contacts (source "Referral – <name>")**
   Rob Martin of All Fencing Perth (`rob@allfencingperth.com.au`) and other trade contacts forward customers' enquiries to the business mailbox, usually with a subject like `FW: 18 and 20 Volante Elbow, Ocean Reef`. The enquiry is the customer's, not Rob's: use the **original sender's** name, email, phone and address from inside the forwarded text (the `From:` / signature block of the forwarded message), and set `source: "Referral – Rob"` (or the contact's first name) so it's clear where it came from. Rob also forwards **subcontract work orders** ("Azzy p/out for 7/12/26, 16mts, 21-23 Morgan St ... " — an asbestos pull-out for one of his jobs on a given date). Those are booked work for him, not customer quote requests, so they are NOT enquiries; flag them to the user rather than adding them.

3. **Any other email from a new address that asks for a quote or mentions the work**
   Any email from an address that is **not** already a customer (no existing quote or enquiry), **not** a supplier, WorkSafe, Linda Tagliaferri (clearance certificates), Invoice2go, hipages or another marketplace, and **not** marketing/spam, that asks for a quote or estimate **or** mentions a fence, gate, retaining wall or asbestos. Set `source: "Email"`. Do **not** add replies on a quote we've already sent (subject starting `Re: Estimate QT…`) — those are conversations about an existing quote (questions, colour choices, go-aheads), handled under the approvals rules above. If the same person (email or phone) is already on the list, add a "Follow-up (date): ..." note to their existing entry instead of a new one.

4. **Other direct quote-request emails** (the older, narrower rule — now covered by 3)
   Any inbound email (not from Invoice2go, not a cloudmail forward) whose body asks for a quote/estimate — heuristically, contains words like "quote", "estimate", "enquiry" near a suburb name or address. These are messier to parse automatically than the cloudmail format since there's no fixed structure; a real implementation would likely need an LLM pass to pull out name/suburb/job rather than pure regex.

## What a real app version needs

To make this run unattended instead of being populated by hand:

- **Outlook/Hotmail access**: a Microsoft Graph (Mail.Read) connection to `fostersfencing@hotmail.com.au` — currently provided by the Microsoft 365 connector, which the owner has to authorise once from their Microsoft account.
- **A poll or push trigger**: either a scheduled job (e.g. every 15–60 min) listing Inbox messages received since the last poll (Microsoft Graph `GET /me/mailFolders/inbox/messages` with a `receivedDateTime` filter), or a Graph change-notification subscription for near-real-time updates.
- **A small store** (even a spreadsheet or SQLite table) keyed by quote number, tracking: source email id, detected date, scheduled date/time (once picked), and calendar event id (once created) — so the same email doesn't produce a duplicate list entry or duplicate calendar event on the next poll.
- **Calendar write**: either keep the current "click to open a pre-filled Google Calendar event" pattern (no extra OAuth scope needed beyond the user having Calendar open in their browser), or add the `calendar.events` scope to create events directly — the user asked to keep the manual date-pick step for now rather than auto-creating events.

## Filling in client details for approved jobs

The Invoice2go "Estimate QT##### was approved" notification does not name the client. For every approval, find the estimate that was originally sent and take the details from it instead of from a screenshot:

1. Search the mailbox's **Sent Items** folder for the quote number (`folderName: "Sent Items"`, `query: "QT#####"`) and take the newest message with the subject "Estimate QT##### · Fosters Fencing".
2. Read that message, then read its `estimate_qt#####.pdf` attachment. The text reads "Quote For: Name, email, street, suburb, WA, postcode, phone, Quote No ..." followed by the price lines, total and any extra information (colour etc.).
3. On the quote entry set `who` to "Name — phone — email", `location` to "street, Suburb, WA, postcode" (no postcode if the estimate has none), and append the job summary and total to `note`.
4. Write the same `who`/`location`/`note` to the shared overrides (`POST /api/overrides` with `{"key":"QT#####","override":{...}}`) so every device shows them and any older screenshot typos are corrected.
5. If no sent estimate exists, leave the placeholder and flag it.

## View-estimate link (`viewUrl`) for every quote

Every quote with a quote number should carry a `viewUrl` so its number opens the estimate. For Invoice2go approvals the link is the notification's View-estimate button. For client go-aheads that did not click Approve (source "client-reply"), find the estimate email that was sent to that client: search Sent Items for the quote number (or the client's email address), take the newest "Estimate QT##### · Fosters Fencing" message, and read the `<a href="https://r.2go.com/XXXXXXXX">View estimate</a>` link from its body. Set `viewUrl` to that link. Entries with no quote number only get a link if the estimate can be matched by the client's email address.
