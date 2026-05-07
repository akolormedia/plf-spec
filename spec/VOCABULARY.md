# PLF Controlled Vocabulary v1.0

This document defines all controlled vocabulary used across PLF track types.
Values not listed here are free text and not validated.

---

## Shot types (`shot:` field in `T:SH`)

Ordered from widest to tightest framing.

| Code | Name | Description |
|------|------|-------------|
| `ELS` | Extreme Long Shot | Subject is tiny in frame. Establishes environment. |
| `LS` | Long Shot | Full body visible with surrounding space. |
| `MLS` | Medium Long Shot | Full body fills frame. |
| `MS` | Medium Shot | Waist up. Standard dialogue framing. |
| `MCU` | Medium Close-Up | Chest up. Intimate conversation. |
| `CU` | Close-Up | Face fills frame. Emotional emphasis. |
| `ECU` | Extreme Close-Up | Detail shot (eyes, hands, object). |
| `OTS` | Over The Shoulder | Shot from behind one character toward another. |
| `POV` | Point of View | Camera sees what the character sees. |
| `AER` | Aerial | Overhead shot (drone, crane). |

**Hierarchy:** `ELS > LS > MLS > MS > MCU > CU > ECU`

---

## Transitions (`trans_i:` / `trans_o:` fields in `T:SH`)

| Code | Name | Description |
|------|------|-------------|
| `CT` | Cut | Instant transition. Default. |
| `FD` | Fade | Fade to/from black. |
| `FI` | Fade In | Gradual appearance from black. Used only as `trans_i`. |
| `DISS` | Dissolve | Gradual blend between two shots. |
| `WIPE` | Wipe | Directional reveal of next shot. |
| `MCUT` | Match Cut | Cut matched on shape or motion between shots. |

---

## Camera movement (`cam:` field in `T:SH`)

| Code | Name | Description |
|------|------|-------------|
| `sta` | Static | Locked-off, no movement. |
| `pan` | Pan | Horizontal rotation on tripod. |
| `tilt` | Tilt | Vertical rotation on tripod. |
| `push` | Push In | Camera moves toward subject. |
| `pull` | Pull Out | Camera moves away from subject. |
| `track` | Tracking | Camera moves alongside subject laterally. |
| `crane` | Crane | Camera moves on crane/jib (vertical + directional). |
| `hh` | Handheld | Unstabilized, human-operated camera. |
| `dly` | Dolly | Smooth movement on rails/dolly. |

---

## Diegesis (`dieg:` field in `T:AMB` and `T:MUS`)

Indicates whether audio source exists within the story world.

| Code | Name | Description |
|------|------|-------------|
| `D` | Diegetic | Sound source exists in the scene (radio, footsteps, dialogue). |
| `ND` | Non-diegetic | Sound added in post (score, voice-over narration). |
| `MIX` | Mixed | Both diegetic and non-diegetic elements present. |

---

## Mood (`mood:` field in `T:SH`, `T:AMB`, `T:MUS`)

Emotional quality of the shot or audio.

| Code | Name | Description |
|------|------|-------------|
| `mel` | Melancholic | Sad, wistful, reflective. |
| `ale` | Joyful / Cheerful | Happy, bright, upbeat. |
| `ten` | Tense | Suspenseful, anxious, uncomfortable. |
| `rom` | Romantic | Warm, intimate, affectionate. |
| `sad` | Sad | Grief, loss, sorrow. |
| `mie` | Fear / Terror | Scary, threatening, dreadful. |
| `ang` | Angry | Aggressive, hostile, confrontational. |
| `neu` | Neutral | Objective, flat, unemotional. |

---

## Narrative arc (`arc:` field in `T:ACT`)

Free text. Common patterns include:

| Term | Description |
|------|-------------|
| `approach` | Character moves toward a goal or person. |
| `threshold` | Character crosses a decisive boundary. |
| `collapse` | Character breaks down emotionally or physically. |
| `warmth` | Moment of connection, comfort, or affection. |
| `confrontation` | Direct conflict between characters. |
| `discovery` | Character finds something significant. |
| `separation` | Character leaves or is left behind. |
| `transformation` | Character changes visibly or internally. |
| `withdrawal` | Character retreats from a situation. |

---

## USR annotation types (`type:` field in `T:USR`)

| Type | Meaning | Model B behavior |
|------|---------|------------------|
| `note` | Read-only context | Never modify. Read and use as background information. |
| `inst` | Instruction | Execute the requested action or propose how to do it. |
| `q` | Question | Answer by querying the PLF or linked `.raw.plf`. |

---

## CAST ID conventions

| Prefix | Meaning |
|--------|---------|
| `A1..An` | Identified characters with known names. |
| `X1..Xn` | Unidentified or background figures. |
| `V1..Vn` | Voice-over or off-screen voices (no visible speaker). |

---

## Scene metadata (`time:` field in `SCENES`)

| Value | Description |
|-------|-------------|
| `amanecer` | Dawn / sunrise |
| `manana` | Morning |
| `mediodia` | Midday / noon |
| `tarde` | Afternoon |
| `atardecer` | Sunset / dusk |
| `noche` | Night |
| `madrugada` | Late night / early morning |
