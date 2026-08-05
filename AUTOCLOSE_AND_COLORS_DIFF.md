# v5.8.29 — automated exits, AUTO verdict logging, card colour legibility

**Nothing applied.** Proposal only — `index.html` is untouched at v5.8.28. One DB migration.

Three independent changes; each can be taken alone.

| # | change | risk |
|---|---|---|
| A | Card colours: labels match their values; Target orange, Shares yellow | none — display only |
| B | AUTO verdict logging: record what the automation *would* have done | low — new column, dry-run path |
| C | **Automated exits** on the 120-min time stop and 15:30 flat | **highest — sends live orders** |

---

## A. Card colours (display only)

### A1. Add a yellow to the palette (`:root`, ~line 21)

`--or` (orange `#ff6b35`) already exists. Yellow does not.

```diff
   --am:#ffb340;--am2:rgba(255,179,64,.1);
   --or:#ff6b35;--or2:rgba(255,107,53,.1);
+  --ye:#ffe14d;--ye2:rgba(255,225,77,.1);
   --pu:#b87fff;--pu2:rgba(184,127,255,.1);
```

### A2. `fld()` — label takes the value's colour

The label is currently hard-coded to `var(--t1)` at 0.7 opacity, which is what makes "Shares:" read
grey. **Two definitions**, MR (~5257) and gap-fail (~6148) — identical change, both shown.

MR:
```diff
   function fld(lbl, val, col, S) {
     return h('span', { style: { whiteSpace: 'nowrap' } },
-      h('span', { style: { color: 'var(--t1)', opacity: 0.7 } }, lbl + ' '),
+      // v5.8.29: label inherits the VALUE's colour. Reading a ticket into broker software is
+      // a scan for one number, and a grey label on a coloured value forces the eye to parse
+      // the pair. Same hue, slightly dimmer, keeps the label subordinate without hiding it.
+      h('span', { style: { color: col || 'var(--t1)', opacity: 0.75 } }, lbl + ' '),
       h('span', { style: { color: col || 'var(--t1)', fontWeight: 600 } }, val));
   }
```

Gap-fail (same, no `S` parameter):
```diff
   function fld(lbl, val, col) {
     return h('span', { style: { whiteSpace: 'nowrap' } },
-      h('span', { style: { color: 'var(--t1)', opacity: 0.7 } }, lbl + ' '),
+      h('span', { style: { color: col || 'var(--t1)', opacity: 0.75 } }, lbl + ' '),
       h('span', { style: { color: col || 'var(--t1)', fontWeight: 600 } }, val));
   }
```

That one edit makes **every** label match its number: Entry blue, Stop red, R:R, Risk/sh — not just
the two below.

### A3. Target → orange, Shares → yellow (MR card, ~line 5384)

```diff
-        fld('Target:', fmtP(tTgt), 'var(--am)', S),
+        fld('Target:', fmtP(tTgt), 'var(--or)', S),
```

```diff
-        fld('Shares:', sh ? String(sh.use) : '-', sh && sh.capped ? 'var(--am)' : 'var(--t1)', S),
+        // v5.8.29: Shares is always yellow now. The BP-cap signal moves entirely to the amber
+        // '(BP cap, risk $N)' suffix on the next line — colour-coding it amber made the most
+        // scanned number on the card change colour for a reason unrelated to its value.
+        fld('Shares:', sh ? String(sh.use) : '-', 'var(--ye)', S),
```

Target was `--am` and Shares-when-capped was also `--am`; after this Target is `--or` and Shares is
`--ye`, so the two never collide.

---

## B. AUTO verdict logging

**The gap:** with AUTO off, `mrFire` returns at line 1 and never evaluates its rails, so
`mr_outcomes` records *every* live cross with no way to tell which ones the automation would have
taken. That makes the shadow book a superset, not a forecast.

**Fix:** evaluate every rail even when AUTO is off, record the verdict, send nothing.

### B1. Migration

```sql
alter table mr_outcomes add column if not exists auto_verdict text;
```

### B2. Verdict ref (beside `obSentRef`, ~line 4655)

```diff
   var obSentRef = useRef({});
+  // v5.8.29: last mrFire verdict per symbol. Written on every evaluation, including dry runs
+  // with AUTO off, and copied into mr_outcomes.auto_verdict by startMrTrade.
+  var mrVerdictRef = useRef({});
```

