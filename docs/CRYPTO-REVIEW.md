# Cryptographic review dossier

This document is written for external reviewers. It states exactly what the
encryption layer claims, where each claim is enforced in code, and which test
proves it. The pre-1.0 format candidate is documented in [SPEC.md](../SPEC.md)
(§5–§6); compatibility freezes only after this review closes.

Scope: `src/core/crypto.ts` (primitives + key block), `src/core/vault.ts`
(blob assembly), and the independent Python reference decoder
(`python/stegoshard/crypto.py`, `format.py`).

## 1. Design summary

- **Content cipher:** AES-256-GCM via WebCrypto (`crypto.subtle`). No
  hand-rolled primitives anywhere.
- **DEK** (data encryption key): random 256-bit AES-GCM key, drawn as raw bytes
  from `randomBytes` and then `subtle.importKey`'d, **not** `subtle.generateKey`.
  That is deliberate: `generateKey` would bypass the single entropy tap described
  in §2, including the optional user-entropy layer. Encrypts the content
  envelope. Never stored in the clear; the keystore holds it wrapped.
- **KEK** (key encryption key): derived from the password with **Argon2id**
  (hash-wasm, audited WASM build of the reference algorithm), 32-byte output,
  16-byte random salt. Production parameters: `t=4, m=256 MiB, p=1`
  (`DEFAULT_ARGON2`), calibrated for a ~1–2 s desktop unlock while remaining
  viable in a browser tab, and several times more costly to brute-force than the
  earlier 64 MiB × t=3 baseline.
- **Key block:** `AES-256-GCM(KEK, rawDEK)` with a random 12-byte IV, plus the
  Argon2id parameters and salt, serialized per SPEC §5.1. The GCM tag makes the
  block self-authenticating: a wrong password cannot unwrap it.
- **Key modes:** `embedded` (key block travels inside the images) and
  `keyfile`/`stego` (`KB_LEN = 0`; the block is delivered out of band).

## 2. Entropy audit

**Claim: every random value is drawn from the platform CSPRNG
(`crypto.getRandomValues`), through exactly one helper.**

- That helper is `randomBytes` (`src/core/crypto.ts`). It calls
  `crypto.getRandomValues`, in 64 KiB windows for requests above that cap, and
  then XORs in the optional user-entropy layer. It is **not** a bare wrapper, and
  that construction is the one hand-composed thing in the project: see §5.2, which
  gives the formula and the statistical testing behind it. The CSPRNG is consulted
  on every draw either way, so the layer can never subtract randomness.
- Consumers: KDF salt (16 B), wrap IV (12 B), content IV (12 B), set id (8 B,
  non-secret), **and the DEK**. `subtle.generateKey` is not used anywhere in the
  core, precisely so that nothing bypasses this tap.
- Enforced by tests (`crypto.hardening.test.ts`, "entropy audit"):
  - a source scan asserts no `Math.random` / `Date.now` in `src/core`;
  - a spy on `crypto.getRandomValues` asserts salt and IV generation actually
    call through to it;
  - uniqueness tests: 2 000 content IVs and 10 000 salts, no repeats;
  - a distribution sanity check on 64 KiB of output.

**IV collision bound (honest statement).** IVs are random 96-bit values, not a
counter. The keystore reuses one DEK across vaults, but the content is **not**
encrypted under the DEK directly: each export derives a fresh per-export content
key `CEK = HKDF-SHA256(DEK, salt = contentSalt, info = "stegoshard/vault/content")`
with a random 16-byte `contentSalt` stored in the blob (SPEC §6, `deriveContentKey`
in `crypto.ts`). So the AES-GCM random-IV collision bound (NIST SP 800-38D: keep
invocations per key ≤ 2³² for a collision probability ≤ 2⁻³²) applies **per
export**: one export is a single content encryption under its own CEK, instead
of accumulating across every export made under the shared DEK. Reviewers should
note the guarantee now rests on per-export key separation, not merely on the
low expected export count.

## 3. Key material lifecycle

- The KEK is imported **non-extractable**; the transient raw KEK bytes are
  zeroized (`fill(0)`) immediately after import (`deriveKEK`).
- The raw DEK exists transiently during wrap/unwrap and is zeroized in both
  paths (`wrapDEK`, `unwrapDEK`). The wrap path zeroizes a **`.slice()` copy** of
  the exported key bytes, never the buffer `exportKey` returns directly: the Web
  Crypto spec says that buffer is a fresh copy, but a runtime that instead aliases
  it to the live `CryptoKey` (observed under Deno) would otherwise see the
  zeroization corrupt the key. Copying keeps the zeroization safe on every runtime.
- **Verified, as of the first mutation run.** `src/core/crypto.zeroize.test.ts`
  asserts each of the wipes above on every pull request, by spying on
  `Uint8Array.prototype.fill`. This section described the behaviour for months
  and nothing checked it: mutation testing showed that deleting the `fill(0)`
  calls outright left the whole suite green. The tests move the claim from
  documented to verified-as-written, which is a smaller thing than it sounds and
  the only one available here: they prove the call happens, not that the memory
  becomes unreachable. The wrap path additionally proves the wipe landed on a
  copy, by using the key afterwards.
- **JavaScript caveat, stated plainly:** `fill(0)` is best-effort. The VM may
  have copied buffers (GC compaction, WASM heap in hash-wasm, `postMessage`
  structured clones), and those copies cannot be scrubbed from JS. True memory
  hygiene is bounded by the platform; the design compensates by keeping key
  material non-extractable inside WebCrypto wherever possible.
- What leaves the process is verified, not assumed: see §6 (isolation scan of
  every produced artifact).

## 4. Failure behavior (negative testing)

**Claim: no wrong input ever "succeeds", crashes the process, or reveals _why_
it failed.**

- A wrong password, a tampered wrapped DEK, a tampered salt/IV, and an empty
  password all surface as the **same typed error** (`WrongPasswordError`,
  constant message), enforced by the "failure indistinguishability" tests.
- **Exhaustive corruption:** every byte of the 92-byte serialized key block is
  flipped (two masks per byte) and must fail to unlock
  (`crypto.hardening.test.ts`). The Python suite mirrors this over the wrapped
  region and over every ciphertext byte of every AES-GCM vector.
- **Truncation ladder:** all 92 proper prefixes of the key block fail to parse.
- **Canonical encoding:** trailing bytes after the wrapped DEK are rejected
  (both implementations): exactly one byte sequence parses to a given block.
- **Untrusted Argon2id parameters** (memory-exhaustion DoS): bounds are
  enforced _at parse time_, before any derivation, by `validateArgon2Params`
  against `ARGON2_LIMITS`: `t ∈ [1,4]`, `m ∈ [8 KiB, 256 MiB]`, `p = 1`.
  All three ceilings now sit exactly at the production values rather than at a
  generous bound. Parallelism used to accept up to 4 purely so the committed v1
  vectors stayed decodable; with no published vaults to stay compatible with,
  that allowance bought nothing and is gone. The floors stay low deliberately: a
  block asking for _less_ work attacks nobody but itself, and the suites derive
  with cheap parameters. A boundary matrix test covers min/max accepted, ±1
  outside rejected, and `NaN`/`∞`/non-integers rejected.
- **Seeded fuzzing** (reproducible): 2 000 random buffers and 150 multi-byte
  mutations of a valid block; a throw is the only accepted outcome.
- Related decoder guards outside the crypto layer: bounded gzip inflation
  (1 MiB cap on the image/PDF path, up to 1 GiB CLI / 256 MiB browser on the
  binary path, where the export size limits double as the decompression-bomb ceiling),
  header `k`/`m`/length validation; see SPEC §3–§4 tests.

