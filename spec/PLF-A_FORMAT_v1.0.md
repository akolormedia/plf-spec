# PromptLine Format — Audio (PLF-A) Specification v1.0

**Status:** Alpha · **Format:** PLF-A 1.0 · **Extension:** `.plfa`

PLF-A is an audio-only variant of the PromptLine Format (PLF). It describes
voice-over, dialogue, music, ambience and sound effects on a flat, timed
timeline that can be read and written by humans, editors and AI models.

PLF-A is **not** a video PLF file. Video PLF readers should reject a
`PLF-A1.0` header with a clear error. PLF-A keeps the same design principles:
flat lines, seconds, stable IDs, one entry per clip and controlled vocabulary.

---

## 1. Design principles

1. **Flat** — One timeline entry per line. No nesting or indentation-based
   scoping.
2. **LLM-friendly** — `key:value` pairs, decimal seconds and short type codes.
3. **Human-readable** — A non-technical person can skim the file and understand
   the audio.
4. **Sortable** — Timeline entries are ordered by `i:` ascending.
5. **Self-contained** — Assets live in a sibling `assets/` directory and are
   referenced by relative paths.
6. **Audio-native** — No frame rate, aspect ratio or video shots.
7. **Extensible** — Unknown fields are preserved by conforming readers so AI
   tools can add annotations without breaking playback.

---

## 2. File naming and project layout

```
MyProject/
  MyProject.plfa
  assets/
    clip_001.wav
    music_bed.wav
```

- Project file: `<project>.plfa`.
- Versions are separate files: `<project>_v2.plfa`.
- All `file:` paths are relative to the `.plfa` file.
- Paths must not escape the project directory (`..` is invalid).
- Files are UTF-8, LF line endings. Avoid CRLF.

A minimal valid document has a header, `VOICES:`, `LANES:`, `CLIPS:`, a blank
line and one or more timeline entries.

---

## 3. Lexical rules

- Fields are separated by **two or more spaces**.
- Values without spaces are unquoted. Values with spaces use double quotes:
  `text:"Hola, mundo."`
- Inside quoted values, `\"` escapes a quote and `\\` escapes a backslash.
- Newlines are not allowed inside values.
- Floats use a dot and two decimals in timeline positions: `i:3.60`.
- IDs are stable and case-sensitive: `V1`, `L1`, `CLP001`, `VOX`.
- Booleans are `0` and `1`.

---

## 4. Header

The first non-empty line is the master header:

```
PLF-A1.0 proj:<name> dur:<float> sr:<int> ch:<int> ctx:"<English description>" [app:<id>] [appv:<version>] [ref:<file>]
```

| Field | Required | Type | Description |
|---|---|:---:|---|
| `PLF-A1.0` | Yes | marker | Format and version. |
| `proj:` | Yes | string | Project slug, no spaces. |
| `dur:` | Yes | float | Total project duration in seconds. |
| `sr:` | Yes | int | Mix sample rate, e.g. `24000`. |
| `ch:` | Yes | int | Output channels: `1` (mono) or `2` (stereo). |
| `ctx:` | Yes | quoted string | English description of the piece. |
| `app:` | No | string | Generating application ID, e.g. `jimmkarri`. |
| `appv:` | No | string | Application version. |
| `ref:` | No | filename | Optional link to another `.plfa` file. |

`dur:` should equal the maximum `o:` across audio entries, rounded to two
decimals. Writers update it automatically.

`ctx:` is always English. User-facing content (`text:`, `T:USR`) can be in any
language.

---

## 5. Header sections

After the master header, the document contains these sections in order:

```
VOICES:
LANES:
CLIPS:
```

An empty line separates the header block from the timeline.

### 5.1 VOICES

Defines the voice profiles used by generated voice clips.

```
VOICES:
  V1  nombre:Paulina  kind:cloned  vid:v_123  lang:es  desc:cloned-spanish-warm
  V2  nombre:Ana  kind:designed  vid:v_456  lang:es  desc:designed-female-young
```

| Field | Required | Description |
|---|:---:|---|
| ID | Yes | `V1..Vn`, unique. |
| `nombre:` | Yes | Display name. Any language. |
| `kind:` | Yes | `cloned` or `designed`. |
| `vid:` | No | Local voice profile ID for regeneration. |
| `lang:` | No | Language code (`es`, `en`, `auto`). |
| `desc:` | No | English, hyphen-separated description tokens. |

A `.plfa` file can be played without the original voice profiles; `vid:` is only
needed to regenerate or re-clone. Assets remain self-contained.