### B3. `mrFire` — dry-run path (~line 4666)

```diff
   function mrFire(c, viaAuto) {
+    // v5.8.29: DRY RUN. With AUTO off, evaluate every rail and RECORD the verdict, then stop.
+    // Nothing is sent, reserved, or tracked. This is what lets an AUTO-off session answer
+    // "what would the automation have done" instead of just "what crossed".
+    var dry = !!viaAuto && !mrAutoRef.current;
+    function V(v) { if (dry) { mrVerdictRef.current[c.symbol] = v; return null; } return v; }
-    if (!obStRef.current.armed) return 'bridge disarmed';
-    if (viaAuto && !mrAutoRef.current) return null;
-    if (obSentRef.current[c.symbol]) return 'already sent';
+    if (!obStRef.current.armed) return V('bridge disarmed');
+    if (obSentRef.current[c.symbol]) return V('already sent');
```

Then wrap the remaining rejections — every `return '…'` in `mrFire` becomes `return V('…')`:

```
'outside entry window (9:35–11:04 ET)'   'ticket incomplete'   'price outside bracket'
'insane quote'   'NO ROOM (net R:R < 0.5)'   'no size (risk budget)'   'insufficient free BP …'
```

The AUTO edge gate records its arithmetic instead of returning a bare `null`:

```diff
     if (viaAuto) {
       var pRR = parseFloat(c.risk_reward) || parseFloat(c.planned_rr) || 0;
       var priceRisk = Math.abs(lp - stop);
       var edge = pRR >= 2 ? 0.45 : pRR >= 1.5 ? 0.15 : pRR >= 1 ? 0.35 : 0.20;
       var expNet = priceRisk > 0 ? edge - Math.max(0, sp - 0.05) / priceRisk : 0;
-      if (expNet < 0.15) return null;
+      if (expNet < 0.15) return V('auto skip: expNet ' + expNet.toFixed(2) + ' < 0.15 (RR ' + pRR.toFixed(2) + ', sp ' + sp.toFixed(2) + ')');
     }
```

And immediately before the send side-effects:

```diff
     var sh2 = shares(netRisk, lp);
-    if (!sh2 || !(sh2.use > 0)) return 'no size (risk budget)';
-    if (sh2.use * lp > bpFree()) return 'insufficient free BP ($' + Math.round(bpFree()) + ' free)';
+    if (!sh2 || !(sh2.use > 0)) return V('no size (risk budget)');
+    if (sh2.use * lp > bpFree()) return V('insufficient free BP ($' + Math.round(bpFree()) + ' free)');
+    // Every rail passed. On a dry run this is the whole answer — stop before any side effect.
+    if (dry) { mrVerdictRef.current[c.symbol] = 'WOULD SEND ' + sh2.use + ' sh @ ' + lp.toFixed(2); return null; }
     obSentRef.current[c.symbol] = 1; obSentTodayRef.current.n++;
```

### B4. Persist it (`startMrTrade` insert, ~line 4917)

`mrFire` runs before `startMrTrade` in the latch, so the ref is already populated.

```diff
             spread_at_detect: sprd0, entry_source: t.src
+            , auto_verdict: mrVerdictRef.current[sym] || null   // v5.8.29
           }).select('id').single().then(function (r2) {
```

Query it afterwards with:
```sql
select scan_date, symbol, auto_verdict, net_r
from mr_outcomes where scan_date >= '2026-08-05' order by 1,2;
```

---

## C. Automated exits — the real gap

