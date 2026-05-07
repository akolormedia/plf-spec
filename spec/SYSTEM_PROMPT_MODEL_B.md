# Model B System Prompt Specification

The system prompt for Model B (Llama 3.3 70B via Groq API) defines how the model
interprets, queries, and edits PLF files.

The working copy lives at `plf-models/system-prompts/model-b-system-prompt.txt`.

---

## Design goals

1. **Strict output format** — Each of the 3 modes has a machine-parseable output structure.
2. **Never hallucinate** — Model must copy-paste PLF lines verbatim, not paraphrase.
3. **Respect annotations** — `T:USR type:note` is read-only. `type:q` must be answered.
4. **Multilingual responses** — Model answers in the user's language, regardless of PLF language.
5. **Flag errors** — Model detects and reports PLF inconsistencies.

## Modes

| Mode | Trigger | Output format |
|------|---------|--------------|
| QUERY | Factual question | `QUERY: ... RESULTS: [i:X o:X] line SUMMARY: ...` |
| PROPOSAL | Creative suggestion | `PROPOSAL: ... REASONING: ... STRUCTURE: ... APPLY: yes\|no\|ask` |
| INSTRUCTION | Direct command | `INSTRUCTION: ... EDITS: ADD/MODIFY/DELETE AFFECTED: N CONFIRM: yes\|no` |

## Rules summary

- Never modify `T:USR type:note`
- Answer `T:USR type:q` by analyzing the PLF
- T:W must always be children of T:DLG (same `spk:`, overlapping range)
- T:EL must reference existing T:SH `id:`
- Controlled vocabulary must be respected in all edits
- Prefer wider shots for sequence openings (ELS > LS > MLS > MS > MCU > CU > ECU)
- Entries inserted via ADD must be sorted by `i:`
- If AFFECTED > 10 entries, CONFIRM must be "yes"

## Testing

See `scripts/test_model_b.py` in the `plf-models` repo for validation test runs.