### 5.2 LANES

Defines the physical channels of the timeline.

```
LANES:
  L1  nombre:Voz  gain:1.00  mute:0
  L2  nombre:Música  gain:0.80  mute:0
```

| Field | Required | Description |
|---|:---:|---|
| ID | Yes | `L1..Ln`, unique. |
| `nombre:` | Yes | Channel name. |
| `gain:` | No | Default `1.00`, range `0.00–2.00`. |
| `mute:` | No | `0` or `1`, default `0`. |

Lanes are mixed additively. The order in the file is the display order. A
project starts with one lane and may add more.

### 5.3 CLIPS

Declares every asset used by `raw:` references.

```
CLIPS:
  CLP001  file:assets/clip_001.wav  dur:3.60  sr:24000  ch:1  origin:generated  voice:V1
  CLP002  file:assets/music_bed.wav  dur:12.40  sr:24000  ch:1  origin:import
```

| Field | Required | Description |
|---|:---:|---|
| ID | Yes | `CLP001..CLPnnn`, unique. |
| `file:` | Yes | Relative path under the project directory. |
| `dur:` | Yes | Asset duration in seconds. |
| `sr:` | Yes | Asset sample rate. |
| `ch:` | Yes | Asset channels. |
| `origin:` | No | `import`, `generated` or `history`. |
| `voice:` | No | Voice ID used to generate a `generated` asset. |
| `sha256:` | No | Optional integrity hash of the file. |

Imported assets should be normalized to the project `sr:`/`ch:` before being
added, but readers must resample or warn if they differ.

---

## 6. Timeline entries

### 6.1 Base format

```
i:<float>  o:<float>  T:<type>  [common fields]  [type fields]
```

- `i:` in-point on the timeline, in seconds.
- `o:` out-point on the timeline, in seconds.
- `i < o` is required.
- Type codes are case-sensitive.

### 6.2 Common fields

| Field | Applies to | Required | Description |
|---|---|:---:|---|
| `lane:` | audio types | Yes | Lane ID (`L1`, `L2`…). |
| `raw:` | audio types | Yes | `<CLIP_ID>@<in>-<out>` source range. |
| `gain:` | audio types | No | Clip gain `0.00–2.00`, default `1.00`. |
| `fade_i:` | audio types | No | Fade-in seconds, default `0.00`. |
| `fade_o:` | audio types | No | Fade-out seconds, default `0.00`. |
| `name:` | all | No | Display label. |
| `note:` | all | No | Short free-text note (quote if it has spaces). |

`raw:` selects a non-destructive range from the asset. For audio types,
`o - i` must equal `raw_out - raw_in` (tolerance `0.01`) until a time-stretch
field is standardized.

`fade_i + fade_o` must not exceed `o - i`.

### 6.3 Track types

#### T:VOX — Generated voice

A voice clip synthesized by the application.

```
i:0.00  o:3.60  T:VOX  spk:V1  lane:L1  raw:CLP001@0.00-3.60  text:"Hola, bienvenidos."  steps:32  guidance:2.0
```

| Field | Required | Description |
|---|:---:|---|
| `spk:` | Yes | Voice ID from `VOICES:`. |
| `text:` | Yes | Spoken text. Quoted. Any language. |
| `steps:` | No | Inference steps, integer `4–64`. |
| `guidance:` | No | Guidance scale, `0.0–4.0`. |
| `instruct:` | No | Design instruction, quoted. |

#### T:DLG — Dialogue / imported voice

A dialogue or voice clip that was not generated by this project.

```
i:4.00  o:7.80  T:DLG  spk:V1  lane:L1  raw:CLP002@0.00-3.80  text:"Bienvenidos."  tone:neutral
```

`spk:`, `text:` and `tone:` are optional. `spk:` must reference `VOICES:` when
present.

#### T:MUS — Music

```
i:0.00  o:12.40  T:MUS  lane:L2  src:ambient-piano-bed  dieg:ND  lvl:2  mood:mel  raw:CLP003@0.00-12.40
```

| Field | Required | Description |
|---|:---:|---|
| `src:` | Yes | Music description, English tokens. |
| `dieg:` | Yes | `D`, `ND` or `MIX`. |
| `lvl:` | No | Level `1–5`. |
| `mood:` | No | Mood token. |
| `key:` | No | Musical key. |

#### T:AMB — Ambient audio

```
i:0.00  o:12.40  T:AMB  lane:L2  src:room-tone-quiet  dieg:D  lvl:2  raw:CLP004@0.00-12.40
```