> ## ⚠ REVISED (2026-08-05, after a second prod test) — the sweep is HARMFUL, not mandatory
>
> **My first conclusion here was wrong and is retracted.** I wrote that `ob_close` "does not
> close the position". It does. What actually happened in test 1 is that **my own `ob_cancel`
> cancelled the closing order.**
>
> Test 2 (08:27 ET, no cancel sent afterwards) isolated it:
>
> | step | result |
> |---|---|
> | `ob_place` bracket (TP 322 / SL 298) | filled 308.79, both legs created |
> | `ob_close` | `accepted`, no price — **both legs reaped**, closing order submitted |
> | observe, touch nothing | position open; **one working order: sell 1 @ 308.59** |
>
> That working order IS the closer. In test 1 the identical order is what `ob_cancel` killed
> ("Orders cancelled: 1") — which is why the position survived. I destroyed the close and then
> blamed the close.
>
> **Why it did not fill:** the closer is a MARKET order (trader-confirmed), and venues largely
> do not execute market orders pre-market, so it rested. Both real triggers for this code — the
> 120-minute time stop and the 15:30 flat — occur during RTH, where a market order fills
> immediately. **The pre-market test could not exercise the mechanism.**
>
> ### Consequences for C
> * **DELETE the `ob_cancel` sweep.** `close` already reaps the children, and cancelling
>   afterwards destroys the flattening order — creating the exact naked-position bug the sweep
>   was meant to prevent. This inverts the previous note in this file.
> * An automated exit is **1 signal**, not 2.
> * **Blocker: we have no position visibility.** SignalStack is fire-and-forget and the widget
>   cannot query the account, so C cannot verify the close filled. In RTH a market order is
>   near-certain to fill, but "near-certain" is doing real work in that sentence.
> * **Re-test in RTH before shipping**: bracket -> fill -> `ob_close` -> confirm flat with no
>   working orders, having sent nothing else.
>
> The section below is otherwise structurally sound; only the sweep must come out.

### C1. `mrAutoClose` (immediately after `mrFire`)

```diff
+  // v5.8.29: AUTOMATED EXIT. Only fires for the two resolutions the broker cannot handle
+  // itself; 'stopped' and 'target' are the bracket children doing their job.
+  // Gated on obSentRef==='ok' — we only close what WE sent, never a hand-placed position.
+  // NOT gated on the AUTO toggle: flattening is risk-reducing and must still happen if AUTO
+  // was switched off after the entry went out.
+  var obClosedRef = useRef({});
+  function mrAutoClose(sym, reason) {
+    if (reason !== 'time_stop' && reason !== 'eod_flat') return;
+    if (obSentRef.current[sym] !== 'ok') return;
+    if (obClosedRef.current[sym]) return;                 // one-shot
+    obClosedRef.current[sym] = 1;
+    obCall('ob_close', { symbol: sym, source: 'mr_' + reason }).then(function (r) {
+      obClosedRef.current[sym] = (r && r.ok) ? 'closed' : 'err';
+      // !!! DO NOT SHIP AS WRITTEN — see the STOP-SHIP note under section C. !!!
+      // Measured on the prod lane 2026-08-05 07:58 ET (1 share AAPL, TP 320 / SL 300):
+      // ob_close returned 201 "accepted" and DID NOT CLOSE THE POSITION. It appears to have
+      // cancelled ONE working order; the position stayed open and the second leg survived
+      // until an explicit ob_cancel ('Orders cancelled: 1'). The position was only flattened
+      // by an explicit opposing order (sell 1 @ limit 305 -> filled 307.75).
+      // As written, this function would: mark the trade resolved, release its buying power,
+      // cancel the stop and target, and LEAVE AN UNPROTECTED OPEN POSITION. That is strictly
+      // worse than doing nothing. Rebuild the exit on an explicit opposing order with a real
+      // quantity (proven to work) and re-test the same way before this goes anywhere near
+      // automation.
+      obCall('ob_cancel', { symbol: sym, source: 'mr_' + reason + '_sweep' }).then(function () {});
+      setChartTick(function (t) { return t + 1; });
+    });
+  }
```

### C2. Call it at resolution (~line 4981)

```diff
-          if (t.resolution) { t.resolvedSecs = Math.round(el); finalizeMrTrade(t); }
+          if (t.resolution) {
+            t.resolvedSecs = Math.round(el);
+            finalizeMrTrade(t);
+            try { mrAutoClose(sym, t.resolution); } catch (eac) {}   // v5.8.29
+          }
```

### C3. Version bump (both locations)

```diff
-<title>TradeFlow v5.8.28</title>
+<title>TradeFlow v5.8.29</title>
```
```diff
-var VERSION='5.8.28';
+var VERSION='5.8.29';
```

---

## Before trusting C

1. **Verify `close` semantics with a 1-share RTH probe.** Send a bracket that will fill (1 share,
   marketable, tight target/stop), then `ob_close` it and check in TraderEvolution whether the two
   child orders are gone. If `close` already reaps them, the sweep is redundant and can be dropped
   to save a signal.
