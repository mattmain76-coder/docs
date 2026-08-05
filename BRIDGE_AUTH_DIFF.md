# order-bridge auth gap — v5.8.28 / order-bridge v2

**STATUS 2026-08-04: APPLIED LOCALLY, NOT DEPLOYED** (approved by user).
* `c:/Tradeflow/index.html` — edited in place, now v5.8.28. **User deploys to Cloudflare.**
* `c:/Tradeflow/order-bridge-v2.ts` — written. **NOT deployed, and must not be until
  `BRIDGE_SECRET` exists** — it fails closed, so deploying first takes the bridge offline (503).

One deviation from the sketch below: the settings field was added as another
`h('div',{className:'fg'},...)` in the existing field list, not as a new `fr` row — that is how
every other prop-settings field is built.

## The problem

`order-bridge` is deployed with `verify_jwt=false` and its handler performs **no authentication
of its own**. The widget sends `Authorization: Bearer <SB_KEY>`, but the function never reads it.
So anyone who knows the function URL can:

* `ob_place` / `ob_close` / `ob_cancel` — send orders to your TTP account
* `ob_arm` — arm/disarm the bridge, flip test↔prod, **overwrite your hook URLs**
* `ob_log` — read your full order history (payloads and responses)

While `mode=test` this was contained. With `prod_url` now populated, one `ob_arm {mode:'prod'}`
from anyone turns that into live orders.

**Turning on `verify_jwt` does NOT fix this.** Supabase would then accept any valid project JWT —
and the anon/publishable key IS one. That key ships inside `index.html`, so it is public by
construction. The check has to be a secret the browser holds but the page does not contain.

## The approach

A shared secret in a Deno env var (`BRIDGE_SECRET`), sent by the widget as `x-tf-bridge-key`.

* The secret is **never in the repo, never in `index.html`, never in the served page**. It lives
  in Supabase function secrets server-side, and in your browser's `localStorage` client-side —
  you type it once per browser, exactly like your other keys.
* **Fails CLOSED.** If `BRIDGE_SECRET` is unset, every action is refused. A misconfigured deploy
  cannot silently leave the bridge open.
* `ob_status` is gated too. That is deliberate and fail-safe: a bad key makes `ob_status` return
  `{ok:false}`, the widget's poll leaves state at `{armed:false}`, and `mrFire` short-circuits on
  `'bridge disarmed'`. Wrong key ⇒ no orders, rather than orders with no status.
* Constant-time comparison, so the endpoint is not a character-at-a-time oracle.

This does not make the bridge publicly safe in an absolute sense — it makes possession of the
function URL insufficient, which is the actual gap.

---

## 1. Edge function — `order-bridge/index.ts`

### 1a. Header comment (append after the existing `DAILY CAP` bullet)

```diff
 //   * EVERYTHING LOGGED: payload + response + http status per request, so actual fills
 //     (SignalStack returns id/status/price) sit beside the modeled fills for slippage.
+//   * v2 (2026-08-04) AUTHENTICATED: every action requires header x-tf-bridge-key matching
+//     the BRIDGE_SECRET env var. verify_jwt is false and cannot help here — Supabase would
+//     accept the anon key, which ships inside index.html and is therefore public. The secret
+//     lives in function secrets (server) and localStorage (client); it is never served.
+//     FAILS CLOSED: no BRIDGE_SECRET configured => every action refused, including ob_status.
+//     Gating ob_status is deliberate: a bad key leaves the widget's obSt at {armed:false},
+//     so mrFire/gfFire short-circuit on 'bridge disarmed' and nothing is ever sent.
```

### 1b. Add the auth helpers (insert immediately after the `resp()` helper)

```diff
 function resp(d:unknown,s=200){return new Response(JSON.stringify(d),{status:s,headers:HDRS});}
+
+// Constant-time string compare. Length is allowed to leak (it is not the secret's entropy);
+// the byte comparison is not, so this endpoint cannot be used as a character oracle.
+function safeEq(a:string,b:string):boolean{
+  if(a.length!==b.length)return false;
+  let d=0;for(let i=0;i<a.length;i++)d|=a.charCodeAt(i)^b.charCodeAt(i);
+  return d===0;
+}
+function authFail(req:Request):Response|null{
+  const secret=Deno.env.get('BRIDGE_SECRET')??'';
+  if(!secret)return resp({ok:false,error:'bridge_secret_not_configured'},503);
+  const got=req.headers.get('x-tf-bridge-key')??'';
+  if(!got||!safeEq(got,secret))return resp({ok:false,error:'unauthorized'},401);
+  return null;
+}
```

### 1c. Enforce it (in `Deno.serve`, immediately after the OPTIONS preflight)

```diff
     if(req.method==='OPTIONS')return new Response(null,{headers:CORS});
+    // AFTER the preflight — a CORS preflight carries no custom headers by definition, so
+    // authenticating it would break every browser call before it started.
+    const denied=authFail(req);
+    if(denied)return denied;
     const url=new URL(req.url),action=url.searchParams.get('action')??'';
     const cfg=await getCfg();
```

That is the whole server change. `CORS` already sends `Access-Control-Allow-Headers:'*'`, so the
custom header passes preflight with no CORS edit.

---

## 2. Widget — `index.html`

### 2a. Version bump (both locations, per the standing rule)

```diff
-<title>TradeFlow v5.8.27</title>
+<title>TradeFlow v5.8.28</title>
```

