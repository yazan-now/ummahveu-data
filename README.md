# UmmahVeu London Masjid Data

Public data feed for UmmahVeu's London, Ontario local mosque iqamah/Jummah
times.

This repository publishes:

```text
london-masjids.json
```

Canonical live feed URL:

```text
https://raw.githubusercontent.com/yazan-now/ummahveu-data/main/london-masjids.json
```

The raw GitHub `main` route is the runtime and readiness authority. Mutable
jsDelivr branch URLs are retired because an edge may continue serving an older
catalog after `main` advances. Commit-pinned immutable CDN URLs may be used only
to reproduce historical publication evidence, never as the live schedule.

## Source Policy

- Do not estimate iqamah or Jummah times.
- The updater reads the displayed `Iqamah` / `Jumuah` values from each mosque's
  approved public source page.
- London Muslim Mosque uses the official London Mosque monthly schedule at
  `https://www.londonmosque.ca/page/pray_time/monthly/YYYY-MM` and Friday-prayer page at
  `https://www.londonmosque.ca/friday-prayers`.
- The LMM record includes a `jamaat_schedule` map for the whole official month,
  while `jamaat_times` remains the current-day row for older app builds.
- MAC Noor Gardens and MAC Hyde Park use their official centre pages,
  `https://centres.macnet.ca/macnoorgardens/` and
  `https://centres.macnet.ca/machydepark/`. The page must show the centre's name
  and address and today's date. These pages give one day at a time.
- Muslim Wellness uses `https://muslimwellness.ca/prayer`: the Jummah time on the
  page, and the yearly file the page loads for the five daily prayers. Rows must
  match the full date, so last year's file is never reused. Each January the
  mosque has no times here until it uploads the new year.
- Masjidbox is not used. It answers GitHub's servers with 403, and that block is
  respected rather than worked around.
- If a source page cannot be fetched or parsed, the updater fails instead of
  publishing guessed times.
- Every timed candidate must contain all five regular daily prayers in
  chronological order, plus a separate chronological Jummah list. Eid,
  Taraweeh, and other special cards are not treated as regular daily prayers.
- Each source fetch is attempted three times. If one source remains unavailable,
  times read earlier the same day are kept, and older times are dropped; if every source fails, the
  published file is left untouched.

## Mosques In This Feed

- London Muslim Mosque
- MAC Noor Gardens
- MAC Hyde Park Masjid
- Muslim Wellness Network

## Update Locally

```bash
ruby scripts/update_london_masjids.rb
```

The GitHub Actions workflow runs the same command three times a day and can also
be triggered manually from GitHub. It publishes first, then fails the run if any
mosque has no times for today, so GitHub reports it.

## Emergency Manual Override

`manual-overrides.json` is the source-controlled emergency override. An
override must name one mosque, include an exact start and end date, a reason,
and a verification timestamp. It may replace the five regular jamaat times,
the separate Jummah list, or both. The same validation rules run after the
override is applied, and an override stops applying automatically after its
`ends_on` date.

Keep the file empty during normal operation:

```json
{
  "version": 1,
  "overrides": []
}
```

GitHub Actions failure-email delivery remains controlled by each repository
watcher's GitHub notification settings; this repository does not store email
addresses or mail credentials.
