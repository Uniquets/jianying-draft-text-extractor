---
name: jianying-draft-text-extractor
description: Extract complete script copy from Jianying/CapCut desktop draft history, restore punctuation, analyze the user's writing style, and ask whether to imitate that style. Use when the user asks to extract subtitles, captions, scripts, copywriting, historical draft text, recent draft text, or writing style from Jianying/剪映/CapCut drafts; supports default latest 20 drafts or a user-specified count.
---

# Jianying Draft Text Extractor

## Purpose

Use this skill to turn a Jianying/CapCut desktop draft library into readable script files. The default behavior is to extract the latest 20 non-deleted drafts, choose the text track with the most readable text as each video's script track, restore punctuation, write user-facing content files, analyze the user's copywriting style, and ask whether the user wants a similar rewrite.

## Workflow

1. Run the bundled script:

```bash
python scripts/extract_jianying_draft_texts.py --limit 20 --output-dir outputs
```

2. If the user specifies a quantity, pass it as `--limit <N>`.

3. If the default Jianying root index is not found, locate or ask for `root_meta_info.json`, then pass:

```bash
python scripts/extract_jianying_draft_texts.py --root-meta "<path-to-root_meta_info.json>" --limit <N> --output-dir outputs
```

4. If encrypted drafts cannot be decrypted automatically, locate the Jianying install version folder containing `videoeditor.dll`, then pass:

```bash
python scripts/extract_jianying_draft_texts.py --jy-install "<path-containing-videoeditor.dll>" --limit <N> --output-dir outputs
```

5. Return the generated `*_full_scripts.md` and `*_style_analysis.md` files to the user. Mention any drafts with no readable text track.

6. End by asking whether the user wants you to imitate the analyzed style for a new topic or script.

## Extraction Rules

- Sort drafts by `tm_draft_modified` descending.
- Exclude drafts marked removed and drafts whose `draft_content.json` does not exist.
- Default to 20 drafts unless the user requests another count.
- For each draft, inspect all `type == "text"` tracks.
- Resolve direct text materials and template subtitle indirection:
  - `segment.material_id -> materials.texts`
  - `segment.material_id -> materials.text_templates[].text_info_resources[].text_material_id -> materials.texts`
- Select the readable text track with the largest text-row count as the script/subtitle track. Break ties by total character count.
- Preserve subtitle order by timeline start time.
- Restore punctuation and paragraphs conservatively; do not rewrite, invent, or summarize the user's wording.
- Treat empty drafts honestly: include them in outputs with an empty-script note instead of fabricating text.

## Output Contract

The script writes these files to the output directory:

- `jianying_draft_texts_<timestamp>_full_scripts.md`: all restored scripts, grouped by draft.
- `jianying_draft_texts_<timestamp>_full_scripts.txt`: plain text version.
- `jianying_draft_texts_<timestamp>_style_analysis.md`: writing-style analysis and imitation guidance.
- `jianying_draft_texts_<timestamp>_data.json`: structured extraction data.
- `jianying_draft_texts_<timestamp>_scripts.csv`: one row per draft.

After the files are generated, summarize:

- draft count requested and extracted,
- failure count,
- total restored script characters,
- drafts with no readable text,
- the most important writing-style traits,
- and ask: `要不要我基于这套文案风格，继续帮你仿写一个新选题？`

## Notes

- On Windows, set `PYTHONIOENCODING=utf-8` before running the script if console output shows mojibake.
- Some Codex-generated or patched drafts may already be plaintext JSON. The script reads plaintext directly and only decrypts encrypted files.
- Decryption requires local Jianying/CapCut `videoeditor.dll`; the script searches common install paths, but `--jy-install` is the reliable override.
