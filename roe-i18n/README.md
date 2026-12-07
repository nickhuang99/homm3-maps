<!-- doc-class: normative -->

# roe-i18n — RoE (0x0E) H3M text translation write-back

**What this is.** A reproducible pipeline that translates the text fields of Heroes
of Might and Magic III **RoE** (`0x0E`) maps into English and writes them back, for
the 2,602 RoE maps in the local GOG install. No object structure is parsed: a text
field is located by one physical criterion only — a `uint32` little-endian length
prefix immediately before the bytes whose value equals that byte count — and the
prefix is recomputed whenever a replacement changes the length.

**Why not the parser route.** The `h3mtxt` fork cannot read RoE at all: with the
format gate opened, **40/40** sampled RoE maps still fail (`Failed to read an array
of bytes.`), because RoE differs from AB/SoD in hero experience, spells, primary
skills and town alignment, and the reader takes the SoD branch (`readObject.cpp`
`:186 :220 :240 :472`). Evidence: `01a24cfa`'s `roe-probe-EVIDENCE.md`. So the
pipeline deliberately never re-serialises a map; it moves text bytes and nothing
else.

## The two gates — neither is allowed to stand in for the other

| gate | what it measures | how |
|---|---|---|
| **structure** | the map still parses to the same object graph | `h3m2json` reads original and written map; normalized skeleton (every string folded to `'<S>'`) must be **equal** |
| **content** | no text was damaged | the expected payload is **recomputed from the original in memory** and must equal the written bytes; then every located segment the mapping did **not** touch must be **byte-identical** at its shifted offset, and every touched one must be **ASCII** |

The structure gate folds strings to `'<S>'`, so it is **blind to text damage** — the
corpus-wide delivery of 2026-12-07 shipped 2,222 maps "PASS" over text that had been
double-encoded, because only the structure gate ran. Both gates are separate for
that reason, and the content gate is the one that can fail on a byte.

## Pipeline (four steps, each a file here)

```bash
cd roe-i18n
ART=/home/nick/h3m-roe-artifacts                     # any writable dir OUTSIDE the corpus

# 0. the authoritative RoE list — rebuilt from the directory, not from a saved table
python3 manifest.py           --out $ART/roe-manifest.json

# 1. extract: unique foreign segments, keyed by RAW BYTES (never by decoded text)
python3 extract.py            --out $ART/todo.json --stats $ART/extract-stats.json

# 2. translate: resumable + parallel; ASCII-only output, so the writeback never
#    has to guess a codepage and "translated" is testable
python3 translate.py          --todo $ART/todo.json --cache $ART/english-cache.json

# 3. write back, gate every map, stage the results OUTSIDE the corpus
python3 writeback.py          --cache $ART/english-cache.json \
                              --manifest $ART/roe-manifest.json --out-dir $ART/out

# 4. re-verify every staged map against the ORIGINAL corpus file, from disk
python3 verify_all.py         --cache $ART/english-cache.json \
                              --manifest $ART/roe-manifest.json --stage $ART/out

# 5. install (the ONE step that writes the corpus) — backup + digest index + --restore
python3 install.py            --manifest $ART/roe-manifest.json --stage $ART/out \
                              --backup ~/h3m-roe-backup --index ~/h3m-roe-backup/INDEX.json
```

`install.py --restore` puts every original back and verifies its digest, so the state
before the install is one command away. The backup root lives OUTSIDE the game tree
and holds the true original bytes; the game's own files are replaced in place.

Two more files exist because the two gates caught two more false-positive families:

```bash
# find the replacement that changes a map's OBJECT GRAPH (the structure gate failed)
python3 repair_struct.py --cache $ART/english-cache.json --work $WORK \
                        --exclude $WORK/exclude.json --out $WORK/repair.json <map>...

# the second locator pass: prose the >= 2 high-byte rule never offered
python3 sweep.py --manifest $ART/roe-manifest.json --todo $ART/todo.json --out $ART/sweep.json
```

`selftest.py` pins every defect above at its smallest sample — run it first when
touching the pipeline:

```bash
python3 selftest.py        # 11/11 arms, no corpus and no network needed
```

## Key facts learned building this (each measured)

- **The cache must be keyed by raw bytes.** The charset of a map's text is a guess
  (`cp1251` vs `cp1250` vs GBK), the bytes are the file's own truth. A hex key works
  even when `langjudge` miscalls the language, and a `space`-sensitive text key does not.
- **`h3m2json`'s JSON has no `//` comments — do not strip them.** A `//[^\n]*` pass
  deletes from `http://` to end of line *inside a JSON string*: one map whose text
  carries a URL then failed to parse and looked like a structural defect.
- **`json.loads(..., strict=False)`** is required on h3m2json's `-s ISO-8859-1`
  output: the byte channel maps `0x80-0x9f` to literal control characters, which
  strict JSON forbids inside a string.
- **Segment ordinal alignment is wrong.** Rewriting text shifts every later offset,
  and the locator's candidate set legitimately gains entries where a shifted
  prefix+run now satisfies the length criterion (measured: 578 → 581 segments for a
  map with 3 short new strings). Content checking therefore walks the ORIGINAL's
  segments and applies the cumulative delta of the rewrites.
- **`raw.find` is never used for verification** — a short new string is a prefix of
  a long old one, and offsets move once anything grows.
- **The locator's false positives are a family, not one blob.** The content gate
  cannot see them (the bytes it wrote ARE the bytes it computed); the STRUCTURE gate
  is what finds them, and `repair_struct.py` reduces each to one segment by trying
  exclusions. Measured on the 2,602-map corpus: 13 maps hit this, 13 distinct
  segments, every one of them a struct field that happens to look like four letters
  (`b'p\xfe\xff\xff'`, `b'?\xfc3\xda/\xbaz\xf0'`, `b'f\xfd\xff\xff\xff'`).
- **A GOG install ships its maps read-only.** `shutil.copy2` onto `r--r--r--` raises
  `PermissionError`; grant the owner's write bit first, and on a second install pass
  take `orig_sha256` from the BACKUP (the true original) — otherwise `--restore`
  verifies the intermediate state and restores that instead.
- **The high-byte rule under-collects.** Requiring >= 2 bytes >= 0x80 skips text that
  is pure ASCII in another language: `3 Zamki.h3m` read as fully translated while its
  description and every signpost were still Polish. `sweep.py` adds those candidates
  under a narrow prose test (a word of >= 3 letters plus a text marker) and REJECTS a
  script blob (`C1/2:C2/2:C3/2`), which is long, ASCII, and matches the length
  criterion — writing that back breaks the map's triggers.
