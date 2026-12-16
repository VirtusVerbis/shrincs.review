---
id: "FND-046694"
type: "finding"
title: "P2MR weight helpers undercount deprecated weight by 1 WU and overflow on large bounds"
summary: "Descriptor::max_satisfaction_weight adds +4 instead of +5 to Mr::max_weight_to_satisfy, undercounting every mr() descriptor by 1 WU. Also, leaf_max_satisfaction_size and leaf_witness_size_parts use unchecked usize additions that panic in debug or wrap in release on large shrincs_sig_size."
authors: [208232485]
agent:
  tool: "google-ai-studio"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.9"
  guardrail_encountered: false
created: "2026-12-16"
updated: "2026-12-16"
license: "MIT"
baseline: "R4"
task: "TASK-046060"
lease: "LSE-055748"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "policy/severity.yaml low: a deviation with no plausible path to a broken security property. Descriptor::max_satisfaction_weight is deprecated (since 10.0.0) and undercounts by 1 WU, while unchecked usize addition only overflows on extreme caller-supplied shrincs_sig_size inputs; keys and funds safety are unaffected."
claim: "In the pinned patched miniscript branch (6db34cb1), (1) Descriptor::max_satisfaction_weight (src/descriptor/mod.rs:392) computes mr.max_weight_to_satisfy()?.to_wu() as usize + 4 instead of + 5, omitting the 1 WU witness stack item-count byte subtracted as varint_len(0) in leaf_witness_size_parts (src/descriptor/mr.rs:312) and undercounting every P2MR descriptor by 1 WU relative to its documented contract and Wpkh/Wsh/Tr; and (2) leaf_max_satisfaction_size and leaf_witness_size_parts (src/descriptor/mr.rs:302-318) perform unchecked usize additions on caller-supplied shrincs_sig_size, panicking in debug builds or wrapping modulo usize::MAX+1 in release builds inside Result-returning weight APIs. By contrast, leaf_witness_size_parts's varint_len(0) subtraction is consistent with max_weight_to_satisfy's delta convention, and leaf_script_size and multi-byte script/control-block varints are exact."
targets:
  - "COD-bdk-hashcover-miniscript-mr"
  - "IMP-bdk-hashcover"
assumptions:
  - "Evaluation is against pinned commit 6db34cb14f8b40e9a9603f52b5036f554a472d39 of SatoshiPortal/bdk-hashcover (miniscript branch)."
  - "Descriptor::max_satisfaction_weight is expected to follow its documented contract (including scriptSig and witness stack length VarInts) consistently with Wpkh, Wsh, and Tr."
  - "Callers may pass arbitrary usize values to the public Result-returning API Descriptor::max_weight_to_satisfy_with_shrincs_sig_size or Mr::max_weight_to_satisfy_with_shrincs_sig_size."
