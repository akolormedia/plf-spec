# PromptLine Format (PLF) Specification v1.0

## 1. Design principles

1. **Flat** — One entry per line. No nesting, no indentation-based scoping.
2. **LLM-friendly** — Key-value pairs with minimal syntax. Easy to tokenize and generate.
3. **Human-readable** — A non-technical person can skim a PLF and understand the video.
4. **Sortable** — Timeline entries ordered by `i:` (in-point in seconds). Always.
5. **Semantic** — Controlled vocabulary limits ambiguity. Tags enable cross-language search.
6. **Separate raw from edit** — Raw footage index and edited timeline are different files linked by `ref:`.

---

## 2. File naming

```
<project>.<type>.plf
```

| Type | Purpose |
|------|---------|
| `edit` | Edited timeline (the cut). `src:editado` |
| `raw` | Raw footage master index. `src:bruto` |
| `manifest` | Project index linking multiple PLF files (optional). |

### Versions

Each version is a separate `.edit.plf` file:
```
proyecto_v1.edit.plf
proyecto_v2.edit.plf
proyecto_v3.edit.plf
```

No internal versioning. The `ref:` field in the header links the edit to its raw source.

---

## 3. File structure

```
[HEADER BLOCK]
[empty line]
[TIMELINE BLOCK]
```

The header block is a single `PLF1.0` line followed by `CAST:`, `SCENES:`, and `CLIPS:` sections.
An empty line separates the header from the timeline.
The timeline block contains entries sorted by `i:`.

---

## 4. Header block

### 4.1 Master header line

```
PLF1.0 proj:<name> fps:<int> ar:<w:h> dur:<float> src:<bruto|editado> ref:<file.plf>
ctx:"<English description in quotes>"
```

| Field | Required | Type | Example |
|-------|:---:|------|---------|
| `PLF1.0` | Yes | Version marker | `PLF1.0` |
| `proj:` | Yes | String, no spaces | `MiPelicula` |
| `fps:` | Yes | Integer | `24` |
| `ar:` | Yes | String `w:h` | `16:9` |
| `dur:` | Yes | Float (seconds) | `332.16` |
| `src:` | Yes | `bruto` or `editado` | `editado` |
| `ref:` | No | Filename | `mi_video.raw.plf` |
| `ctx:` | Yes | Quoted string, English | `"A short film about memory and loss."` |

**Language rule:** `ctx:` is always in English for model performance.

### 4.2 CAST section

```
CAST:
  <ID>  nombre:<name>  desc:<space-separated tokens>
```

- `ID`: `A1..An` (identified), `X1..Xn` (unidentified), `V1..Vn` (voice-over).
- `nombre:` Character name. Any language.
- `desc:` Physical description tokens. Space-separated. English.

### 4.3 SCENES section

```
SCENES:
  <ID>  loc:<location-slug>  time:<time-of-day>  act:<int>  desc:"<description>"
```

- `loc:` Slug format: `int|ext-<location>-<detail>`. Hyphen-separated, lowercase.
- `time:` One of: `amanecer`, `manana`, `mediodia`, `tarde`, `atardecer`, `noche`, `madrugada`.
- `act:` Integer act number.
- `desc:` Quoted string. English.

### 4.4 CLIPS section

```
CLIPS:
  <ID>  file:<filename.ext>  tc:<HH:MM:SS:FF>
```

- `ID`: Clip identifier used in `raw:` fields.
- `file:` Source media filename.
- `tc:` Starting timecode of the clip.

---

## 5. Timeline entries

### 5.1 Base format

```
i:<float>  o:<float>  T:<type>  [type-specific key:value pairs]
```

- `i:` In-point in seconds. Float with 2 decimal places.
- `o:` Out-point in seconds. Float with 2 decimal places.
- `T:` Track type code (see 5.2).
- Fields are `key:value` pairs separated by 2+ spaces. No fixed column alignment.
- Values without spaces are unquoted. Values with spaces are quoted with `"`.

### 5.2 Track types

#### T:SCN — Scene range

Marks the time range a scene occupies.

