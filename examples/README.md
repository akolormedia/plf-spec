# Example PLF files

This directory contains reference `.plf` files used as ground truth for
parser development, format validation, and AI model testing.

## sol_en_playa.edit.plf

- **Duration:** 332.16s (~5.5 min)
- **Scenes:** 3 (SC01, SC02, SC03)
- **Shots:** 24
- **Dialogues:** 4

A dramatic short film about Carlos, who returns to a beach where he last
saw Elena. The present-day scenes alternate with a memory sequence (flashback
via DISS transitions). Covers:

- Memory/present contrast via mood shifts (`mel` → `ale` → `mel`)
- Flashback transition (`DISS`)
- Word-level transcript with `T:W`
- Emotional peak tags (`T:TAG`)
- Symbolic props and gestures (`T:EL`)
- User annotations (`T:USR type:note|inst|q`)
- Voice-over dialogue via `T:DLG` and `T:W`
- Emotional breakdown moment (sand slipping through fingers)

## la_ultima_vez.edit.plf

- **Duration:** 487.40s (~8.1 min)
- **Scenes:** 8 (SC01–SC08)
- **Shots:** 34
- **Dialogues:** 7 (including voice-over)

A drama about Laura returning to her childhood home after her mother's death.
She discovers a shoebox with a letter and a dried red rose that changes
everything she knew. Covers:

- Multiple interior locations (`int-casa-sala`, `int-casa-habitacion-madre`)
- Non-linear emotional journey (arrival → discovery → revelation → confession → closure)
- Off-screen voice-over (`V1 — Madre-VO`) with word-level timestamps
- Cross-scene prop tracking (`caja-zapatos`, `carta`, `rosa-roja`)
- Neighbor relationship (`A2 — Isabel`)
- Silent sections with only music and ambient audio
- Emotional arc from `mel` → `sad` → `mel` → `ale`
- Dawn-to-dusk time progression across scenes
- ECU (extreme close-up) detail shots for emotional impact
- Multiple `T:USR type:inst` and `T:USR type:q` entries

## Usage in development

These files should be parsable by the `plf/parser.py` library with zero errors.
They serve as test fixtures for:

```python
# Parse a file
plf = PLFParser.parse("examples/sol_en_playa.edit.plf")

# Get all shots
shots = plf.get_entries(track="SH")

# Get entries at a specific time
active = plf.get_entries_at(seconds=60.0)

# Find which scene a moment belongs to
scene = plf.get_scene_at(seconds=200.0)
```
