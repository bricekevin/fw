# Can every fielded device still reach the latest firmware?

Signed-manifest generation added 2026-12-26 (see "The signed-manifest generation").

Audited 2026-08-29 by reading the OTA source **at each release tag**, not by
inferring from dates. Answer: **yes, every generation, with one dated caveat**
(the ISRG cross-sign, at the bottom).

Only three products have units in the field: **codeMeter, priceDisplay,
socialMeter**. Every sign (coaster, Dodge Ridge, and the rest) is in hand and is
recovered over USB from `https://bricekevin.github.io/fw/<product>/`.

**Sports Meter** (added 2026-10-11) went on sale on 2026-10-10. It was born on
the MANIFEST mechanism and has never had a GitHub Release, so it adds nothing
to the releases list the older units of the three products above still parse.
Its rows are in the table below; its web flasher is
`https://bricekevin.github.io/fw/sportsmeter/`.

## The mechanisms

| | Reads | Needs from us |
|---|---|---|
| **RELEASES-API** (older) | `api.github.com/repos/bricekevin/fw/releases?per_page=20` — compiled in, unredirectable | a **published**, tag-prefixed release whose asset is named **exactly `firmware.bin`**, in a response GitHub does not serve chunked |
| **MANIFEST** (current) | `bricekevin.github.io/fw/ota/<product>.json` — ~140 B, always `Content-Length` | the manifest to resolve, and the URL it names to return 200 |
| **SIGNED MANIFEST** (newest) | the same manifest, plus its `sha256` and `sig` fields | all of the above, **and** a valid Ed25519 `sig` over the version and `sha256`. An unsigned manifest is refused |

## Every released generation

| product | versions | mechanism | reaches latest today? |
|---|---|---|---|
| codeMeter | `v0.0.2`–`v0.2.0` (legacy unprefixed), `codemeter-v0.2.2`–`v0.2.8`, `v0.3.0` | RELEASES-API, asset `firmware.bin` | **yes** — `codemeter-v0.3.2` is published with that exact asset name |
| codeMeter | `codemeter-v0.3.1`–`v0.5.2` | MANIFEST | **yes** |
| codeMeter | `codemeter-v0.5.4` and later (`v0.5.3` was held, never on the fleet manifest) | SIGNED MANIFEST | **yes** |
| priceDisplay | `v1.0.3` and earlier | RELEASES-API | **yes** — `priceDisplay-v1.0.11` published, asset `firmware.bin` |
| priceDisplay | `v1.0.4`–`v1.0.7` | MANIFEST | **yes** |
| priceDisplay | `v1.0.8` and later (`v1.0.8`–`v1.0.10` were held, never on the fleet manifest) | SIGNED MANIFEST | **yes** — the fleet manifest is signed since `1.0.11` (2026-12-28) |
| socialMeter | `v0.1.0` | RELEASES-API, asset `firmware.bin` | **yes — but only since 2026-08-29.** Its releases only ever carried `socialmeter-firmware.bin`, so this generation's OTA **never worked**. `socialmeter-v0.1.3` now also carries `firmware.bin`. |
| socialMeter | `v0.1.1`–`v0.2.10` | MANIFEST | **yes** |
| socialMeter | `v0.2.12` and later (`v0.2.11` was held, never on the fleet manifest) | SIGNED MANIFEST | **yes** |
| sportsMeter | `sportsmeter-v0.1.0`–`v0.1.5` | MANIFEST (no releases-API code in any) | **yes** |
| sportsMeter | `sportsmeter-v0.1.7` and later (`v0.1.6` was held, never on the fleet manifest) | SIGNED MANIFEST | **yes** |

codeMeter's legacy unprefixed tags (`v0.0.2`…`v0.2.0`) are matched by a
"prefixed **or** bare `v…`" rule in that firmware, so they still select the
current `codemeter-v0.3.2`.

## The signed-manifest generation

From the versions below on, a display **refuses an unsigned manifest**. It checks
the signature as soon as it reads the manifest, before it compares versions, so an
unsigned or wrongly signed one is `FAILED: bad signature`, never "up to date". It
then hashes the image as it downloads and refuses a wrong one with
`sha256 mismatch`, before the new slot can boot.

| product | first version that refuses | first one on the fleet manifest | decision record |
|---|---|---|---|
| codeMeter | `0.5.3` | `0.5.4` (2026-12-24) | theClaw ADR 019 |
| socialMeter | `0.2.11` | `0.2.12` (2026-12-19) | socialMeter ADR 011 |
| sportsMeter | `0.1.6` | `0.1.7` (2026-12-24) | sportsMeter ADR 004 |
| priceDisplay | `1.0.8` | `1.0.11` (2026-12-28) | `OTA_NOTES.md` in its repo, theClaw ADR 019 |