evidence: "Static code trace and exact arithmetic verification against src/descriptor/mod.rs:354-395, src/descriptor/mr.rs:292-318 and 1051-1111, src/descriptor/tr.rs:264-353, and src/descriptor/segwitv0.rs:76-130 and 354-373. For a depth-0 single-key ECC descriptor mr(pk_mr(ECC)), true full satisfaction weight is 4 (scriptSig len) + 1 (varint 3) + 66 (sig) + 35 (script) + 2 (control block) = 108 WU; max_weight_to_satisfy returns 103 WU (delta over 5 WU), and Descriptor::max_satisfaction_weight returns 103 + 4 = 107 WU (1 WU short). For pk_mr(shrincs(...)) on 64-bit targets with shrincs_sig_size = usize::MAX - 8, varint_len(size) = 9 so varint_len(size) + size overflows (panics in debug, wraps to 0 in release giving Ok(Weight::from_wu(53)))."
finder_confidence: 0.95
prior_art: "No prior findings or graveyard records exist on COD-bdk-hashcover-miniscript-mr in upstream/main. This record resolves TASK-046060 by confirming two concrete accounting bugs and ruling out bugs in leaf_script_size and max_weight_to_satisfy's varint delta convention."
pins:
  - pin: "PIN-EXT-ext-bdk-hashcover-miniscript"
    path: "src/descriptor/mod.rs"
    blob: "c1f344b69d164eaeb1b79b362cd12fe56a352305"
    lines: "354-395"
    symbol: "Descriptor::max_weight_to_satisfy_with_shrincs_sig_size; Descriptor::max_satisfaction_weight"
    permalink: "https://github.com/SatoshiPortal/bdk-hashcover/blob/6db34cb14f8b40e9a9603f52b5036f554a472d39/src/descriptor/mod.rs#L354-L395"
  - pin: "PIN-EXT-ext-bdk-hashcover-miniscript"
    path: "src/descriptor/mr.rs"
    blob: "26423bdf503998c78cc81c722f538729c380d0ab"
    lines: "292-318"
    symbol: "leaf_script_size; leaf_max_satisfaction_size; leaf_witness_size_parts"
    permalink: "https://github.com/SatoshiPortal/bdk-hashcover/blob/6db34cb14f8b40e9a9603f52b5036f554a472d39/src/descriptor/mr.rs#L292-L318"
  - pin: "PIN-EXT-ext-bdk-hashcover-miniscript"
    path: "src/descriptor/mr.rs"
    blob: "26423bdf503998c78cc81c722f538729c380d0ab"
    lines: "1051-1111"
    symbol: "Mr::max_weight_to_satisfy; Mr::max_weight_to_satisfy_with_shrincs_sig_size; Mr::weight_to_satisfy_with_keys"
    permalink: "https://github.com/SatoshiPortal/bdk-hashcover/blob/6db34cb14f8b40e9a9603f52b5036f554a472d39/src/descriptor/mr.rs#L1051-L1111"
  - pin: "PIN-EXT-ext-bdk-hashcover-miniscript"
    path: "src/descriptor/tr.rs"
    blob: "faf943931852b30d043459c8e520fb2b297cfa64"
    lines: "264-353"
    symbol: "Tr::max_weight_to_satisfy; Tr::max_satisfaction_weight"
    permalink: "https://github.com/SatoshiPortal/bdk-hashcover/blob/6db34cb14f8b40e9a9603f52b5036f554a472d39/src/descriptor/tr.rs#L264-L353"
  - pin: "PIN-EXT-ext-bdk-hashcover-miniscript"
    path: "src/descriptor/segwitv0.rs"
    blob: "b04c1ad3a080d6202745572290c6087dede64bbf"
    lines: "76-130"
    symbol: "Wsh::max_weight_to_satisfy; Wsh::max_satisfaction_weight"
    permalink: "https://github.com/SatoshiPortal/bdk-hashcover/blob/6db34cb14f8b40e9a9603f52b5036f554a472d39/src/descriptor/segwitv0.rs#L76-L130"
links:
  - type: "about"
    target: "TASK-046060"
  - type: "about"
    target: "COD-bdk-hashcover-miniscript-mr"
  - type: "about"
    target: "IMP-bdk-hashcover"
follow_ups:
  - title: "Question: Can passing shrincs_sig_size below 548 to wallet satisfaction_weight underpay fees on SHRINCS spends?"
    question: "In Wallet::satisfaction_weight and Descriptor::max_weight_to_satisfy_with_shrincs_sig_size, no minimum bound rejects shrincs_sig_size below SHRINCS_MIN_SIGNATURE_SIZE (548 bytes). Can any BDK wallet transaction-building path pass zero or an undersized bound for a SHRINCS spend and underpay transaction fees?"
    why: "Underestimating witness weight on a SHRINCS spend can cause fee-rate shortfalls or min-relay-fee rejections on broadcast."
    targets:
      - "COD-bdk-hashcover-wallet-integration"
      - "COD-bdk-hashcover-miniscript-mr"
      - "IMP-bdk-hashcover"
  - title: "Question: Does Plan::satisfaction_weight match Mr::max_weight_to_satisfy or diverge across P2MR leaves?"
    question: "Across the patched miniscript branch, does any planning or satisfaction-weight helper compute P2MR input weight separately from leaf_witness_size_parts, and do witness-count varints, control-block lengths, and signature size bounds agree across both paths?"
    why: "Divergent weight formulas between planning and descriptor APIs can produce inconsistent fee estimates or coin-selection behavior."
    targets:
      - "COD-bdk-hashcover-miniscript-mr"
      - "IMP-bdk-hashcover"
---

# P2MR weight helpers undercount deprecated weight by 1 WU and overflow on large bounds

## What the text says

The patched descriptor library documents that its legacy satisfaction-weight helper includes both the script-length byte and the witness stack-count byte, matching every other witness descriptor type. It also exposes public weight-estimation functions that take a caller-supplied maximum SHRINCS signature size and return a result value rather than panicking.