## 4b. Segmented binary format (STREAM AEAD)

The binary path (`.ssbn`/`.db`, SPEC §8.1) does **not** use the §6 single-shot
`AES-GCM(envelope)`. To report byte-level progress and run off the UI thread, the
compressed envelope is split into fixed-size chunks (default 1 MiB) and each chunk
is sealed with AES-256-GCM under a **STREAM** nonce discipline (Hoang–Reyhanitabar–
Rogaway–Vizár, as used by `age`). Points a reviewer should check
(`src/core/segmented.ts`, `python/stegoshard/segmented.py`, `segmented.test.ts`):

- **Key**: the per-export CEK is the same `HKDF-SHA256(DEK, contentSalt)` as §6,
  with no new KDF. A fresh `contentSalt` **and** a fresh 7-byte `noncePrefix` are drawn
  per export.
- **Nonce uniqueness** (GCM's one hard requirement): `nonce_i = noncePrefix ‖
u32_be(i) ‖ finalByte`. Within an export the counter makes every nonce distinct;
  across exports the random prefix and per-export CEK mean no `(key, nonce)` reuse
  even under a salt collision.
- **AAD** = the full header prefix (version, salt, nonce prefix, chunk size,
  plaintext length, key block), so no field or chunk can be swapped without
  breaking every tag.
- **Truncation / reordering / splicing**: only the last chunk carries
  `finalByte = 1`; an exact body-length cross-check fixes the chunk count from the
  header, and each chunk authenticates before its plaintext is retained. Tests
  cover flipped bytes, reordered chunks, dropped tails, appended bytes, and a
  tampered `chunkSize`; each MUST be rejected.
- **No partial-plaintext exposure**: the decryptor buffers the whole plaintext and
  only hands it back after the final chunk authenticates.
- **Isolation**: the chunked path lives in its own module and never shares the
  §6 random-IV helper, so the counter-nonce and random-IV disciplines cannot cross.
- **Pre-release note**: this replaces the old single-shot binary blob outright
  (no version dispatch); there are no pre-existing `.ssbn`/`.db` users.

Timing side channels are not unit-testable in this environment; the relevant
surfaces are constant-time by construction (GCM tag check inside
WebCrypto/OpenSSL; Argon2 runtime depends on public parameters, not the
password value).

## 5. Cross-implementation validation (test vectors)

`tests/vectors/crypto-vectors.json` is a **frozen** set of known-answer
vectors generated once from fixed inputs (`scripts/gen-vectors.ts`,
`npm run vectors`). Two independent stacks must reproduce every output
bit-for-bit:

| Suite                             | Stack                                                                      | Role                                  |
| --------------------------------- | -------------------------------------------------------------------------- | ------------------------------------- |
| `src/core/crypto.vectors.test.ts` | hash-wasm + WebCrypto                                                      | pins the shipping stack against drift |
| `python/tests/test_vectors.py`    | argon2-cffi (official phc-winner-argon2 C code) + `cryptography` (OpenSSL) | independent reproduction              |

Vector classes:

- **Argon2id** (8 vectors): ASCII, mixed parameters (including `p=4`), NFC vs
  NFD spellings of the same password (they MUST derive the **same** KEK, the
  password is NFC-normalized before hashing), emoji, an embedded NUL, a 128-char
  password.
- **AES-256-GCM** (5 vectors): empty plaintext, 1 B, one block, a non-block
  multiple, 256 B), all asserting the `ciphertext‖tag` layout both directions.
- **Full key block** (2 vectors): serialized SPEC §5.1 bytes + password →
  exact raw DEK.
- **Full vault blob** (3 vectors): embedded/raw, embedded/compressed, and
  keyfile (`KB_LEN = 0` with an external key block) → exact filename and
  content.

Additionally, both suites check two **authoritative AES-256-GCM vectors** from
the original GCM specification (McGrew–Viega test cases 13/14, also in NIST
CAVP).

Image-level conformance (QR rendering → Python decode) is covered separately
by the generated fixtures (`npm run fixtures`, `python/tests/test_conformance.py`).

### 5.1 Third-party primitive compliance

Frozen vectors prove the two stacks agree with **each other**. That is weaker
evidence than it looks: both were written from one specification by similar means,
so they can share a misreading of it. `tests/compliance/` closes that gap by
testing each stack against vectors neither of them produced, using
[crypto-condor](https://github.com/quarkslab/crypto-condor) (Quarkslab,
Apache-2.0). Run with `npm run test:compliance`; a dedicated CI job runs it on
every pull request.

Four AES-256-GCM targets, two per stack:

| Target        | What it exercises                   | CAVP vectors reached |
| ------------- | ----------------------------------- | -------------------- |
| `ts-platform` | WebCrypto as Node exposes it        | 5,250 of 7,875       |
| `ts-framing`  | our `aeadSeal` / `aeadOpen`         | 375                  |
| `py-platform` | OpenSSL through `cryptography`      | 5,250 (encrypt)      |
| `py-framing`  | the decoder's own `decrypt_content` | 42                   |

The _framing_ targets are small on purpose: `aeadSeal` pins the nonce at 12 bytes
and the tag at 128 bits, and `decrypt_content` additionally hard-codes `aad=None`,
so most of CAVP falls outside what they can express. The counts are asserted, not
estimated, so a filter that silently swallowed the set would fail the build.

The vectors those targets cannot reach are refused by the binding, not wrong:
8-bit IVs (2,625 of CAVP), one very long IV from Wycheproof, and truncated tags on
the Python side, since `cryptography`'s `AESGCM` has no tag-length parameter. Short
GCM nonces are a known weakness that every mainstream binding declines by policy,
and StegoShard pins `IV_LEN = 12` everywhere, so none of these classes is reachable
in the product.

**The load-bearing assertion is that no forged tag was ever accepted.** It is
checked by reading back what each implementation returned for every vector marked
"must be rejected", not by trusting crypto-condor's own `invalid` bucket: that
bucket carries two `# FIXME: overly permissive` branches upstream, and a decryptor
that accepts every forgery still passes through it. The suite additionally asserts
**how many forgeries each target actually authenticated**, because "declined before
authenticating" is not the same result:

| Target        | Forgeries authenticated and rejected (CAVP) |
| ------------- | ------------------------------------------- |
| `ts-platform` | 2,601                                       |
| `ts-framing`  | 191                                         |
| `py-platform` | 378                                         |
| `py-framing`  | 33                                          |

3,919 CAVP vectors are marked invalid, but most never reach the crypto: they are
declined earlier for a short IV, a truncated tag, or an envelope mismatch. A drop
in the numbers above would weaken the test while leaving it green, so they are
asserted rather than reported.

Also covered: **SHA-256** (130 NIST vectors) and **HMAC-SHA256** (225 NIST CAVP +
66 Wycheproof) against `hash-wasm`, which carries the entropy pool's keystream and
the §7.4 header hint.

**Not covered by this tool.** crypto-condor has no module for **Argon2id** or
**HKDF**, and Reed–Solomon, GF(2⁸) and Shamir are outside its scope entirely. Those
keep exactly the coverage described above: agreement between `hash-wasm` and
`argon2-cffi`/OpenSSL on the frozen vectors, and nothing more.

### 5.2 Statistical testing of the entropy tap

`randomBytes` is the one hand-composed construction in the project: when the expert
user-entropy option is installed, `output = getRandomValues() XOR HMAC-SHA256(K,
counter)`. `tests/compliance/test_randomness.py` runs the NIST battery (TestU01,
bundled with crypto-condor) over 8 MiB drawn three ways: with the layer off, with a
high-entropy string, and with a degenerate string (`"aaaa"`). The third is the
documented promise that a worthless string cannot make the output worse.

Calibration: forty consecutive healthy 8 MiB samples gave 38 runs with no failing
sub-test and 2 runs with one, never two, for a mean of 0.05. The tolerance is
therefore **2 failing sub-tests of 29**, not zero: a battery reports p-values, and
demanding a perfect sweep produces a job that fails at random, which gets switched
off. Deliberately weak sources sit an order of magnitude away (a 32-bit LCG fails
18 of 29; forcing the low bit to zero fails 28 of 29).

These are smoke tests for detectable distribution defects. A statistical battery
cannot establish adversarial unpredictability: a counter encrypted under a fixed
key passes every one of them. Nor do they simulate a failed CSPRNG.

> **This says nothing about steganographic detectability.** Passing a statistical
> battery means the byte stream carries no first-order structure. Steganalysis
> compares a carrier against a model of natural images, and a uniformly random
> bit-plane inside a photograph is itself a tell. The deniability boundary in
> [THREAT-MODEL.md](THREAT-MODEL.md) is unchanged, and this suite must never be
> cited as evidence for it.

### 5.3 Steganographic detectability, measured

[THREAT-MODEL.md](THREAT-MODEL.md) claims Deniable Storage "defeats triage and
casual inspection, not targeted steganalysis". `tests/steganalysis/` measures both
halves on four CC0 photographs, with `npm run test:steganalysis` and a CI job on
every pull request.

**Real photographs are mandatory, and this was measured rather than assumed.** The
covers `scripts/gen-fixtures.ts` builds are LCG noise, whose low-bit plane is
already uniformly random, which is what a saturated carrier looks like. StegExpose
scores those fixtures **0.667 before anything is embedded** and 0.977 at 60%: a
constant false positive. Nothing measured on them would mean anything. See
`tests/steganalysis/covers/PROVENANCE.md`.

**Triage (zsteg).** The claimed half. zsteg walks every bit plane, channel order and
bit ordering, reporting text, zlib, file magic and known tool signatures. The test is
differential, because an untouched photograph is not quiet: `zsteg -a` finds 13 to 36
structural items and several hundred text fragments on pristine covers, announcing
"OpenPGP Public Key" among them. The property asserted is that **the carrier presents
the same surface as the cover it came from**: identical structural findings, identical
text-fragment counts, on all four covers. A plaintext control image is scanned first;
if that is not detected the harness is broken and no clean verdict counts.

**Statistics (StegExpose).** The half explicitly not claimed. Fusion of RS analysis,
Sample Pairs, chi-square and Primary Sets, threshold 0.2:

| cover   | clean | **StegoShard** | 5%    | 10%   | 20%   | 40%   |
| ------- | ----- | -------------- | ----- | ----- | ----- | ----- |
| car     | 0.096 | **0.096**      | 0.130 | 0.177 | 0.200 | 0.320 |
| ceiling | 0.031 | **0.031**      | 0.069 | 0.109 | 0.196 | 0.334 |
| church  | 0.042 | **0.042**      | 0.078 | 0.114 | 0.188 | 0.289 |
| square  | 0.034 | **0.034**      | 0.071 | 0.106 | 0.181 | 0.290 |

The carrier scores identically to the untouched cover, to three decimals. Detection
becomes reliable only at 40%; at 20% one cover of four reaches the threshold, and
exactly. The control is therefore 40%.

**What that number does not mean.** StegExpose was validated by its authors on
embedding rates of 2.5% to 25.3%. StegoShard's key block is 736 bits in 2,073,600
low bits, **0.035%**, two orders of magnitude below that band. The result says the
payload is far too small for these detectors to see, which is a fact about payload
size rather than about carrier design. It is not evidence of resistance to
steganalysis, and must not be quoted as such.

Also measured: at 100% embedding the fusion score falls back to 0.25-0.28 with RS
analysis collapsing to 0.000. Saturation degenerates the estimator, so "more payload
scores higher" is untrue past the calibrated band.

### 5.4 The JPEG DCT carrier

Measured separately, nightly, because it needs a different tool and a different
cover set. `tests/steganalysis/test_aletheia_jpeg.py` runs
[Aletheia](https://github.com/daniellerch/aletheia) in a container over five camera
originals (`covers-jpeg/`, CC0). The Wikimedia photographs used for PNG are
double-compressed thumbnails, which JPEG steganalysis handles badly.

Like the zsteg module this is a **differential**, and for the same reason: three of
Aletheia's four JPEG detectors saturate on this set, reporting 0.6 to 1.0 on
_untouched_ photographs with confidence near 0.5. Only the Steghide detector
discriminates.

| cover      | clean (SH) | **carrier (SH)** | outguess control | instrument check            |
| ---------- | ---------- | ---------------- | ---------------- | --------------------------- |
| `lake`     | 0.0        | **0.0**          | 1.0              | valid                       |
| `night`    | 0.0        | **0.0**          | 0.8 (local only) | not enforced, see below     |
| `beach`    | 0.1        | **0.2**          | 0.6              | valid                       |
| `park`     | 0.1        | **0.1**          | 0.2              | control not detected        |
| `mountain` | 0.7        | **0.7**          | n/a              | clean cover already flagged |

Across all four detectors, saturated ones included, the carrier stays on the clean
side of the 0.5 threshold wherever its own cover is on the clean side. It does not
hold still: the payload is a fresh key block each run, so the carrier is a different
image every night, and `beach` has measured 0.1, 0.2 and 0.3 on Steghide against a
clean cover reading 0.1. None of those is a detection, and the column above records
one run rather than a fixed value.

This module asserted the stronger "within 0.1 of its own cover" until 2026-09-15,
when a nightly failed on it with nothing under test changed. The bound was tighter
than the measurement's own noise. What the clean column does establish is that the
instrument is steady: clean covers are the same bytes every night and have scored
identically across every observed run, so the movement is the carrier's, not
Aletheia's.

The `night` control is measured but not counted. Locally outguess accepts that cover;
on GitHub runners it has declined it reproducibly, refusing to fit the message into the
smallest and darkest image of the set. CI therefore requires **two** controls, `lake` and
`beach`, and requires both: tolerating a control that sometimes fails to arrive would let
the instrument check quietly stop running while the suite stayed green.

**What this establishes, precisely.** On the two covers where the detector is
demonstrably awake in CI, StegoShard's JPEG carrier is not detected, while an outguess
carrier in the same cover is flagged at 0.6 to 1.0. Not detected is the claim; scoring
identically to its cover is not, and no longer pretends to be.

**What it does not.** Three detectors of four carry no information here, so the
result rests on one working detector over two enforced covers plus the differential. The
detectors are also _learned_, so a low score may mean undetectable or merely outside
the training distribution. This is not a general claim of resistance to JPEG
steganalysis.

**A targeted measurement of the gallery carrier.** `scripts/stego-bench.ts` runs
the real pipeline over nine phone originals (4000×2256, not in git), embeds 27
gallery slots at the real size and margin, and scores cover and carrier with
first-order and calibration attacks, once per embedding scheme
(`tests/steganalysis/bench/s0-baseline.md` for S0, `s1-stc.md` for S1, SPEC §9.3.1).
The same seed gives both the same payloads and keys, so the two compare pair by pair.

| attack                                        | S0: AUC | S0: above cover | S1: AUC  | S1: above cover |
| --------------------------------------------- | ------- | --------------- | -------- | --------------- |
| Westfeld-Pfitzmann chi-square, global         | 0.50    | 0 of 27         | 0.50     | 0 of 27         |
| F5 calibrated β (Fridrich et al. 2002)        | 0.54    | 22 of 27        | 0.51     | 16 of 27        |
| histogram shape against the calibrated image  | 0.57    | 27 of 27        | 0.56     | 27 of 27        |
| calibrated pair estimator for LSB replacement | 0.68    | 27 of 27        | **0.56** | **25 of 27**    |

S1 flips 2 385 coefficients per photo against S0's 8 422, and the pair estimator's
paired shift falls from 0.019 to 0.002, a tenth of the spread between photos.
It still ranks 25 carriers of 27 above their own cover: the direction of each
change is still set by the parity, which is the structure it measures, and
removing that is the next step, not this one.

The last row is the attack aimed at what the carrier is: the replacement of a
fraction r of the `|v| ≥ 2` LSBs scales every pair difference `h(2i) - h(2i+1)` by
`1 - r`, and the calibrated image estimates the cover's. Its paired shift (0.019)
matches the fraction actually embedded (0.014 to 0.037), and it is a third of the
spread between photos, which is why one photo is weak evidence and a gallery,
pooled, is not. Every change is ±1 and none touches DC or `|v| < 2`; the magnitude
counts move by -2.4 σ at 2 and +3.4 σ at 3 per photo.

**How often this actually runs, and why it matters.** The workflow is scheduled nightly
but skips the sweep when nothing feeding the measurement has changed: the steganalysis
tests, the sample generator, the lockfile, the workflow itself, and the runner image
version. A seven-day bucket in the cache key sets the floor, aligned with GitHub's cache
eviction so the two mechanisms agree rather than one silently overriding the other.

That is a trade, not a free optimisation, and it belongs in the record. The test is not
deterministic: the embedded key block draws a fresh salt, DEK and IV every run, so only
the embedding positions are fixed and each run is an independent draw. Nightly execution
would give roughly thirty samples a month of a measurement resting on one working
detector over two covers; gating brings that to four or five. The table above therefore
describes fewer draws than the schedule suggests. Seeding the payload to make the skip
rigorous was rejected: it would freeze the measurement onto a single draw, and this suite
has already shown the draw matters, since outguess declines `night` on runners while
accepting it locally.

**Licensing.** Any JPEG analysis through Aletheia pulls in the JPEG TOOLBOX (Regents
of the University of California) and the nsF5 / J-UNIWARD reference code (Binghamton
DDE), all research licences limited to educational, research and non-profit use.
They are accepted for CI on the basis that this project is non-profit, and nothing
shipped depends on them. **If that ever changes, the nightly workflow and its image
must be removed.** Worth noting for its own sake: state-of-the-art steganalysis
tooling is almost entirely academic and non-commercially licensed, which is one more
reason this work belongs with an auditor who holds the appropriate licences.

**Not covered by these two tools.** Both read PNG and BMP only; the JPEG DCT carrier
is measured separately in §5.4. The `.db` container is not an image and is out of scope for both. The
independent audit request keeps steganographic detectability as its second item for
exactly these reasons.

### 5.5 The Galois field under Reed-Solomon

`tests/erasure/test_gf256_field.py` compares GF(2^8) in **both stacks**,
exhaustively, against [reedsolo](https://github.com/tomerfiliba-org/reedsolomon)
and against a table-free multiply. On every pull request: 65,536 products, 65,280
quotients, 255 inverses and the exp/log tables, entry by entry, in TypeScript and
in Python. The job takes 41 seconds, measured on its first green run: reedsolo is
pure Python with a universal wheel, so there is nothing to compile and nothing to
download.

**Why it was needed.** Every assertion the repository made about this field was
self-referential: `a * a^-1 == 1`, `gfDiv(gfMul(a, b), b) == a`,
encode-then-decode round-trips. All of them hold in _any_ correctly built
GF(2^8), not only the one SPEC.md §7.1 names. Measured rather than argued:
changing `POLY` from `0x11D` to `0x12D`, which is also primitive with generator
2, left **all 620 tests of the TypeScript suite green** while changing 96% of the
parity bytes on a k=4, m=3 shard set (50% at k=1, m=2; 99.7% at k=10, m=3).

The Python conformance suite does not close it either. Run against fixtures left
over from a previous field it fails four tests, which looks like a catch but is
not one: `python/tests/_fixtures/` is gitignored and regenerated by the
TypeScript encoder on every run, so CI never has a stale fixture. Regenerated the
way CI regenerates them, all 89 of its tests pass under the wrong field. The two
stacks cannot catch each other here, because they were written from one
specification by similar means and can share a misreading of it.
A test named `matches a known AES-poly product` asserted commutativity and cited
a value from the wrong field.

**What the oracle is.** Not reedsolo, in the end. reedsolo is a second
independent implementation whose defaults happen to be this exact field, which is
useful but is only a second opinion; unlike AES-GCM there are no standardised
vectors for GF(2^8), and reedsolo's own tests are round-trips and algebraic
properties. The weight is carried by `gf_mult_noLUT`, a Russian-peasant
carry-less multiply that uses **no tables at all**. Comparing against it compares
our table against the _definition_ of the field. For both to be wrong together,
two unrelated algorithms would have to be wrong in the same way.

**A limit of fixed vectors, stated because it is not obvious.** `POLY` is
observable in products; `GENERATOR` is not. Any of this field's 128 primitive
elements yields identical products, since `log_g(xy) = log_g(x) + log_g(y)`
whatever the base. The generator is therefore pinned by the exp/log table
comparison and by the two table digests in `tests/vectors/crypto-vectors.json`,
nowhere else. This costs nothing in practice: the Cauchy matrix uses only
multiplication, division and inversion, so a different primitive generator would
emit a byte-identical stream.

**What this does not establish.** It does **not** validate Reed-Solomon. StegoShard
uses a systematic Cauchy erasure code inverted by Gauss-Jordan (§7.4 of SPEC.md);
reedsolo is a BCH-view codec with syndromes and Berlekamp-Massey. They are
different codes and no parity byte will ever match. Neither will any other
off-the-shelf library: the assignment `x_i = i, y_j = m + j` differs from
Backblaze, klauspost and ISA-L alike. The Cauchy construction, the matrix
inversion, the MDS property and the choice of `(k, m)` remain validated by
nothing external. They belong with the composition the audit request already
asks about, and are worth naming there explicitly, since the request's numbered
items cover cryptographic orchestration and steganographic detectability and do
not mention erasure coding by name. Nothing here may be described as third-party
validation of Reed-Solomon; only the field is anchored.

**Instrument check.** `tests/erasure/test_field_accounting.py` feeds deliberately
wrong fields through the real helpers and pins how many of the 65,536 products
each one moves: 63,232 for a `0x12D` field, 62,220 for tables built from a
generator of order 51. A final probe passes a correct field and must stay silent,
so the suite cannot pass by rejecting everything.

### 5.6 The Cauchy erasure code

`tests/erasure/test_cauchy_code.py` compares the construction of §7 against
[galois](https://github.com/mhostetter/galois), a linear-algebra library over finite
fields, on every pull request: the Cauchy matrix over all 192 layouts the encoder can
produce, the Gauss-Jordan inverter against `numpy` on 155 submatrices, the MDS property,
and the frozen parity bytes.

**Why no Reed-Solomon library could do this.** StegoShard uses a systematic Cauchy code
with `x_i = i, y_j = m + j` (§7.4). reedsolo is a BCH-view codec with syndromes and
Berlekamp-Massey. Every matrix-based library imposes a different construction: Backblaze,
klauspost and the Rust `reed-solomon-erasure` crate behind the WASM packages all build a
Vandermonde reduced to systematic form, and ISA-L uses a Cauchy with a different x/y
assignment. None of them emits these parity bytes, so none of them can check them.

What works is a tool of a different kind. `galois` imposes no construction; the formula
from §7.4 goes in and an engine that is not ours computes the matrix, the inverse and the
product.

**Why it was needed.** Everything above the field was self-referential. Encoding and
decoding with the same matrix succeeds under _any_ invertible matrix, correct or not.
Measured: switching both stacks to ISA-L's assignment, a perfectly good erasure code,
leaves the 48 tests in `reed-solomon.test.ts`, `erasure.test.ts`, `vault.test.ts` and
`gallery.test.ts` green, and leaves all 93 tests of the Python decoder green once its
fixtures are regenerated the way CI regenerates them.

**Coverage, stated exactly.** The layout set runs k=1 to 190, which is `GALLERY_K_MAX`,
plus the two colour-grid layouts: 192 in all. It stopped at k=40 when this suite was first
written, and the documentation called that "all layouts the encoder produces", which was
false, since Gallery Mode reaches 190. The matrix comparison over the full range costs
0.1 seconds, so the old bound bought nothing and cost an overstated claim.

MDS is enumerated where the subset count allows, 13 of the 192 layouts; the rest are
sampled with a fixed seed, 400 draws up to k=40 and 60 above it, for 26,359 submatrices in
total. A flat 400 everywhere measured at 551 seconds, which does not belong in a
per-pull-request job. Both budgets and the total print on every run.

Read the MDS sweep as a guard rather than a proof. For a Cauchy matrix the property is a
theorem: the determinant is non-zero whenever the two index sets are distinct, which §7.4
guarantees by construction. What a sweep catches is an implementation that stopped building
the matrix the theorem describes, and the matrix comparison is what pins that.

**Cost, measured.** 102 seconds locally and 243 in CI, most of it the MDS sweep. For
reference: 133 seconds when the sweep covered 42 layouts, and 41 before `galois` existed.
The library pulls `numpy`, `numba` and `llvmlite`, roughly 200 MB installed.

**What this does not establish.** It establishes that three things agree: the
specification, the two implementations, and an independent algebra engine. It does not
establish that the formula is a good design choice. Transcribing §7.4 into the reference
is still a human act, and a specification that was wrong in the same way as the code would
pass. What has been removed is the possibility of the two implementations sharing a
transcription error, and of the arithmetic being wrong in a way round-trips hide.

Note also which assertions pin what. The inversion and MDS checks validate _properties_,
and ISA-L's construction satisfies both; only the matrix comparison and the frozen parity
pin this particular construction. Confirmed by the mutation above, where those two tests
stayed green while the comparison failed.

**Instrument check.** `tests/erasure/test_cauchy_accounting.py` runs plausible wrong
constructions through the same comparison and pins the counts: 162 of 162 matrix entries
for ISA-L's assignment, **160 of 162** for a Vandermonde. Two entries coincide there,
which is why this compares whole matrices instead of spot-checking cells. A third probe
uses overlapping index sets and must fail to build at all, since some entry would need the
inverse of zero; that is what the disjointness clause in §7.4 is for. A correct
construction runs last and must pass in silence.

### 5.7 Equal control flow, counted

`src/core/access.trace.test.ts` counts operations rather than checking outcomes.
Argon2 invocations are counted by mocking `hash-wasm` and delegating to the real
implementation; slot attempts through `crypto.subtle.decrypt`, which
`tryOpenSlot` performs once per slot.

Four properties, on every pull request: Argon2 runs exactly once per unlock
whatever the outcome; once regardless of how many candidate KEKs the inputs
produce; every slot is attempted with the same count on success and on failure;
and the count scales with the candidate list and with nothing else, including the
position the live slot was shuffled into.

**Why counting rather than asserting.** The three claims in `crypto.ts` (Argon2
runs exactly once, every slot attempted, no early exit) were carried by comments
and by tests checking the DEK returned or the error type thrown. Adding
`if (found) break;` to `openSlotArray` was **invisible** to the whole suite,
because both of those stay true under an early exit and only the timing changes.
Measured: an exit inside the slot loop leaves all 669 other tests green, and one
after the candidate loop does too.

**What it is not.** `docs/CLAIMS.md` describes this as an equal-control-flow
design rather than a formal side-channel proof, and counting does not change
that. A fixed operation count is necessary for the claim and nowhere near
sufficient: it says nothing about cache behaviour, branch prediction, or what the
operations leak in themselves.

## 6. Keyfile-mode isolation

**Claim: with `keyMode: 'keyfile'`, no fragment of the key block appears in
any produced artifact; in _any_ mode, no raw key material ever does.**

`src/core/vault.isolation.test.ts` rebuilds the exact vault blob from the
actual image payloads (data shards are verbatim slices of it) and scans every
artifact (the blob, each image payload, and their concatenation) for every
8-byte window of each secret (an accidental 8-byte match is a ~2⁻⁶⁴ event per
position):

- keyfile mode: no window of the serialized key block anywhere; `KB_LEN = 0`;
- both modes: no window of the **raw DEK**, the **raw KEK** (recomputed
  independently via Argon2id), or the **password bytes**;
- scanner sanity check: the same scan run against embedded mode _does_ find
  the key block, proving the scan is not vacuous;
- freshness: two exports of identical content share no 8-byte ciphertext
  window (fresh IV each time) and never reuse a set id.

## 6a. Deniable stego key mode

**Claim: without the password, a stego cover image is indistinguishable from a
photo with natural LSB noise; the layer is not a cheap password oracle.**

`src/core/stego.ts` hides the 92-byte key block in the RGB least-significant
bits of a cover photo (SPEC §5.3). Reviewer-relevant properties:

- **Password-keyed positions + whitening, bound to the cover.** `Argon2id(NFC(password),
fixed salt)` produces a seed, which is combined with a **fingerprint of the cover**
  via `HKDF-SHA256(seed, salt = fp, info = "stegoshard/stego/cover")` to key an
  AES-256-CTR stream that both XOR-whitens the payload and chooses the ~736 carrier
  LSBs by unbiased rejection sampling. Carrier bits are uniform and their locations
  are unknown without the password. The fingerprint is taken over exactly the bits
  embedding never touches (RGB with the LSB masked; JPEG coefficient magnitudes with
  bit 0 masked), so it is identical at embed and extract and **nothing extra is
  stored**, yet the whitening pad and carrier layout are now unique per cover. This
  closes a reuse gap: without it, the same password over two same-size covers reused
  one pad and one position set (an XOR-of-plaintexts / carrier-correlation leak across
  images); now every cover is independent. Gallery Mode (§6c) deliberately does **not**
  use this binding: its slots are independent AES-GCM messages (fresh random nonce, no
  whitening), so repeated carrier positions across covers leak nothing and a per-cover
  hash would be cost without benefit.
  **What this does not close, and cannot:** reusing one cover's _content_ under one
  password repeats both pad and layout exactly. The fingerprint is taken over
  embedding-invariant bits so extraction can recompute it with nothing stored, which is
  the same reason embedding cannot change it. The pad cancels, so two payloads written into two
  pristine copies of one photograph under one password produce images differing at
  exactly the carriers where the payloads differ: one payload bit flipped moves one
  image bit, three move three, against 763 for the same cover under a different
  password (`src/core/stego.binding.test.ts`). An observer holding both images learns
  the payloads' Hamming distance and that many positions of the secret layout, more
  with each reuse; not the ordered payload XOR, which still needs the permutation. It is a usage constraint, not a defect to patch: a
  per-embedding nonce would have to be stored, and storing it would give the image the
  header this format exists to avoid. Note that a pre-embedding extraction check does
  **not** detect it, since both copies are clean at that point; only the narrower
  overwrite case is visible that way.

  **What enforces it now.** `src/core/stego-guard.ts` refuses a repeat on every embedding
  path — CLI, extension, web app, MCP server and library — by holding, per realm and in
  memory, a tag per cover key already embedded into: `HKDF-Expand(ckey,
"stegoshard/stego/guard", 16)` over the step-1a key. Keying on the derived key rather
  than on the fingerprint is what makes it correct rather than merely strict: identical tag
  ⟺ identical pad and identical positions, so the same cover under a different password, or
  under different Argon2 parameters, is allowed — as it must be, since those derive
  independent keystreams. Refusal is `StegoCoverReuseError` (`STEGO_COVER_REUSE`),
  overridable per call and never globally.

  Two properties worth checking rather than taking on trust. The tag is retained for the
  realm's lifetime, which sits against this codebase's zeroization habit: it is one-way, 16
  bytes, derived under an info label distinct from every other use of that key, and does
  not permit recomputation of the pad; `ckey` itself is still zeroed. And the guard is
  deliberately **not** durable. A file recording which covers had been used would catch far
  more — the same photo tomorrow, on another machine, from a second pristine copy — and
  would itself be a durable artifact proving stego covers exist, which is the state this
  path refuses to keep. So it catches reuse within one run or one batch, and the constraint
  above remains the operator's to keep.

- **No structure on the wire.** Fixed payload length, no magic/length/header in
  the image. Wrong-password extraction yields random bytes that fail the §5.1
  key-block magic check and is reported identically to "no key here"
  (`extractKeyBlockStego` → `null`), proven in `stego.test.ts` (wrong password,
  untouched cover, and cross-password covers all return null).
- **Two fixed payloads, one path.** The same fixed, self-validating machinery now
  carries either the 92-byte key block (single-region: disk / paper / branded
  `.ssbn`) or the 37-byte **SSKF key-factor envelope** (multi-region: gallery,
  disguised `.db`, SPEC §10.3). The magic **is** whitened in this case (the factor
  is a raw secret, unlike a `.key` file which stays bare bytes), so it never appears
  in the carrier; a wrong password de-whitens to noise that fails the SSKF magic →
  `null`, the same indistinguishability as the key block. The two envelopes differ in
  length and magic, so an extractor tries block then factor and only the one embedded
  returns non-null, so there is no ambiguity, and the 92-byte derivation is byte-identical to
  before (proven by the unchanged `stego`/`stego-jpeg` fixtures still decoding).
- **Argon2-gated, not a fast oracle.** Locating/de-whitening costs one Argon2id
  derivation per guess, the same cost as unwrapping the key block, so the
  stego layer does not cheapen a password search.
- **Tested properties:** exact round-trip (incl. NFC/NFD password forms), only
  LSBs touched, alpha never touched, sparse changes (≤ 736 bits), whitened
  carrier is ~50/50 ones, capacity guard, wrong-length payload rejection.
- **Cross-implementation:** the Python reference decoder
  (`python/stegoshard/stego.py`) extracts the key from a TS-generated stego PNG
  and restores the vault (`python/tests/test_conformance.py::test_stego_key_image_round_trip`),
  proving the derivation matches bit-for-bit. The SSKF factor path is proven the same
  way: TS embeds the factor, Python's `extract_key_factor_from_image` recovers it and
  decodes the vault (`test_gallery_stego_round_trip`, `test_binary_disguised_stego_round_trip`).

**JPEG covers (§5.4).** A PNG in a phone's photo library is itself an anomaly
(and ~3–10× the size of a JPEG), so `src/core/jpeg-coeff.ts` +
`embedKeyBlockStegoJpeg` keep a **baseline JPEG** cover a JPEG: the key rides in
the LSB of the magnitude of AC coefficients with `|coef| ≥ 2`, using the _same_
password-keyed selection and whitening as the PNG path. Two invariants
(`stego.jpeg.test.ts`, `jpeg-coeff.test.ts`): keeping `|coef| ≥ 2` means an LSB
flip never crosses a Huffman size category, so the file size and category
histogram are unchanged and the eligible set is invariant (bit-exact extraction);
and every non-scan segment (EXIF, quant/Huffman tables) is copied verbatim, so
metadata and filename can mimic the original exactly. Non-baseline covers
(progressive/arithmetic JPEG, HEIC) are **rejected, never transcoded**, a
re-quantization would change the weight and reintroduce the anomaly.

One segment is deliberately **not** copied: a C2PA provenance manifest (APP11
JUMBF) is removed from every cover before the coefficients are read (SPEC §9.7).
It carries a signed hash of the image content, so a carrier keeping it would both
fail validation and state the exact byte distance from its original. The removal
is segment-level, so the coefficients, the §5.4 cover fingerprint derived from
them and the cover-reuse tag are all unchanged; the carrier matches the cover
_after_ normalization rather than the file as it left the camera. Applied to every
photo in a set, carriers and decoys alike, because a set where only the carriers
lost their manifests sorts exactly as well as one where only the carriers fail
validation. What it does **not** do is documented in
[THREAT-MODEL.md](THREAT-MODEL.md#deniability-is-conditional-on-the-original-being-gone):
it removes the embedded copy of the original's fingerprint, not the original.

**In-place embedding (no encoder fingerprint).** The embedder does not
re-serialize the scan; it toggles the minimal set of magnitude-LSB bits directly
in the file's _own_ entropy stream (`applyScanToggles`, gated to the common
`restartInterval === 0` case; restart-marker files fall back to a full re-encode).
So the output carries the **camera's own Huffman coding** with only the changed
coefficients' bits flipped, with no foreign-encoder signature to fingerprint. Measured
on a real 12 MP Pixel 4:2:0 JPEG: exactly **371 coefficients / 371 unstuffed bytes
changed** (the ~736-bit minimum), identical length, identical pixels to 3 decimal
places, byte-identical header. (JPEG byte-stuffing can realign downstream bytes in
the _stuffed_ stream, so a raw byte-diff against the original is larger than 371.
This is immaterial: it exposes no encoder tell, and an adversary holding the exact
original detects any change regardless.) The Python reference decoder ships an
independent pure-Python baseline reader (`jpeg_coeff.py`) and restores a
TS-embedded JPEG key end-to-end (`test_stego_jpeg_key_image_round_trip`).

**Honest limits (stated in the module and docs):** the PNG (spatial-LSB) carrier
survives only lossless storage. Both carriers resist the **cheap heuristics** a
camera-roll triage uses (wrong format, wrong size, visual diff, first-order
histogram), but neither is indistinguishable to **dedicated statistical
steganalysis** (within-category chi-square, calibration, ML detectors), which JPEG
coefficient-LSB (JSteg-style) is in fact known to be detectable by. The gallery
carrier now uses Syndrome-Trellis Codes (SPEC §9.3.1), in integer arithmetic with a
generated submatrix and frozen cross-implementation vectors, which answers the
determinism objection this paragraph used to raise, and its writer prices each
flip with UERD rather than J-UNIWARD, for the float-free reason given here. The
JPEG key photo uses the same code and costs (S1-key, SPEC §5.4.1): about 123
changes for a key block where one bit per carrier made 368. Fewer, better-placed
changes lower the signal; they do not remove it, and neither carrier has been run
against the adaptive, selection-channel-aware detectors aimed at this kind of
embed.
An adversary holding the _original_ cover can diff it against the carrier.
Deniability is a hiding property layered on top of the password-wrapped key
block: defense-in-depth, not the vault's confidentiality boundary (that remains
the §5.1 key block).

## 6b. Disguised binary container (SPEC §8)

**Claim: the disguised binary variant is a structurally valid SQLite database
with no unreferenced bytes. It survives type triage, a `sqlite3` open, AND a
size-vs-page-count structural check, leaving only a content-level tell.**

The binary output (SPEC §8) wraps the vault blob (§6) in a single file. The blob
is already an authenticated AES-256-GCM ciphertext, so neither variant changes
the confidentiality boundary; the container is packaging. The **disguised**
variant (`src/core/sqlite-container.ts`, mirrored in
`python/stegoshard/sqlite_container.py`) is a **complete SQLite 3 database** with
4096-byte pages and a `cache(k TEXT, v BLOB)` table. The vault blob is split into
~64 KiB chunks stored as rows keyed `page_cache_NNNN` (reassembled by
concatenation), plus a couple of small decoy rows, under an **interior b-tree
root** (one row per leaf page, each with its own **overflow-page chain**). The
header's page-count (28) matches the real page count and its change-counter (24)
equals version-valid-for (92), and, the key improvement over the earlier
append-after-the-DB layout, **`file size == page_count × page_size`, with no
bytes past the database's logical end**. So `sqlite3 cache.db "SELECT * FROM
cache"` opens and reads the rows, `PRAGMA integrity_check` returns `ok`, and the
classic forensic tell (a file longer than its page count, or a high-entropy tail
no page references) is **gone**.

**Honest limit (stated in the module and docs):** the row values are still
high-entropy ciphertext. Splitting the vault across several ordinary-sized rows
softens the "one giant opaque BLOB" tell, but an examiner who inspects _values_
(not just structure) can still observe that a `cache` full of incompressible
random bytes is unusual. This is a **content-level** observation, not a structural
one: the file is a bona-fide database. So the bar is raised from "casual open" to
"content analysis of the row values"; it is still not a claim of
indistinguishability from a genuine application database to a determined forensic
adversary. The **branded**
variant makes no attempt to hide (it is self-labelling by design). Both are
defense-in-depth on top of the password-wrapped key block, exactly like the stego
carriers (§6a).

## 6c. Gallery Mode (deniable multi-image distribution, SPEC §9)

**Claim: a secret can be fragmented across many ordinary photos so that the set
survives partial loss and each photo stays deniable, decoded blindly by
trial-authentication.**

Gallery Mode encrypts the secret into the standard vault blob (§6), Reed-Solomon-
splits it into K data + M parity shards, and hides each shard in a distinct cover
photo (PNG spatial LSB or baseline-JPEG DCT, reusing the §6a carriers and the
`|coef| ≥ 2` size-invariance). Extra photos carry uniform random bytes as decoys.
Three design points carry the security:

1. **Per-fragment AEAD is what makes blind winnowing sound.** Each fragment is
   its _own_ AES-256-GCM message, `nonce ‖ GCM(header ‖ shard ‖ pad)`, so on
   restore every photo can be trial-opened independently. A failed tag (decoy,
   recompressed/destroyed carrier, foreign image, or wrong password) is dropped
   silently; survivors ≥ K reconstruct. (The user's original "encrypt once, then
   decrypt each ciphertext shard" is not realizable, since an RS shard is not an
   independent ciphertext, and this per-fragment sealing is the correct reading.)

2. **A fresh random 12-byte nonce is stored in each slot, never derived from the
   shard index.** The gallery AEAD key is password-only (it must be, so decode is
   blind), so an index-derived nonce would reuse a `(key, nonce)` pair across any
   two galleries sharing a password, catastrophic for GCM. The in-slot random
   nonce removes that dependency entirely.

3. **Key separation by HKDF.** One `Argon2id(password, GALLERY_SALT)` seed is
   HKDF-SHA256-split (domain-separated `info` labels) into a position-selection
   key and the AEAD key, so the two jobs never share key bytes. `GALLERY_SALT`
   ("StegoShard-gllry") is distinct from the §6a stego salt, so gallery carriers
   never collide with the key-block stego. The gallery Argon2 cost is the format-defined
   default and is not stored (like §6a); the WebCrypto/TS and Python
   implementations agree bit-for-bit, proven by the `gallery-png` / `gallery-jpeg`
   conformance fixtures (TS encodes, Python `decode_gallery` restores).

4. **Duress (Mode A) is excluded from gallery, by design (SPEC §10.9.1).** The
   password-only winnowing key is what makes presence-hiding work: wrong
   password ⇒ zero survivors ⇒ indistinguishable from "no gallery here." Duress
   needs two independent credentials winnowing the same fragments, which is only
   possible with a credential-independent winnowing key; that would place a
   fixed-location wrapped-key header in the photos and make gallery presence
   _provable_ without any password, surrendering the carrier's defining
   property. Duress is therefore hosted on the `.db` path (no winnowing layer),
   and the writer refuses a gallery duress request outright (`errDuressGallery`).

**Honest limit (amplified vs. §6a):** Gallery Mode modifies **every** selected
photo, so an adversary who holds the untouched originals can diff each one, a
stronger exposure than single-image stego, where only one cover is touched. As
with all stego here, the deniability is against an adversary _without_ the
originals; it is not a claim of indistinguishability to a forensic adversary who
has them.

## 7. Known limitations and deliberate choices

1. **Passwords are NFC-normalized before hashing.** `café` typed precomposed
   (NFC) and decomposed (NFD) are the _same_ password, so a vault created on one
   platform unlocks on another that composes text differently. Locked in by
   cross-implementation vectors (both stacks call `.normalize('NFC')` /
   `unicodedata.normalize("NFC", …)`). Trade-off: the behavior is tied to the
   host's Unicode normalization tables; these are stable for NFC across Unicode
   versions for assigned characters, so drift is not a practical concern.
   Normalization is _only_ NFC; it is not case-folding or whitespace trimming,
   so those variations still fail (proven in the hardening suite).
2. **Empty passwords cannot exist.** hash-wasm rejects an empty Argon2id
   password, so no key block can ever be created with one; on the unlock path
   an empty password is normalized to the uniform `WrongPasswordError`.
3. **Every AEAD site is now AAD-bound; rollback remains out of reach.** This
   used to read "no AAD / no binding between key block and content ciphertext",
   and the binding half of that is fixed: the §6 blob, the §10.6 region blocks,
   the §10.1 slot array and the §9.2 gallery fragments all carry an AAD, joining
   the segmented path that already did (SPEC §11.1 lists every label).

   Be precise about what that bought. Most mix-and-match splices already failed
   before, because substituting a key block, a salt or a region index also
   changes the derived content key; the AAD makes those refusals _authenticated_
   rather than incidental. Running the suite with every AAD builder stubbed out
   leaves exactly three tests failing, and they are the honest evidence: a
   **key-mode downgrade** (lifting the key block out of an embedded blob and
   setting `KB_LEN = 0`, which would otherwise decrypt cleanly and turn a
   self-contained vault into one whose `.key` the attacker supplies), a slot
   array **transplanted between container kinds**, and a slot array **moved under
   a different vault salt**. See `src/core/vault.binding.test.ts` and
   `src/core/slots.test.ts`.

   One binding is deliberately absent: in keyfile/stego mode the external key
   block is _not_ bound, because a password change re-wraps the same DEK into
   different bytes and binding it would make every earlier export silently
   undecodable. That trade is pinned by a test that must keep passing.

   **Rollback is still not addressed by the format, and cannot be.** An AEAD tag
   authenticates a message, never the absence of a newer message, so nothing
   inside a container distinguishes it from an older but entirely legitimate
   export of the same vault. An attacker with write access can still destroy or
   replace a vault wholesale. What exists now is an opt-in, off-by-default
   detector built on state the container does not carry (SPEC §4.1 plus a number
   the user keeps); §7.7 says what it is worth.

4. **The 4-byte truncated SHA-256 in the image header is an integrity _hint_**
   for fast triage of reconstruction errors. The security boundary is the GCM
   tag, never this hash.
5. **Zeroization is best-effort** in a garbage-collected runtime (§3).
6. **DEK reuse across vaults** is decoupled from the IV bound by the per-export
   content key (§2): the shared DEK never encrypts content directly, so each
   export gets an independent AES-GCM key and the collision bound is per-export.
7. **Rollback detection relocates trust; it does not create it.** `--export-number`
   writes a user-supplied counter and a fresh per-export tag into the encrypted
   envelope (SPEC §4.1), and both save and restore print `tag 3f8a1c02 · export
#4`. It catches a _silent_ replacement — a botched sync, a stale stick, an
   adversary with write access to the vault — by making the number legible to the
   person who chose it. Trust moves from the vault file to the user's own memory,
   and the threat models where those differ are real but narrower than the feature
   invites a reader to assume.

   It catches nothing against an adversary who can rewrite the artifact, since the
   number is rewritten with it, and the tool compares nothing on the user's behalf:
   there is no state anywhere to compare against.

   That is a deliberate retreat from an earlier design, and the retreat is the
   part worth reviewing. A local registry of vault identifiers and access times
   would let the machine do the comparing, and would catch a rollback the user had
   forgotten about — which nothing here replaces. It was removed before shipping
   because against the coercive adversary that file was the most damaging artifact
   the tool could produce: not where a vault is or what is in it, but **how many
   exist and when they were touched**, which is what deniability rests on denying.
   What remains is refused outright on every deniable destination
   (`EXPORT_NUMBER_NOT_DENIABLE`), because a number is itself a link between
   artifacts once the vault is open.

## 8. How to reproduce

```bash
npm test                                  # TS suites incl. vectors/hardening/isolation
npm run vectors                           # regenerate the frozen vectors (deliberate act)
npm run fixtures -- python/tests/_fixtures
pip install --require-hashes -r python/requirements-dev.lock
pytest python -q                          # Python conformance + cross-impl vectors
```

## 9. Post-quantum readiness

**Claim: StegoShard contains no public-key cryptography vulnerable to Shor's
algorithm, its symmetric primitives use 256-bit keys and retain substantial margins
against known quantum attacks, and none of that can change silently.**

Worded as three specific statements rather than as "no quantum-vulnerable
cryptography", which is the shorter sentence and the wrong one. For a
password-based system the practical ceiling is the entropy of the password, not the
key length, and a blanket claim invites the reader to forget that. The parameters in
§1 exist because a 256-bit key does not help against a password someone can guess.

The scheme is **entirely symmetric**: `Argon2id` (KDF) → `AES-256-GCM` (AEAD) →
`HKDF-SHA256` (subkey separation), with `AES-256-CTR` as a keystream PRF in the stego
layer (§6a). There is **no asymmetric cryptography anywhere**: no RSA, no
Diffie-Hellman, no elliptic curves (ECDH/ECDSA/Ed25519), so **Shor's algorithm has
nothing to break**. Public builds contain no network integration or asymmetric
cryptographic protocol. The asymmetric cryptography that does exist sits in how the
software is delivered, not in the vault format; the delivery paragraph below says where.

Against **Grover's algorithm**, the symmetric primitives keep an adequate margin:
AES-256 retains ~128-bit effective key strength and SHA-256 ~128-bit collision
resistance post-quantum, both above the 112-bit floor NIST accepts for long-term use.
No migration to PQC (ML-KEM / ML-DSA) is required, because there is no key-establishment
or signature step to migrate.

**Delivery is where asymmetric cryptography remains, and it is not ours.** Two paths
carry StegoShard to a user, and both rest on RSA or elliptic curves today. The web app
(GitHub Pages) and every download (source, release binaries) arrive over **HTTPS**,
whose TLS key exchange and server certificates are classical. Release archives carry a
**build-provenance attestation** (Sigstore, ECDSA), and store-distributed extensions are
signed by the store. A quantum adversary who can break those can serve a tampered copy
of StegoShard. The threat differs from the one against vaults in two ways. It is
**active and real-time**: the attacker has to substitute code at the moment it is
fetched, because no secret travels over these channels (the app runs locally, and a
vault is never uploaded), so recording traffic today and decrypting it later yields
nothing. And it is **remediated by the platforms, not by the format**: post-quantum TLS
key exchange is already rolling out in browsers and CDNs, and Sigstore and the stores
will have to migrate their signatures. None of it requires a format change, and a
vault written today stays readable by a StegoShard obtained over a post-quantum channel
tomorrow. A user who wants to remove the delivery path from their trust is better off
building from a verified clone, or running a copy they already hold offline.

**Continuous verification.** The CI `crypto-scan` job (`.github/workflows/ci.yml`) runs
the QRAMM scanners on every push/PR and **fails on any new HIGH/CRITICAL algorithm**
(`.cryptoscan.yaml`, `failOn: high`), the guard that stops a future contributor from
quietly adding MD5, RC4, RSA, DES, etc. A Cryptographic Bill of Materials (CBOM,
CycloneDX) is emitted as a build artifact.

Reproduce locally (scanners are Go, `go 1.21+`):

```bash
go install github.com/csnp/cryptoscan/cmd/cryptoscan@v1.3.0
go install github.com/csnp/qramm-cryptodeps/cmd/cryptodeps@v1.2.2
cryptoscan scan .                 # source gate; auto-detects .cryptoscan.yaml
cryptodeps analyze .              # dependency view (capability-based, informational)
```

**Reading the results honestly.** These are keyword/dependency scanners, so a raw run
reports expected noise that `.cryptoscan.yaml` documents and suppresses:

- **"ECC" (flagged VULNERABLE) is a false positive**: it matches the QR _Error
  Correction Code_ level (`ecc: 'L'|'M'|'Q'|'H'`), not elliptic-curve crypto.
- **"PBKDF-001 / low iterations" is a false positive**: it matches the Argon2id
  _time-cost_ (`t=3`, plus deliberate `0/1/16/17` boundary values in the hardening
  tests), not a weak PBKDF2 iteration count.
- **cryptodeps flags `hash-wasm` (MD5/SHA-1) and `cryptography` (RSA/ECC)** by library
  _capability_: those algorithms exist in the libraries but StegoShard calls only
  Argon2id (hash-wasm) and AES-256-GCM (pyca `cryptography`). npm/pypi reachability
  analysis is not available (it is Go-only in the tool), hence the over-report.

The intentional design choices these tools also surface (the fixed stego/gallery
salts (§6a, §6c) and the 4-byte truncated SHA-256 header hint (§7.4)) are covered in
their own sections above.