```diff
-var VERSION='5.8.27';
+var VERSION='5.8.28';
```

### 2b. Bridge key accessors + send the header (at `obCall`, ~line 519)

Its own `localStorage` key on purpose — **not** `tf_api_keys`, because that blob is pushed to the
server by `pushKeysToServer()`, and the credential that guards the server must not be shipped to it.

```diff
 var OB_URL='https://krpkekrodvsunrdtvlrk.supabase.co/functions/v1/order-bridge';
+// v5.8.28: bridge shared secret. Deliberately NOT in tf_api_keys — that blob is synced to
+// Supabase by pushKeysToServer(), and the key that authenticates us TO the bridge must never
+// be uploaded to it. Entered once per browser in Settings > Prop Trading. Empty => the bridge
+// answers 401, obSt stays {armed:false}, and no order can be sent.
+function getBridgeKey(){ try{ return localStorage.getItem('tf_bridge_key')||''; }catch(e){ return ''; } }
+function setBridgeKey(v){ try{ localStorage.setItem('tf_bridge_key',v||''); return true; }catch(e){ return false; } }
 function obCall(action, body){
   return fetch(OB_URL+'?action='+action,{
     method: body ? 'POST' : 'GET',
-    headers: {Authorization:'Bearer '+(window.SB_KEY||''),'Content-Type':'application/json'},
+    headers: {Authorization:'Bearer '+(window.SB_KEY||''),'Content-Type':'application/json',
+              'x-tf-bridge-key':getBridgeKey()},
     body: body ? JSON.stringify(body) : undefined
   }).then(function(r){ return r.json(); }).catch(function(e){ return {ok:false,error:String(e)}; });
 }
```

### 2c. Settings field (Prop Trading panel, ~line 6991 for state and ~line 7420 for the field)

State, beside the other prop settings:

```diff
   var st19b=useState(_defProp.perShareFee!=null?_defProp.perShareFee:0); var propPerShare=st19b[0]; var setPropPerShare=st19b[1];
+  // v5.8.28: order-bridge shared secret. Stored on its own localStorage key, NOT in
+  // tf_prop_settings — savePropSettings' blob has no business holding a credential.
+  var st19c=useState(getBridgeKey()); var propBridgeKey=st19c[0]; var setPropBridgeKeyS=st19c[1];
```

Field, after the Per-Share Fee group:

```diff
           h('div',{className:'fg'},
             h('label',{className:'fl'},'Per-Share Fee ($ / share / side)'),
             h('input',{className:'fi mi',type:'number',step:0.001,min:0,value:propPerShare,onChange:function(e){setPropPerShare(parseFloat(e.target.value)||0);}})
           )
+        ),
+        h('div',{className:'fr'},
+          h('div',{className:'fg'},
+            h('label',{className:'fl'},'Order-Bridge Key (per browser — never leaves this device)'),
+            h('input',{className:'fi mi',type:'password',autoComplete:'off',value:propBridgeKey,
+              placeholder:'paste BRIDGE_SECRET',
+              onChange:function(e){ setPropBridgeKeyS(e.target.value); }})
+          )
         ),
```

Persist it in the existing Save handler — one line, before the `savePropSettings` call:

```diff
           h('button',{className:'btn btn-g btn-sm',onClick:function(){
+            setBridgeKey(propBridgeKey);   // v5.8.28: separate store, separate write
             // v5.6.0: report the ACTUAL result. A silent quota failure here previously left the
```

---

## 3. Rollout order — this sequence matters

Doing these out of order leaves a window where the bridge answers 401 and the widget shows
disarmed. Nothing unsafe happens, but you would be locked out mid-session.

1. **Generate a secret** (32 bytes, URL-safe):
   ```bash
   openssl rand -base64 32
   ```
2. **Set it in Supabase first**, while the old function is still deployed and ignoring the header:
   Dashboard → Edge Functions → Secrets → add `BRIDGE_SECRET`. Or:
   ```bash
   supabase secrets set BRIDGE_SECRET='<paste>' --project-ref krpkekrodvsunrdtvlrk
   ```
3. **Enter the same value in the widget** (Settings → Prop Trading → Order-Bridge Key → Save).
   Harmless now — the deployed function ignores the header.
4. **Deploy order-bridge v2.** Auth takes effect on the next request.
5. **Verify**, in this order:
   ```bash
   # no header -> 401
   curl -s '<OB_URL>?action=ob_status'
   # correct header -> the usual status JSON
   curl -s '<OB_URL>?action=ob_status' -H 'x-tf-bridge-key: <paste>'
   ```
   Then reload the widget and confirm the bridge pill shows **armed** again. If it shows
   disarmed, the browser key and the secret do not match — fix that before trading, because in
   that state `mrFire` will refuse every send.

## 4. What this does not cover

* **`Access-Control-Allow-Origin` is still `*`.** With auth in place that is no longer a hole
  (a caller needs the secret regardless of origin), but if you later want defence in depth,
  pinning it to your Vercel origin is a two-line change. Left alone here because `file://`
  origins send `Origin: null` and I do not know whether you still open the page that way.
* **Rotation.** Changing the secret means updating the Supabase secret and re-entering it in each
  browser. There is no rotation UI; that is fine at one user.
* **The secret is in `localStorage`**, so any XSS in the page can read it. That is true of the
  Schwab tokens already there; this does not make it worse, but it is the residual risk.