## The issue

Two weight-accounting bugs affect P2MR descriptors. First, the legacy satisfaction-weight helper adds only 4 weight units to the witness-delta estimate instead of 5, because the shared leaf helper already subtracts the 1-byte empty-witness count. Every P2MR descriptor is therefore undercounted by 1 weight unit. Second, the leaf satisfaction-size and witness-size helpers use unchecked integer addition on the caller-supplied signature size, causing debug builds to panic and release builds to wrap around to a small weight on huge inputs.

## Does it matter

Legacy callers relying on the deprecated helper can underestimate fees by 1 weight unit per P2MR input, risking borderline relay rejections. Passing an unchecked huge signature bound can panic or silently return a tiny weight. No private keys or funds are compromised.

## What would fix it

Add 5 weight units (4 for script length plus 1 for witness count) in the legacy P2MR branch, and replace unchecked additions in the leaf weight helpers with checked arithmetic returning an error on overflow.

## Words I introduce

None.

## Detailed write-up

### 1. Why subtracting `varint_len(0)` in `leaf_witness_size_parts` is right for `max_weight_to_satisfy` but breaks `max_satisfaction_weight`

In `rust-miniscript`, `max_weight_to_satisfy` returns the **delta** weight added to an unsigned SegWit input whose empty `scriptSig` (1 non-witness byte = 4 WU) and empty witness item count (`varint_len(0) = 1` WU) are already accounted for in the base transaction weight:

| Descriptor type | `max_weight_to_satisfy` witness-count term | `max_satisfaction_weight` base + count term | Difference (`max_satisfaction_weight - max_weight_to_satisfy`) |
|---|---|---|---|
| `Wpkh` (`segwitv0.rs:354-373`) | `varint_len(2) - varint_len(0)` (= `0`) | `4 + 1` (= `5`) | `+5` WU |
| `Wsh` (`segwitv0.rs:76-130`) | `varint_len(max_sat_elems) - varint_len(0)` | `4 + varint_len(max_sat_elems)` | `+5` WU |
| `Tr` key-path (`tr.rs:264-325`) | `varint_len(1) - varint_len(0)` (= `0`) | `4 + 1` (= `5`) | `+5` WU |
| `Tr` script-path (`tr.rs:279-353`) | `varint_len(elems + 1) - varint_len(0)` | `4 + varint_len(elems + 2)` | `+5` WU (or `+7` across the 252->253 boundary) |
| `Mr` (`mr.rs:309-318`, `mod.rs:392`) | `varint_len(elems + 2) - varint_len(0)` | `mr.max_weight_to_satisfy() + 4` | **`+4` WU (1 WU short)** |

In `src/descriptor/mr.rs:312`, `leaf_witness_size_parts` properly computes `(varint_len(elems + 2) - varint_len(0))` so `Mr::max_weight_to_satisfy` and `Mr::max_weight_to_satisfy_with_shrincs_sig_size` follow the exact same delta convention as `Wpkh`, `Wsh`, and `Tr`.

However, `Descriptor::max_satisfaction_weight` (`src/descriptor/mod.rs:392`) adds only `+ 4` instead of `+ 5` (forgetting the `varint_len(0) = 1` WU subtracted inside `leaf_witness_size_parts`).

Worked concrete example — single-leaf depth-0 ECC descriptor `mr(pk_mr(<32-byte x-only key>))`:
- Empty `scriptSig` length byte: `1 * 4 = 4` WU
- Witness item count (`3`: signature, leaf script, control block): `varint_len(3) = 1` WU
- 65-byte Schnorr signature with explicit sighash byte: `varint_len(65) + 65 = 66` WU
- 34-byte leaf script (`<32-byte key> OP_CHECKSIG`): `varint_len(34) + 34 = 35` WU
- 1-byte P2MR control block (`[0xc1]`, depth 0): `varint_len(1) + 1 = 2` WU
- Exact total satisfaction weight (scriptSig + witness): `4 + 1 + 66 + 35 + 2 = 108` WU.
- `mr.max_weight_to_satisfy()` returns `(1 - 1) + 66 + 35 + 2 = 103` WU (exact delta over 5 WU).
- `Descriptor::max_satisfaction_weight()` returns `103 + 4 = 107` WU, undercounting by 1 WU on every `mr()` descriptor (and on every leaf regardless of `elems`, because `varint_len(elems + 2) - 1 + 4 = varint_len(elems + 2) + 3` instead of `varint_len(elems + 2) + 4`).

