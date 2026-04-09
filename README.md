# Celeritas.live
A full-stack sim racing league management platform built solo and running in production
**Live:** [celeritas.live](https://celeritas.live) &nbsp;|&nbsp; **Stack:** Django REST Framework · React · PostgreSQL · iRacing API

---

## What it does

Celeritas lets sim racing league organizers register their leagues, manage championships, and publish standings — all without spreadsheets. Drivers get a public portal with results, standings, race replays, and embeddable widgets they can drop into any website.

---

## Screenshots

<details>
<summary>Click to expand</summary>

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/951dcb16-8c1a-4ca5-a68e-0751a35c9b65" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/33d8641c-4c4e-4027-b965-09d84464a406" width="400"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/491641d0-2e88-4051-aa34-94bf47a16444" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/cf1aa167-c676-4ab5-8593-5a6d518ffe83" width="400"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/7a343fe8-28b2-487c-8bc9-e178094a32b9" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/49ddacc7-eae8-40ee-b872-18a85d17d176" width="400"/></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="https://github.com/user-attachments/assets/54fdd479-a468-4f3c-91d9-e34c6895c22b" width="400"/></td>
  </tr>
</table>

</details>

---

## Technical highlights

### iRacing OAuth2 PKCE integration
Full OAuth2 authorization code flow with PKCE (no client secret). On callback, the backend exchanges the code verifier for an access token, fetches the user's `cust_id` and display name from the iRacing identity endpoint, and either (a) validates league ownership or (b) stores a short-lived cache token for the manual registration flow.

### Custom standings engine
Points are not stored — they are computed on every request from raw `RaceResult` rows. The engine supports:
- Configurable points tables per championship
- Drop rounds (worst *N* results discarded per driver)
- Bonus points for pole, fastest lap, lead a lap, lead most laps
- Multi-session formats: Heat → B-Main → Feature (points awarded only for the Feature, Heat used for Feature grid)
- Category splits (e.g. Pro / Am) from a single championship
- Team standings (best *N* drivers per team aggregated)
- Penalties (time, points, DSQ) with audit trail

### Two registration paths, one codebase
- **Path A (iRacing Leagues):** organizer provides a `league_id`; backend verifies ownership via OAuth, then bulk-imports all seasons, sessions, and results through the iRacing Data API.
- **Path B (manual leagues):** organizer authenticates via iRacing only for identity (name + cust_id); backend creates the league with a synthetic negative ID (`league_id = -pk`) so every existing URL route, serializer, and standings view works without branching logic.

### Django URL routing for signed integers
iRacing IDs are always positive; manual record IDs are stored as negative integers. Rather than adding an `is_manual` check to every URL, a custom Django path converter (`sint`, regex `-?\d+`) handles both in a single route declaration.

### Embeddable widgets
Championship standings and recent results can be embedded in any external site via `<iframe>`. Widgets are styled independently from the main app and accept URL params for theming.

### Discord webhooks
Organizers configure a webhook URL per championship. After a race is marked as confirmed, the backend posts a formatted embed with the top-3 finishers, fastest lap, and a link to the full results page.

### Payment integration
Marketplace features use **Mercado Pago** (Brazil) and **Stripe** (international) for subscription and one-off payments, handled by separate backend views with webhook verification.

### Bulk import via Django admin
Custom admin actions handle the full import pipeline: leagues → championships → sessions → results. A `reimport_results` action handles multi-session formats by deleting and re-fetching. A `finalize_past_season_championships` action inactivates championships with no future sessions.

### Internationalization
The React frontend is fully i18n'd with `react-i18next` (PT-BR and EN), including number formatting, date formatting, and dynamic translation keys for server-driven content.

---

## Selected implementation decisions

| Problem | Decision |
|---|---|
| iRacing IDs are always positive; manual records need unique IDs | Store manual IDs as `league_id = -pk` — zero routing changes, zero conflicts |
| Creating a scheduled race needs a unique `league_session_id` before the pk is known | Atomic transaction: insert with `MIN(id) - 1` placeholder, then `UPDATE` to `-pk` |
| League logos flicker on list re-render (img src swap) | Replace `<img>` with CSS `background-image` fallback chain: `url(small_logo), url(logo), url(placeholder)` — browser resolves the first valid URL, no JS involved |
| Points must reflect config changes retroactively | Never stored — recomputed from `RaceResult` + current `PointsConfig` on every request |
| Completing a scheduled race should preserve its identity in standings | `CompleteScheduledRaceView` updates the existing `RaceSession` row in-place rather than inserting a new one |

---

## About

Built solo as a personal project. All product decisions, architecture, design, and code by [Felipe Carvalho](https://github.com/felipe-carv).