**The manifest carries `sha256` + `sig`**, next to `tag`, `version` and `url`:

- `sha256`: 64 hex characters, the digest of the exact payload `url` serves.
- `sig`: 128 hex characters, Ed25519 over
  `<product>-ota-v1\n<version>\n<sha256>`, where `<product>` is `codemeter`,
  `socialmeter`, `sportsmeter` or `pricedisplay`.

What follows from that:

1. **Never hand-edit `version`, `url` or `sha256`** in a signed manifest. Every
   change, a rollback included, needs a new `sig`: see `RESCUE-RUNBOOK.md`.
2. **Older units are unaffected.** They ignore the two extra fields and take the
   first signed release on TLS trust alone; that release brings the check.
3. **A unit trusts only its own product's key**, compiled in. If the key is lost,
   units of this generation can only be updated over USB or the web flasher.
4. **priceDisplay units on `1.0.8`–`1.0.10`** (`1.0.9` was the published release
   for a few days, so a RELEASES-API unit could land on it) showed `bad signature`
   while the fleet manifest was the unsigned `1.0.7`. It has been signed since
   `1.0.11` (2026-12-28), so they accept it and update by themselves.
5. **Universal manifests follow the app they name.** `codemeter-universal.json` is
   signed. Those of the other three name versions from before the check; the
   release that moves one past the versions above must sign it as well.

## Why RELEASES-API devices work

All three products' newest release is **published permanently** and carries an
asset named exactly `firmware.bin` — see `RESCUE-RUNBOOK.md`. The list is
13,382 B against a ~17,900 B chunking threshold, and chunks about 1 sample in
30; a device retries every 6 h, so that is immaterial.

**Proven on hardware, twice, on unmodified stock firmware.**

| flashed | read | result |
|---|---|---|
| socialMeter `v0.1.0` | 9,287 B list, unchunked, 2 releases | found `socialmeter-v0.1.3` via `firmware.bin`, installed, rebooted, then polled the **Pages manifest** |
| codeMeter `v0.3.0` | 11,343 B list, unchunked, 3 releases | found `codemeter-v0.3.2`, downloaded 1,182,496 B via the 302 chain, installed, rebooted, then polled the **Pages manifest** |

Both crossed permanently to the modern scheme, and both **kept their NVS state**
across the update — codeMeter came back `paired` with its API key intact, which
matters because the rescue is an app-slot write, not a full reflash.

`priceDisplay` is the one product not yet exercised this way, because the bench
M5Stack runs the 4 MB layout and priceDisplay needs the 16 MB one — converting
it is a full bootloader + partition + SPIFFS change, not an app write. Its
download routine is byte-identical to the two above (diffed; the only difference
is a comment). **The authentic test is simply plugging in a genuinely old
fielded unit**, which is worth doing when one is to hand.

## A third population: priceDisplay units with NO OTA at all

Found on real hardware 2026-08-29. A fielded priceDisplay was connected and
inspected:

- **No OTA code whatsoever.** Its 1.9 MB app image contains no
  `api.github.com` URL, no `bricekevin.github.io` URL, and no `firmware.bin`
  string. It ran five minutes on Wi-Fi and never attempted a check — current
  firmware checks 8 s after boot.
- **It matches none of `v1.0.3`/`v1.0.4`/`v1.0.5`**, so it predates all three.
  OTA arrived in priceDisplay at **`v1.0.3`** (releases-API); `v1.0.4` moved to
  the manifest.
- **It is on a 4 MB partition table despite a 16 MB chip**: `app0` 1,310,720 B
  at `0x10000`, `spiffs` at `0x290000`. Current releases use the 16 MB layout —
  `app0` 1,966,080 B, `spiffs` at `0xc90000`.

**These units can never update themselves, and no change on our side will fix
that** — there is no code in them to reach us. They are outside the "any
OTA-supporting firmware" guarantee, by construction.

**The fix is a USB reflash with the merged image**, via
`https://bricekevin.github.io/fw/pricedisplay/`. That is not merely convenient,
it is *required*: the layout differs, so an app-only write is not enough — the
merged image rewrites the bootloader, partition table, app and SPIFFS together.
Once flashed, the unit is on `v1.0.5`, has manifest OTA, and is permanently
self-updating.

Config survives: priceDisplay reads `ccticker.cfg` from the **SD card**, not
NVS. The timezone preference in NVS is re-detected on first boot.

### How to recognise one in the field

- **No firmware version shown anywhere**, and holding Button A gives no status
  screen — both arrived later.
