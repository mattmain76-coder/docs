# Order-Bridge Key — setting up a new browser or computer

*(No secret in this file. Keep the secret itself in your password manager.)*

## What this is

`order-bridge` (the Supabase edge function that sends orders to SignalStack → TTP) requires a
shared secret on every request. Without it the bridge answers `401` and the widget shows
**⚡off** — no orders can be sent. This is deliberate: before v2 the function authenticated
nothing, so anyone with its URL could place orders in your account.

The secret lives in exactly two places:

| where | what it is |
|---|---|
| Supabase → Project Settings → Edge Functions → Secrets | env var `BRIDGE_SECRET` — the server side |
| Each browser's localStorage, key `tf_bridge_key` | what the widget sends as the `x-tf-bridge-key` header |

They must match exactly. It is never in `index.html` and never in this repo.

## Adding a new browser or computer (the normal path)

1. Open TradeFlow.
2. **Settings → Prop Trading → Order-Bridge Key**
3. Paste the secret from your password manager.
4. **Save**, then reload the page.
5. Confirm the widget header shows **⚡TEST** (green) or **⚡PROD** (red) — not **⚡off**.

That's it. Nothing to deploy, nothing to configure server-side.

## Fallback: browser console

Only needed if the settings field is unavailable (e.g. an old build is cached). Open the page,
press **F12 → Console**, and run:

```js
localStorage.setItem('tf_bridge_key','PASTE_SECRET_HERE')
```

Verify, then reload:

```js
localStorage.getItem('tf_bridge_key').length   // must be 44
```

**44, not 45.** A 45 means a stray carriage return came along with the copy — re-copy and redo.
A CR produces a silent `401` while everything looks correct.

localStorage is **per-origin**, so this must be run on the exact URL you trade from. A local
file copy and the hosted site do not share it.

## If it shows ⚡off

The failure is safe by construction: no valid key ⇒ `ob_status` returns `{ok:false}` ⇒ the
widget leaves `obSt` at `{armed:false}` ⇒ `mrFire`/`gfFire` short-circuit on
`'bridge disarmed'`. It cannot send orders blind. Work through:

1. `localStorage.getItem('tf_bridge_key')` in the console on that origin — null, or not 44 chars?
2. Does it match `BRIDGE_SECRET` in the Supabase dashboard?
3. Is the bridge itself armed? Check from a terminal:
   ```bash
   curl -s 'https://krpkekrodvsunrdtvlrk.supabase.co/functions/v1/order-bridge?action=ob_status' \
     -H 'x-tf-bridge-key: <secret>'
   ```
   * `401 unauthorized` → the key is wrong
   * `503 bridge_secret_not_configured` → `BRIDGE_SECRET` is missing server-side
   * `200 {"armed":false,...}` → key is fine, bridge is disarmed; re-arm with
     `curl -X POST '...?action=ob_arm' -H 'x-tf-bridge-key: <secret>' -H 'Content-Type: application/json' -d '{"armed":true}'`

## If the secret is lost entirely

Not a disaster — nothing else depends on it. Rotate:

1. `openssl rand -base64 32` (strip any trailing CR/LF — the value is exactly 44 chars)
2. Update `BRIDGE_SECRET` in the Supabase dashboard
3. Re-enter it in each browser via Settings → Prop Trading
4. Store it in your password manager this time

Rotating locks out every browser until step 3 is done on each, so do it outside market hours.

## Related

* `BRIDGE_AUTH_DIFF.md` — what changed in v5.8.28 / order-bridge v2 and why
* Bridge config (armed / mode / hook URLs / max_per_day) is **data**, not code — it lives in
  `api_keys_store.signalstack` and is changed with `ob_arm`. No deploy needed to swap a webhook.

---

# APPENDIX — TTP 30-second minimum hold (confirmed 2026-08-04)

TTP documentation, as supplied by the trader: the hold requirement is measured **individually
between each opening/adding execution and the next subsequent closing/reducing execution**, over
the whole life of the position — not globally from a single first or last fill. MAX/FLEX rules
require ≥30s. Account FLEX10020314 is a FLEX account, so 30s applies.

**Mechanical consequence:** the binding constraint is the LAST opening execution. A partial entry
that dribbles over 8 seconds pushes the deadline 8 seconds LATER, it does not start the clock
earlier. Partial exits are each measured against the opening executions preceding them.

**Measured exposure** (mr_outcomes, all 44 trades with resolved_secs, as of 2026-08-04):

| under 30s | under 60s | fastest | p10 | p25 | median |
|---|---|---|---|---|---|
| 6 (13.6%) | 7 | 1s | 12s | 118s | 268s |

**All six sub-30s trades exited at TARGET; none was a stop.** The risk is entirely take-profit
side. In the live-cross era (entry_source populated) it is 2 of 9 — JXN 1s and DD 7s — and both
realized under 0.5R, implying net R:R at fire was under mrFire's 0.5 floor and both would have
been blocked before an order went out. Confirm with auto_verdict, do not assume.

**THE BACKTEST CANNOT SEE THIS RULE.** live3wk replay hold times: minimum 2 minutes, zero trades
under 2 minutes — a structural property of 1-minute bars (entry at the next bar's open, exit
checked from the bar after). The +13.13R headline therefore contains no exposure to the 30s rule.
It is not evidence of compliance.

**We also cannot detect a violation after the fact.** SignalStack's ack returns `price` (average
fill) but no fill timestamps, so real execution times are not observable to the widget.

**PENALTY, clarified by the trader 2026-08-05 — this is NOT a risk-management constraint.**
Closing inside 30s does NOT harm the account and is NOT a violation to be avoided. The penalty is
purely that the trade's PROFIT does not count toward the evaluation: profit pays the fees and any
remainder is withdrawn. Losses count normally. TTP therefore ENCOURAGES closing early when price
is running at your stop — cutting the loss saves real money and the clock is irrelevant to it.

Consequences:
* **NEVER delay a protective exit for the 30s clock.** A fast loss cut at 10s is strictly better
  than the same trade cut at 31s. This corrects the caution applied during the 2026-08-05 bracket
  tests, where the close was deliberately held to ~35s — fine for a test, wrong for a live trade
  moving against you.
* The rule only ever truncates FAST WINNERS, and only to zero — it never amplifies a loss.
* The "delay the take-profit child by 30s" idea below is therefore NOT clearly wrong, but it is
  marginal and unproven: it trades a guaranteed-but-uncounted win for an uncertain outcome that
  counts. The population it would help is tiny, because the sub-30s winners observed so far are
  mostly tickets the AUTO rail already rejects on net R:R. PARKED, not recommended.

Open items:
1. Read `auto_verdict` after a few AUTO-off sessions — if sub-30s crosses come back
   `NO ROOM (net R:R < 0.5)`, the existing rail already covers this and no change is needed.
2. Get TTP to state the PENALTY in writing (trade voided / day voided / account flagged). That
   sets how much engineering this deserves.
3. Only if (1) shows leakage: delay the take-profit child by 30s (entry + stop first, target
   attached later). Costs a second signal and leaves an unprotected-upside window — not free,
   and not worth building on speculation.
