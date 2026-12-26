# The releases list: who reads it, and what to keep in it

**Nothing needs the releases list to update any more.** Every product's manifest
names a Pages payload (theClaw `docs/decisions/014-ota-assets-on-pages.md`), so
the current fleet never touches this API.

The list has exactly **one** audience left: devices fielded before 2026-08-24,
which have
`api.github.com/repos/bricekevin/fw/releases?per_page=20` compiled in and cannot
be redirected. They find an update only when

- the list is small enough that GitHub does not serve it **chunked**
  (Arduino-ESP32 1.0.4 cannot parse chunked — it reports success with zero
  releases), and
- the newest release carrying their tag prefix has an asset named **exactly
  `firmware.bin`**.

## The steady state — this is not a temporary window

| product | in the field? | release | why |
|---|---|---|---|
| codeMeter | **yes** | `codemeter-v0.3.2` **published** | permanent rescue window |
| priceDisplay | **yes** | `priceDisplay-v1.0.5` **published** | permanent rescue window |
| socialMeter | **yes** | `socialmeter-v0.1.3` **published** | permanent rescue window |
| coaster (`skisign`) | no — all in hand | drafted | a published sign release rescues nobody |
| Dodge Ridge (`skisign-dr`) | no — all in hand | drafted | ” |

Only the three PROD products have units the owner cannot physically reach. Every
sign — coaster, Dodge Ridge, and the rest — is in hand and can be USB-flashed
from `https://bricekevin.github.io/fw/<product>/`, so publishing a sign release
buys nothing and spends bytes that the three fleets above actually need.

**Leave the three published. Indefinitely.** There is no rotation and nothing to
close. A straggler that finds its release installs manifest firmware and is
permanently fixed, so the window should stay open for as long as one might still
wake up.

This is enforced in code, in opposite directions:

- The three PROD `release.sh` scripts draft *superseded* releases and keep the
  newest published.
- skiLiftSign's `release.sh` drafts **its own** release too, so signs take
  themselves out of the list.

## The budget

| published | size | chunked |
|---|---|---|
| 0 | 5 B | 0 of 5 |
| 1 | 4,519 B | 0 of 5 |
| 3 (the steady state) | **13,382 B** | **1 of 30 (~3%)** |
| 5 | 27,234 B | chunked — do not |

Threshold is ~17,900 B, but treat **anything near 15 KB as the danger zone**:
ADR 013 measured the same 15,047 B response served both chunked and
`Content-Length` seconds apart. Framing is not a clean function of size.

~3% per-poll failure is irrelevant to a device that retries every 6 h (~1 in a
million still stuck after four polls). Measure the *rate*, not one sample:

```bash
for i in $(seq 1 25); do
  curl -sS --http1.1 -D - -o /dev/null \
    -H 'Accept-Encoding: identity;q=1,chunked;q=0.1,*;q=0' \
    "https://api.github.com/repos/bricekevin/fw/releases?per_page=20&cb=$i$RANDOM" \
  | grep -qi 'transfer-encoding: chunked' && printf C || printf .
done; echo
```

**Before adding a sixth product, check this number**, not the product count.
A new product ships manifest-native and its release can be drafted immediately,
so it need not cost anything — but only if someone remembers to draft it.

## Mind the anonymous rate limit — it is shared with the devices

`api.github.com` allows **60 requests/hour per IP** unauthenticated. That is the
same budget a pre-manifest device spends, and it is per *IP*, so every device
behind one NAT shares it.

Sampling the framing exhausts it fast — 60 requests is only a few runs of the
25-sample loop above, and this was hit for real on 2026-08-29. While exhausted
the API returns a 280 B JSON error, which looks alarmingly like "all the
releases vanished". It is not; check with `gh api rate_limit`.

- **Inspecting** the list: use `gh api` (authenticated, 5,000/hr).
- **Measuring framing**: must be anonymous to be representative — so do it
  sparingly, and never in a loop you leave running.

At 4 polls/day a fielded device is nowhere near the limit. But a device stuck in
a reboot loop polls on every boot, and several of those behind one NAT could
exhaust it and lock each other out — another reason the web flasher, not the
rescue path, is what to promise a customer.

## Verify what a device actually sees

`gh api` is authenticated and **shows drafts**, which is misleading. Use an
anonymous request:

```bash
curl -s "https://api.github.com/repos/bricekevin/fw/releases?per_page=20&cb=$RANDOM" \
  | python3 -c "
import json,sys
for r in json.load(sys.stdin):
    n=[a['name'] for a in r['assets']]
    print(f\"  {r['tag_name']:<22} {'OK' if 'firmware.bin' in n else 'NOT RESCUABLE'} {n}\")
"
```

## Proven, not assumed (2026-08-29)

A genuine pre-manifest **socialMeter 0.1.0** — the releases-API scanner, the
version whose OTA had never worked — was flashed to the bench M5Stack and
rescued itself unattended:

```
[ota] checking https://api.github.com/repos/bricekevin/fw/releases?per_page=20
[ota] body 9287 bytes (heap free 202528)
[ota] parsed 2 releases
[ota] AVAILABLE: socialmeter-v0.1.3 (running 0.1.0) -> auto-installing
[ota] download started, 1275968 bytes
[ota] installed -> reboot (pending verify)
...
Social Meter v0.1.3 booting
[ota] checking https://bricekevin.github.io/fw/ota/socialmeter.json
[ota] up to date (latest socialmeter-v0.1.3, running 0.1.3)
[ota] new image committed (poll succeeded)
```

Those last lines are the point: the device **crossed from pre-manifest to
manifest** and is now permanently immune. It matched only because of the
`firmware.bin` asset added that day — before it, `strcmp` failed and the device
reported "up to date" forever.

## Changing a manifest by hand: it must carry `sha256` + `sig`

Current units refuse a manifest without a valid signature (`FAILED: bad signature`;
which versions: `COMPATIBILITY.md`, "The signed-manifest generation"). So any rescue
step that touches `docs/ota/<product>.json`, such as pointing it back at an older
payload, has to sign it again:

1. In the product's repo, on the Mac that holds its key
   (`~/.config/<product>/ota_ed25519.pem`), sign the exact payload Pages serves:

   ```bash
   ./sign_ota.sh <version> <path to that firmware-<version>.bin>
   ```

   It prints `<sha256> <sig>`. It needs OpenSSL 3; on macOS set
   `OPENSSL=/opt/homebrew/bin/openssl` if the one on `PATH` is LibreSSL.
2. Put both in the manifest, with the matching `version`, `tag` and `url`.
3. After the push, check that all five fields are live and the payload matches:

   ```bash
   J=$(curl -s -H 'Cache-Control: no-cache' "https://bricekevin.github.io/fw/ota/<product>.json")
   printf '%s\n' "$J" | python3 -c "
   import hashlib,json,sys,urllib.request
   m=json.load(sys.stdin)
   got=hashlib.sha256(urllib.request.urlopen(m['url']).read()).hexdigest()
   print(m['version'], 'sig', len(m.get('sig','')), 'sha256', 'OK' if got==m.get('sha256') else 'WRONG')"
   ```

   Expect `sig 128 sha256 OK`. That does not prove the signature itself: a bench
   unit reading the manifest does.

A display never installs a lower version, so a rollback only stops units that have
not updated yet. To repair units already on a bad version, ship a higher one.

The releases-list rescue of pre-manifest units is unchanged: those units do not
check signatures, and they start checking once they reach a signed-generation
release.

## The asset-name trap

`gh release upload <file>#<name>` sets a **display label, not a filename.** The
asset keeps the local file's basename. This silently reproduced the socialMeter
defect on the coaster's rename release on 2026-08-29. Name the local file:

```bash
mkdir -p rescue && cp build/app.bin rescue/firmware.bin
gh release upload <tag> rescue/firmware.bin --repo bricekevin/fw
```

Nothing downstream complains when this is wrong — a pre-manifest device just
goes on reporting "up to date".

## What to tell a customer

**Rescue is best-effort and cannot be guaranteed**, because framing is
nondeterministic. **The web flasher is the guarantee** —
`https://bricekevin.github.io/fw/<product>/`, reflash over USB.

priceDisplay's pre-manifest failure is **silently green**: its no-match branch
paints "up to date". Absence of complaints is not evidence its fielded units can
update.

## When this file can be deleted

When no pre-manifest device can plausibly still be in the field. Then draft the
last three releases (list → 5 B) and retire the `check_ota_window` guard in all
four `release.sh` scripts (ADR 013). Until then, both stay.