- Serial output is at **9600 baud**, not 115200. The sketch calls
  `Serial.begin(9600)` after `M5.begin()` has already opened the UART at 115200,
  so a 115200 capture shows the M5Stack banner and then garbage. That is the
  fastest way to mistake a healthy unit for a broken one.

## Why MANIFEST devices work

Manifests now name a **Pages** payload rather than a release asset, so they no
longer depend on any release being published.

**Proven on hardware** for socialMeter (0.1.2 → 0.1.3, 1,275,968 B from Pages).
codeMeter and priceDisplay were **not** separately flashed, but their download
routine is byte-for-byte the same code — diffed 2026-08-29, the only difference
between socialMeter's and priceDisplay's is one comment — and both pin the same
two roots. Every live manifest and every asset it names was verified to return
200.

Pages is also **simpler** than what it replaced: one hop with `Content-Length`,
versus a 302 chain through `release-assets.githubusercontent.com` that the
firmware follows by hand.

**Sports Meter** was proven on hardware once, on 2026-10-05: a unit flashed
with `0.1.0` over USB installed `0.1.1` from Pages by itself. Not yet exercised
for it: the crash rollback, an interrupted download, a second unit.

## The one dated caveat: the ISRG cross-sign

All three products pin exactly two roots: **USERTrust ECC** (for `github.com`)
and **ISRG Root X1**. Sports Meter pins the same two (its `ota_certs.h` came
from Social Meter), so everything in this section applies to it as well, and
the remediation below is a change to five products, not four. But `bricekevin.github.io` now presents:

```
*.github.io  ->  Let's Encrypt YR1  ->  ISRG Root YR   (expires 2028-09-02)
                                        ISRG Root YR is cross-signed by
                                        ISRG Root X1   (expires 2032-09-02)
```

Fielded devices reach Pages **through that cross-sign**. Verified two ways:
`openssl` validates the live site using *only* the two pinned roots as trust
anchors, and a real device downloaded 1.2 MB from Pages.

**This is fine until 2032-09-02**, but it is a real dependency, and if Let's
Encrypt stops including the cross-signed Root YR in the served chain before
then, fielded devices lose Pages — which is now the *only* path for MANIFEST
devices.

**Remediation, when convenient:** add self-signed **ISRG Root YR** to
`ota_certs.h` in all four products so new firmware does not depend on the
cross-sign. It is additive and low risk, but it is a firmware change to four
products and deserves its own validation pass — a malformed PEM makes
`setCACert` fail and breaks *all* OTA. Do not slip it in at the end of unrelated
work. **Do not remove ISRG Root X1 or USERTrust** when doing it: X1 still anchors
the cross-sign for already-fielded units, and `github.com` still needs USERTrust
for the RESCUE path and the merged-image download.

## How to re-run this audit

`api.github.com` release dates are misleading — read the source at the tag:

```bash
for t in $(git tag | grep '^codemeter-v' | sort -V); do
  src=$(git show "$t:codemeter/ota.ino" 2>/dev/null) || continue
  printf '%-22s %s\n' "$t" \
    "$(printf '%s' "$src" | grep -q 'github.io/fw/ota/' && echo MANIFEST || echo RELEASES-API)"
done
```

Watch for **renamed paths**: codeMeter's sketch was `m5clawd/ota.ino` before
`codemeter-v0.3.0`, and a naive audit silently reports "unknown" for every
release before the rename — which is exactly the set most likely to still be in
the field.

## Universal units: the app picker (theClaw ADR 017)

New units can ship on a 16 MB layout with an app picker in a `factory`
partition. The picker reads `ota/catalog.json` and installs the app the buyer
chooses. This is a **separate line**: no fielded unit has the layout (OTA
cannot change a partition table), and nothing here changes the per-product
manifests or releases above.

- `ota/catalog.json`: `{"v":1,"apps":[{"id","name","desc","icon","color","manifest"}]}`; `icon` is gauge, chart, heart or ball (else the first letter), `color` is `#RRGGBB`.
  `manifest` points at the app's **universal** manifest. List an app only once
  that manifest exists and its payload returns 200.
- `ota/<product>-universal.json`: same shape as a product manifest, `sha256` and
  `sig` included once the app is on the signed generation. Its payload
  is `docs/<product>/universal-firmware-<version>.bin`, built with a 16 MB
  app header. An app installed by the picker polls this manifest, never the
  per-product one: its own OTA writes app1 at 0x690000, past 4 MB.
- Optional `"spiffs"` URL in a universal manifest: a SPIFFS image the picker
  writes before the app (partition 0x470000 bytes).
- Payloads come from Pages; no GitHub release is needed, so this line adds
  nothing to the published-release size budget.

| App | Universal manifest | Since |
| --- | --- | --- |
| codeMeter | `codemeter-universal.json` | 2026-10-23, 0.4.5 |
