# HotelPay · Reading a statement

**How much of a sample hotel bill is still due?** This read-only exercise teaches front-desk trainees to distinguish collected revenue from outstanding balances across a multi-page site.

<a href="docs/review/desktop.webp"><img width="75%" src="docs/review/desktop.webp" alt="Five sample payments and their collected and outstanding totals"></a> <a href="docs/review/mobile.webp"><img width="22%" src="docs/review/mobile.webp" alt="Five sample payments and their collected and outstanding totals on a phone"></a>

*Five fictional bookings from the bundled statement · [Desktop](docs/review/desktop.webp) · [Mobile](docs/review/mobile.webp)*

## How it works

The five sample records in `statement.js` feed the payments view and reports. Search narrows the statement and updates the summary. No network service or writable account is involved.

**Collected revenue** includes Paid rows only. **Pending** is the outstanding balance. **Billed** is the sum of the two. This project records payments and does not process money.

## Run locally

Use a modern browser and Python 3. From the repository root run the following. There is no build or database setup.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/payments.html`. Use a fresh tab for each demo.

## Try it and verify

1. Open Payments. Check five bookings, ₹18,250 collected and ₹13,500 pending. Together they should give ₹31,750 billed.
2. Search for Guest 01. Confirm that the visible rows and summary refer to the same selection.
3. Clear the search, compare Reports and Analytics, then search for an unmatched guest to test the empty state.

## Privacy and persistence

The statement is a fixed example shared with all visitors. Changes belong in the sample source. There are no server accounts or durable guest records to back up. Git stores the source.

**Next step** · Add a browser regression that reconciles every report with the same sample ledger.

### Media and license

The screenshots show this project running locally. Dependencies retain their own licenses. No standalone project license is included. Ask the author before redistribution.
