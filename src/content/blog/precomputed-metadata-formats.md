---
title: "Precomputed Music-Theory Metadata: Packed Formats for Fast, Reliable Harmony"
description: "Learn how to precompute music theory offline to make realtime harmony generation fast and repeatable."
date: "2026-02-26"
readTime: "12 min read"
tags: ["machine-learning","music-theory","harmony","data-structures"]
---

*Published: February 26, 2026 · 12 min read*

Audio software often wants sophisticated harmonic intelligence — Roman numerals, chord spelling, chord reduction, and voice-leading — yet it must remain fast, deterministic, and easy to validate. A practical way to achieve that is **precomputation**: compute music-theory facts offline using a trusted theory engine, then ship compact lookup tables that runtime code can load quickly and rely on.

This post explains a set of **packed JSON formats** designed for that approach: how they’re used, why they beat hard-coded rules, and the trade-offs involved.

---

## The core idea: compute once, look up forever

Instead of implementing a Roman-numeral parser, chord-spelling rules, and reduction heuristics directly in production code, you:

- compute authoritative results offline
- pack them into compact JSON structures
- load them once at startup
- do fast lookups during UI rendering and playback

At runtime, your logic becomes “apply metadata” rather than “derive theory.”

---

## How it’s used (conceptual data flow)

A typical flow looks like this:

```text
offline generator (music theory engine)
  -> packed JSON assets
     -> embedded or shipped with the plugin
        -> bytes handed across the shell/domain boundary
           -> parsed once into in-memory stores (domain library)
              -> O(1)-ish lookups during:
                 - UI chord spelling (shell asks domain / façades)
                 - chord-tone selection / reduction
                 - NCT and logit bias
                 - voice-leading scoring (tendency tones)
                 - MIDI marker text (if applicable)
```

This keeps runtime code lean and predictable, and pushes complex theory to the offline toolchain where it can be tested thoroughly.

In LucidHarmony’s hybrid architecture, the **plugin shell** (JUCE) still resolves embedded assets to bytes; the **domain library** (Rust) owns parsing and query APIs. Format on disk does not change when the consumer language does—only the loader does.

---

## Shared design choices

The document is built so a startup parse stays cheap:

- **Versioning** — `v` is a small integer. The file the plugin loads is version 4.
- **String interning** — tokens live once in `t`. Key names and display strings live once under `symbols` (`k`, `s`, `l`) and are referenced by index.
- **Array-packed records** — a chord-tone row is `[ti, rr, rb, pm, inversion, scale_degree]`, not a repeated object.
- **Bitmasks** — pitch-class sets are a 12-bit integer.

These choices reduce asset size and parsing overhead without requiring a custom binary format.

---

## One document, not four files

The plugin ships a single packed file, `roman_metadata_unified.json` (`v` 4). The Rust loader in `roman_metadata.rs` is the contract. Chord tones, reduction hints, tendency tones, and spelled symbols are sections of that document. They are not separate version-1 files.

Lookups use the Roman token string, then `token_aliases` when a token has an alias. Shipped model tokens are figures such as `V6` and `V65`. There is no duration suffix to strip.

```json
{
  "v": 4,
  "t": ["I", "V7", "V65", "i"],
  "token_aliases": {},
  "key_aliases": {},
  "M": { "core": [], "reduce": [], "tendencies": [] },
  "m": { "core": [], "reduce": [], "tendencies": [] },
  "symbols": { "k": [], "s": [], "l": [], "R": [] }
}
```

`t` is the token list. `M` is major. `m` is minor.

### Chord tones (`core`)

Each row is six numbers:

`[ti, rr, rb, pm, inversion, scale_degree]`

- `ti`: index into `t`
- `rr`: relative root pitch class `0..11`
- `rb`: relative bass pitch class `0..11`
- `pm`: 12-bit pitch-class mask (bit `b` means relative pitch class `b` is present)
- `inversion`: inversion index
- `scale_degree`: scale degree used by the voicer

The mask is order-free and small. Root and bass membership, subset checks, and unions are integer tests.

### Reduction hints (`reduce`)

Many Roman chords have more than four pitch classes. A row tells the voicer what to keep:

`[ti, guide_mask, essential_mask, omit_mask, priority]`

`priority` is relative pitch classes, highest first. The voicer keeps the bass from `core`, prefers essential and guide tones, fills by `priority`, and avoids the omit mask when it can.

### Tendency tones (`tendencies`)

`[ti, fromRel, toRel, strength, ...]`

After the token index, values come in triples: from pitch class, to pitch class, strength `1..255`. `fromRel` may be a suspension or approach tone, so it does not have to be in that token’s chord-tone mask.

### Symbols (`symbols`)

Display names live beside the mode tables:

- `k`: key names
- `s`: short symbol strings
- `l`: long symbol strings
- `R`: records `[mode, key_index, token_index, symbol_index]`

`mode` is `0` for major and `1` for minor. A symbol record may point at a token that is borrowed from the other mode. That is normal chromatic use, not a broken table.

The same mode objects also carry `function`, `intervals`, `classifiers`, and `fast_indices` (tokens grouped by function, and by 7th, 9th, and augmented-sixth families). Those indexes are what Richness and the extension toggles consult.

---

## Benefits of precomputation (and not hard-coding)

- **Correctness**
  - You can rely on an established theory engine for spelling and chord interpretation.
- **Determinism**
  - Lookups remove runtime ambiguity and edge-case parsing behavior.
- **Performance**
  - Parsing once at startup is far cheaper than repeated runtime inference.
- **Maintainability**
  - Musical changes become data regeneration, not invasive code edits.
- **Testability**
  - Data is easy to validate: bounds, uniqueness, cross-section invariants, and golden fixtures.

---

## Trade-offs and costs

- **More build-time complexity**
  - You need a generator and validation tests.
- **Schema evolution**
  - Once shipped, you must treat formats as APIs:
    - versioning
    - backward compatibility (or migration)
- **Debugging shifts**
  - Many failures become “data issues” (missing records, unexpected tokens), not “logic bugs.”

---

## Space-saving considerations (why not just use “normal JSON”?)

A naive JSON format might repeat huge amounts of text:

```json
{ "token": "V65", "key": "C", "symbol": "G7/B" }
```

Packed formats avoid that overhead via:

- interning (`t`, `k`, `s`)
- bitmasks for pitch-class sets
- array-packed records

Could a binary format be smaller? Yes. But packed JSON has two major advantages:

- it’s still inspectable
- it’s easy to validate with standard tooling

That’s often the right trade during active development.

---

## Self-consistency: what to validate

The most useful invariants are the ones runtime relies on:

- `v` is supported
- required top-level keys exist and have correct types
- indexes are in range (`ti`, key index, symbol index)
- `t` is unique and non-empty
- symbol records are unique per `(mode, key, token)`
- pitch-class masks are within `0..(2^12 - 1)`
- `core` rows have six fields and `reduce` rows have five

It’s also important to treat musical nuance carefully:

- a symbol record’s mode does not mean that token’s chord tones were stored only under that mode
- a tendency tone’s `fromRel` may be a suspension or approach tone rather than a chord tone

Validation should enforce real runtime requirements without banning musically valid data.

---

## Ease of parsing vs. time/space

There’s a spectrum:

- verbose JSON objects (easiest to inspect, largest)
- packed JSON (still inspectable, much smaller)
- custom binary (smallest and fastest, hardest to debug)

Packed JSON is often a strong middle ground: you pay a one-time startup parse and get fast, deterministic lookups thereafter.

## Related reading

- [Modeling Harmonies](/blog/modeling-harmonies)
- [The LucidHarmony Tech Stack](/blog/technology-stack)
- [Shipping Continuously: Moving a JUCE Plugin's Brain to Rust](/blog/blog-hybrid-rust-migration)
- [C++ vs Rust: Domain Brains and Framework Bodies](/blog/cpp-vs-rust-domain-and-shell)

**Updated**
- 2026-07-12 — Noted that packed tables are now loaded and queried primarily from the Rust domain layer (C++ façades at the edge).
- 2026-07-12 — Confirmed format design principles unchanged; runtime ownership moved with the hybrid migration.
- 2026-07-12 — Linked C++ vs Rust domain/shell comparison.