```
i:0.00  o:120.00  T:SCN  id:SC01
```

| Field | Required | Description |
|-------|:---:|-------------|
| `id:` | Yes | References an ID in the SCENES header. |

#### T:SH — Shot

A single continuous camera take.

```
i:0.00  o:4.12  T:SH  id:s01  shot:ELS  loc:ext-beach  trans_i:FI  trans_o:CT  cam:sta  mood:mel  raw:CLP001@0.00-4.12
```

| Field | Required | Description |
|-------|:---:|-------------|
| `id:` | Yes | Shot identifier. Format: `s` + number (e.g. `s01`, `s12`). |
| `shot:` | Yes | Controlled vocabulary (see `spec/VOCABULARY.md`). |
| `loc:` | No | Location slug matching SCENES. |
| `trans_i:` | No | Incoming transition. Controlled vocabulary. Default: `CT`. |
| `trans_o:` | No | Outgoing transition. Controlled vocabulary. Default: `CT`. |
| `cam:` | No | Camera movement. Controlled vocabulary. Default: `sta`. |
| `mood:` | No | Emotional tone. Controlled vocabulary. |
| `raw:` | No | Link to source clip: `<CLIP_ID>@<in>-<out>` in seconds. |

#### T:ACT — Action

What a character does, potentially spanning multiple shots.

```
i:0.00  o:36.00  T:ACT  subj:A1  act:walks-toward-shoreline  arc:approach
```

| Field | Required | Description |
|-------|:---:|-------------|
| `subj:` | Yes | CAST ID of the acting character. |
| `act:` | Yes | Action description. Hyphen-separated lowercase. |
| `arc:` | No | Narrative arc type. Free text. |

#### T:EL — Element

An object or person present in a specific shot.

```
i:0.00  o:4.12  T:EL  sh:s01  subj:A1  attr:silhouette-only dist-far walking-toward-water
```

| Field | Required | Description |
|-------|:---:|-------------|
| `sh:` | Yes | Shot ID this element appears in. |
| `subj:` | Yes* | CAST ID of the element (character). *Mutual exclusion with `obj:`. |
| `obj:` | Yes* | Object name. *Mutual exclusion with `subj:`. |
| `attr:` | Yes | Space-separated attribute tokens. Free text. |
| `pos:` | No | Position in frame. Free text. |

**Multiple subjects:** For two subjects in one shot, use `subj2:` and `attr2:` as additional fields.

#### T:AMB — Ambient audio

Background sound present in the scene.

```
i:0.00  o:120.00  T:AMB  src:ocean-waves-medium  dieg:D  lvl:3  mood:mel
```

| Field | Required | Description |
|-------|:---:|-------------|
| `src:` | Yes | Sound source description. Hyphen-separated. |
| `dieg:` | Yes | `D` (diegetic), `ND` (non-diegetic), `MIX`. |
| `lvl:` | No | Level 1-5 (1=barely audible, 5=dominant). |
| `mood:` | No | Emotional quality. Controlled vocabulary. |
| `note:` | No | Free text note. |

#### T:MUS — Music

Score or source music.

```
i:30.00  o:90.00  T:MUS  src:piano-theme-sad  dieg:ND  lvl:3  mood:sad  key:Am
```

| Field | Required | Description |
|-------|:---:|-------------|
| `src:` | Yes | Music description. Hyphen-separated. |
| `dieg:` | Yes | `D`, `ND`, or `MIX`. |
| `lvl:` | No | Level 1-5. |
| `mood:` | No | Emotional quality. |
| `key:` | No | Musical key (e.g. `Am`, `C`). |
| `note:` | No | Free text note. |

#### T:DLG — Dialogue block

A continuous segment of spoken dialogue.

```
i:5.20  o:6.90  T:DLG  spk:A1  tone:quiebre
```

| Field | Required | Description |
|-------|:---:|-------------|
| `spk:` | Yes | CAST ID of the speaker. |
| `tone:` | No | Emotional tone of delivery. Free text. |

#### T:W — Word

Individual word with precise timestamps. **Must be a child of a `T:DLG` entry** (same `spk:`, overlapping `i:`/`o:` range).