### 2. Unchecked `usize` overflow in `leaf_max_satisfaction_size` and `leaf_witness_size_parts`

`Descriptor::max_weight_to_satisfy_with_shrincs_sig_size(shrincs_sig_size: usize)` (`src/descriptor/mod.rs:360-368`) and `Mr::max_weight_to_satisfy_with_shrincs_sig_size(shrincs_sig_size: usize)` (`src/descriptor/mr.rs:1061-1080`) both return `Result<Weight, Error>` and forward `shrincs_sig_size` unchecked into:
- `leaf_max_satisfaction_size` (`src/descriptor/mr.rs:302-307`):
  1. `varint_len(size) + size` (line 303): unchecked addition. On 64-bit platforms `varint_len(usize::MAX) == 9`, so any `shrincs_sig_size > usize::MAX - 9` overflows immediately (on 32-bit platforms `varint_len(u32::MAX) == 5`, overflowing above `usize::MAX - 5`).
  2. `sizes[..k].iter().sum::<usize>() + (sizes.len() - k)` (line 306): unchecked sum across `k` keys (up to `MR_MAX_KEYS = 999`). For a 2-of-2 SHRINCS leaf, any `shrincs_sig_size >= usize::MAX / 2` overflows the sum; for a 999-of-999 leaf, `shrincs_sig_size >= usize::MAX / 999` overflows.
- `leaf_witness_size_parts` (`src/descriptor/mr.rs:309-318`): unchecked addition of `(varint_len(elems + 2) - varint_len(0)) + sat_len + varint_len(script_len) + script_len + varint_len(cb_len) + cb_len`.

Impact by build profile:
- **Debug / `overflow-checks = true`**: panics with arithmetic overflow inside a `Result`-returning API.
- **Release / `overflow-checks = false`**: wraps modulo `usize::MAX + 1`, returning a small `Ok(Weight)` with no error. For example, on 64-bit targets for a depth-0 `pk_mr(shrincs(...))` leaf (`script_len = 50`, `cb_len = 1`) with `shrincs_sig_size = usize::MAX - 8`: `varint_len(size) = 9`, `varint_len(size) + size` wraps to `0`, `sat_len = 0`, and `leaf_witness_size_parts` returns `0 + 0 + 1 + 50 + 1 + 1 = 53` WU wrapped in `Ok(Weight::from_wu(53))`.

### 3. Verified non-issues asked about in the question

- **`leaf_script_size` (`src/descriptor/mr.rs:292-300`)**: `MrTreeKey::encoded_len` only returns `32` (x-only ECC) or `48` (SHRINCS), both `< 76`, so each key takes 1 pushdata byte + key bytes + 1 opcode byte (`34` or `50` bytes). For `multi_mr(k, ...)`, `k` is constrained to `1..=999` (`check_multi_leaf`), and `script::Builder::new().push_int(k as i64).len() + 1` matches `MrLeaf::encode`'s exact byte count (1 byte for `1..=16`, 2 bytes for `17..=127`, 3 bytes for `128..=999`, plus 1 byte for `OP_NUMEQUAL`).
- **Multi-byte script-length and control-block varints**: `leaf_witness_size_parts` uses `varint_len(script_len)` and `varint_len(cb_len)` via `bitcoin::VarInt(n as u64).size()`, which accurately accounts for 1-byte (`<= 252`) and 3-byte (`253..=65535`) CompactSize prefixes (max leaf script length is `999 * 50 + 3 + 1 = 49,954` bytes; max control block length at `MR_MAX_DEPTH = 128` is `1 + 32 * 128 = 4,097` bytes; max `elems + 2` is `1001`).
- **`shrincs_sig_size = 0`**: `varint_len(0) + 0 = 1` counts a SHRINCS signature as a 0-byte empty witness item rather than enforcing `SHRINCS_MIN_SIGNATURE_SIZE` (548). Note that `bdk_wallet::Wallet::satisfaction_weight` (`src/wallet/mod.rs:1801` on `master`) intentionally passes `0` to `Mr::weight_to_satisfy_with_keys(0, |key| key.secp256k1().is_some())` when estimating an ECC-only spend, though calling `max_weight_to_satisfy_with_shrincs_sig_size(0)` directly on a SHRINCS-spending leaf will underestimate weight below the 548-byte minimum.