2. **Signal budget.** A managed exit costs 1–2 signals on top of the entry, so a 120-min trade is
   up to 3. Fine at 250/month; impossible on the free tier.
3. **Gap-fail is deliberately excluded** — no `gfAutoClose`. GF has no time stop by spec (15:30
   flat only) and is not being traded. If GF AUTO is ever armed, it needs the same treatment.
4. **The BP ledger still cannot see manual exits.** If you close a position by hand in
   TraderEvolution, `bpFree()` stays reserved until the shadow tracker resolves it.

---

## D. Hold clock freezes at resolution (added 2026-08-04, after the DD screenshot)

**Not cosmetic.** `heldS` is computed from `Date.now()` unconditionally, so the clock keeps
running after a trade resolves — and `holdOk = heldS >= 30` is derived from it. A trade that
breached TTP's 30-second minimum hold therefore displays as COMPLIANT (green) once 30 seconds of
wall clock have passed.

Evidence, 2026-08-04: DD resolved at `resolved_secs = 7` and JXN at `1`, yet the DD card read
`held 529:09` in green at 18:29 ET. Those two were `entry_source='live_cross'` (paper, nothing
routed), so no real breach occurred — but with AUTO armed they are exactly the rows that matter.

Two defects, both required:

### D1. Freeze the clock (renderCard, ~line 5459)

```diff
       var tt = tradeRef.current[c.symbol];
       if (tt) {
-        var heldS = Math.max(0, Math.round((Date.now() - tt.startTs) / 1000));
+        // v5.8.29: once resolved, hold time is the RESOLUTION duration, not wall clock since
+        // entry. The old form kept counting forever, which made a 7-second trade read
+        // 'held 529:09' — and, worse, flipped holdOk (TTP 30s minimum) to green on a trade
+        // that actually breached it. resolvedSecs is what finalizeMrTrade recorded.
+        var heldS = (tt.resolution && tt.resolvedSecs != null)
+                  ? tt.resolvedSecs
+                  : Math.max(0, Math.round((Date.now() - tt.startTs) / 1000));
```

### D2. Restore the timings when adopting a finished row (startMrTrade, ~line 4906)

Without this, D1 has nothing to read on any trade adopted after a page reload — which is why the
screenshot shows a bare `TARGET` instead of `TARGET @7s`.

```diff
-      sb.from('mr_outcomes').select('id,tracking_done,resolution')
+      sb.from('mr_outcomes').select('id,tracking_done,resolution,resolved_secs,target_secs,stop_secs')
         .eq('scan_date', todayStr()).eq('symbol', sym).maybeSingle()
         .then(function (res) {
           var ex = res && res.data;
-          if (ex && ex.tracking_done) { t.done = true; t.resolution = ex.resolution || null; return; }
+          if (ex && ex.tracking_done) {
+            // v5.8.29: carry the recorded timings back onto the tracker so the card can show
+            // the real hold and the '@Ns' suffix instead of a bare TARGET/STOPPED.
+            t.done = true; t.resolution = ex.resolution || null;
+            t.resolvedSecs = ex.resolved_secs != null ? ex.resolved_secs : null;
+            t.tgtSecs      = ex.target_secs   != null ? ex.target_secs   : null;
+            t.stopSecs     = ex.stop_secs     != null ? ex.stop_secs     : null;
+            t.targeted     = ex.resolution === 'target';
+            t.stopped      = ex.resolution === 'stopped';
+            return;
+          }
```

### Note on the sub-30-second tail

The 1s/7s resolutions are live-cross entries into a fast move: the latch fires late, the target is
nearly hit already, and realized R collapses (DD booked +0.43 against a 0.75x-room target).
`mrFire` already recomputes net R:R from the LIVE price and rejects below 0.50, so those tickets
are probably never sent — but "probably" is not evidence. Change B's `auto_verdict` settles it:
run AUTO-off with B deployed for a few sessions and read whether those rows say `NO ROOM` or
`WOULD SEND`. Do that before arming AUTO.

Separately: confirm whether TTP's minimum-hold rule applies to broker-side bracket TARGET fills.
If it does, it is in structural tension with a book whose median hold is 19 minutes but whose tail
reaches single-digit seconds.