```
i:5.20  o:5.40  T:W  spk:A1  "No"
```

| Field | Required | Description |
|-------|:---:|-------------|
| `spk:` | Yes | CAST ID matching parent DLG. |
| `"..."` | Yes | The spoken word in quotes. |

#### T:TAG — Semantic tag

Searchable label for a time range.

```
i:5.20  o:6.90  T:TAG  lbl:emotional-peak,spoken-emotion
```

| Field | Required | Description |
|-------|:---:|-------------|
| `lbl:` | Yes | Comma-separated tags. Lowercase, hyphen-separated. |

#### T:USR — User annotation

Human-added comments for AI context or instructions.

```
i:0.00  o:120.00  T:USR  type:note  "Act 1. Color grade: cool, desaturated."
i:92.40  o:104.00  T:USR  type:q    "Is there a closer shot of X1 in the raw footage?"
```

| Field | Required | Description |
|-------|:---:|-------------|
| `type:` | Yes | `note` (read-only), `inst` (instruction), `q` (question). |
| `"..."` | Yes | The annotation text in quotes. Any language. |

---

## 6. Validation rules

### 6.1 Structural rules

1. **Sort order** — Timeline entries must be ordered by `i:` ascending. Equal `i:` values may appear in any order.
2. **i < o** — In-point must be strictly less than out-point for every entry.
3. **Unique shot IDs** — Each `T:SH id:` must be unique.
4. **Unique scene IDs** — Each `T:SCN id:` must be unique.
5. **CAST references** — Any `subj:`, `spk:` value must reference a valid CAST ID.
6. **SCENE references** — Any `T:SCN id:` must reference a valid SCENES ID.

### 6.2 Cross-track rules

1. **T:EL → T:SH** — `T:EL sh:` must reference an existing `T:SH id:`.
2. **T:W → T:DLG** — Every `T:W` must have a parent `T:DLG` with the same `spk:` and an `i:`/`o:` range that fully contains the `T:W` entry.
3. **T:SCN continuity** — Scene ranges should not overlap (warning, not error).

### 6.3 Vocabulary rules

1. `shot:` values must be in the controlled shot vocabulary.
2. `trans_i:` and `trans_o:` values must be in the controlled transitions vocabulary (or absent).
3. `cam:` values must be in the controlled camera vocabulary (or absent).
4. `dieg:` values must be `D`, `ND`, or `MIX`.
5. `mood:` values must be in the controlled mood vocabulary (or absent).
6. `T:USR type:` must be `note`, `inst`, or `q`.
7. Track type `T:` must be one of: `SCN`, `SH`, `ACT`, `EL`, `AMB`, `MUS`, `DLG`, `W`, `TAG`, `USR`.

---

## 7. Complete example

See [`examples/sol_en_playa.edit.plf`](../examples/sol_en_playa.edit.plf) and
[`examples/la_ultima_vez.edit.plf`](../examples/la_ultima_vez.edit.plf) for
realistic, full-length PLF files.

---

## 8. FAQ / Design decisions

### Why seconds instead of timecode?

LLMs understand decimal numbers natively. Timecode (`HH:MM:SS:FF`) requires additional parsing and is frame-rate dependent. Seconds are universal.

### Why English for `ctx:`, `desc:`, `act:`?

The LLM models used to generate and edit PLF perform best in English. User-facing content (`T:USR`, character `nombre:`, `T:W` transcript) can be in any language.

### Why flat instead of hierarchical?

Flat structure means every entry is self-contained. You can read any line and understand it without context. LLMs handle flat key-value lists better than deeply nested structures. Overlaps are expressed naturally through overlapping `i:`/`o:` ranges.

### Why separate `.raw.plf` and `.edit.plf`?

Raw footage can be 50-100x longer than the final edit. Keeping them separate means the editor works with a compact file while the raw index enables: "show me the unused takes" or "find alternative angles of this moment."

### What's the maximum file size?

There is no formal limit. For very long videos (> 90 min), use the LanceDB vector index for search rather than loading the full PLF in an LLM context window.
