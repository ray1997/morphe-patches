# Self-hosted sync — Lose Weight App for Men

Target: `menloseweight.loseweightappformen.weightlossformen` 2.4.37 (XAPK).

The app syncs custom training plans and exercise progress through Firebase Storage. Every
request is built from one constant: the network request class `Lrb/d` (obfuscated) holds
`public static final Uri k = Uri.parse("https://firebasestorage.googleapis.com/v0")`,
initialized in its `<clinit>`. The string appears exactly once in the dex (classes4.dex).

The patch fingerprints that constant with a `strings` fingerprint (matching the URL itself,
so it does not depend on the obfuscated class name), finds the `const-string` instruction
and replaces its value with the configured server URL. The bundled firebase-storage
21.0.0 SDK then talks to that server over the same REST API:

- `GET /v0/b/<bucket>/o/<path>` — metadata (generation check),
- `GET /v0/b/<bucket>/o/<path>?alt=media` — backup download,
- resumable `POST /v0/b/<bucket>/o?name=...&uploadType=resumable` + chunk `POST`s — upload,
- `DELETE /v0/b/<bucket>/o/<path>` — delete.

The `Authorization: Firebase <token>` and `x-firebase-appcheck` headers are only sent when
a token exists (none in the sync path), so the server ignores both. The bucket stays
`lose-weight-app-for-men.appspot.com`; only the host changes.

The **Storage server URL** option defaults to `https://fit.toonwk.uk/v0` — a self-hosted
Docker service on the home server, fronted by Nginx Proxy Manager on the LAN
(`*.toonwk.uk`, reachable from outside through Tailscale with LAN access). Pointing the
option back at `https://firebasestorage.googleapis.com/v0` restores Google's cloud.

Verified against the real 2.4.37 XAPK: the patched `Lrb/d;-><clinit>` holds
`const-string v0, "https://fit.toonwk.uk/v0"`, the old URL has no code references left,
and the modified class is moved into a new dex (STRIP_FAST mode).