| Field | Required | Description |
|---|:---:|---|
| `src:` | Yes | Sound source, English tokens. |
| `dieg:` | Yes | `D`, `ND` or `MIX`. |
| `lvl:` | No | Level `1–5`. |
| `mood:` | No | Mood token. |

#### T:SFX — Sound effect

```
i:7.80  o:8.40  T:SFX  lane:L3  src:whoosh-transition  lvl:2  raw:CLP005@0.00-0.60
```

`src:` is required. `lvl:` and `dieg:` are optional.

#### T:AUD — Generic audio

For imported audio that has no stronger semantic type.

```
i:2.00  o:6.00  T:AUD  lane:L2  name:"Room recording"  raw:CLP006@0.00-4.00
```

`name:` or `src:` is recommended.

#### T:TAG — Semantic tag

Non-audio annotation. `lane:` and `raw:` are not required.

```
i:0.00  o:12.40  T:TAG  lbl:podcast,intro,local-ai
```

`lbl:` is required: comma-separated lowercase, hyphen-separated tags.

#### T:USR — User annotation

Non-audio annotation for AI context, notes or instructions. `lane:` and `raw:`
are not required.

```
i:0.00  o:12.40  T:USR  type:inst  "Mantener un tono cercano y pausado."
```

| Field | Required | Description |
|---|:---:|---|
| `type:` | Yes | `note`, `inst` or `q`. |
| quoted text | Yes | Annotation in any language. |

---

## 7. Validation rules

### 7.1 Structure

1. First line starts with `PLF-A1.0`.
2. `VOICES:`, `LANES:` and `CLIPS:` sections exist, in that order.
3. A blank line separates the header block from the timeline.
4. Timeline entries are sorted by `i:` ascending.
5. `i < o` for every entry.
6. IDs are unique within their section.
7. All floats have at most two decimals in timeline positions.

### 7.2 References

1. `VOX.spk` must reference an existing `VOICES` ID.
2. `DLG.spk`, when present, must reference an existing `VOICES` ID.
3. Audio entries must reference `lane:` IDs defined in `LANES:`.
4. `raw:` must reference a `CLIPS` ID.
5. `raw_in`/`raw_out` must lie within `CLIP.dur` and `raw_out > raw_in`.
6. `CLIPS.voice` must reference a `VOICES` ID when present.
7. `file:` must be a relative path without `..`.

### 7.3 Audio semantics

1. `gain` is between `0.00` and `2.00`.
2. `fade_i` and `fade_o` are non-negative.
3. `fade_i + fade_o <= o - i`.
4. `o - i == raw_out - raw_in` (tolerance `0.01`).
5. Two audio clips on the same lane must not overlap (error).
6. Overlaps across different lanes are valid and are mixed.
7. `mute` is `0` or `1`; lane `gain` is `0.00–2.00`.
8. `dur:` equals the maximum audio `o:` rounded to two decimals.

### 7.4 Extensibility

- Unknown fields must be preserved by conforming writers and ignored by
  playback.
- Unknown track types are an error in PLF-A 1.0.
- Unknown keys inside a known section are allowed for forward-compatible
  extensions.

---

## 8. AI usage guidance

- Keep `ctx:`, `desc:`, `src:`, `mood:` and `lbl:` in English for model
  performance.
- Keep user text (`text:`, `T:USR`) in its original language.
- Use decimal seconds, not timecode.
- Use `T:USR type:inst` for editorial instructions and `type:q` for questions.
- Prefer several short `VOX` clips over one huge clip; this keeps regeneration
  and timeline edits cheap.
- Preserve IDs when editing. New clips should use the next unused `CLP`/`VOX`
  ID.
- Use `T:TAG` for semantic search and `T:USR` for context; do not overload
  `text:`.

---

## 9. Complete examples

- [`examples/minimal.plfa`](../examples/minimal.plfa) — one voice, one lane.
- [`examples/podcast_corto.plfa`](../examples/podcast_corto.plfa) — cloned and
  designed voices, music bed, SFX, fades, tags and a user instruction.

---

## 10. Versioning and compatibility

- `PLF-A1.0` is standalone. It is not a `.plf` video file.
- New versions use a new marker (`PLF-A1.1`, `PLF-A2.0`) and a new spec file.
- A conforming reader must reject an unknown PLF-A major version.
- A conforming writer must preserve unknown fields.
- The video PLF 1.0 specification remains unchanged.
