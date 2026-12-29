# Wordflow — Claude project guide

> Updated 2026-12-30 (app v106). This repository is **public**: never commit
> credentials, tokens, passwords, secret/service_role keys, private user data or
> Supabase payload exports.

Wordflow is the owner's personal English vocabulary + sentence review app.
The owner is Korean and is learning natural, everyday **American** English.
Talk to the owner in plain, simple Korean (no jargon).

## Read first
1. The spec comment at the top of `index.html`
   (`WORDFLOW — COMPLETE AI HANDOFF / MAINTENANCE SPEC`). It is the canonical,
   detailed rulebook; this file is only the entry point.
2. `APP_VERSION`, `WORDFLOW_RULES`, `WORDFLOW_PATCH_NOTES` in `index.html`.

## Two kinds of work

| Request | What to change | Version bump | Deploy |
|---|---|---|---|
| Add/edit/delete words, sentences, notes, images | Supabase data only | No | No |
| Features, design, bug fixes | `index.html` | Yes | Yes |

### Data changes (Supabase connector, project `agxzuzgqznslwzfeooul`)
- Clear requests are done immediately: **read → narrow write → re-read & verify → report**.
- Table `public.wordflow_state` (one row; `payload` jsonb, `revision`).
- Check duplicates case-insensitively before adding.
- Write with `where revision = <just read>` and set `revision = revision + 1, updated_at = now()`.
- Keep every other field (IDs, `due`, `reps`, `interval`, `lapses`, `fsrs`, review logs, unknown keys).
- Real newlines only — never the literal characters `\n`.
- New word cards follow spec §3–4: IPA + 한글 발음 가이드, 5 natural examples
  (blank line between), 5 aligned Korean lines, note with a `핵심 뉘앙스:` paragraph,
  one intuitive existing public image with a short Korean caption (spec §6).
- The note must NOT describe the image (no `이미지:` line). The picture caption field already
  covers it. Owner request, 2026-12-06: applies to all new notes from now on.
- Every new word card gets exactly one `studyCategory` (학습 tab topic, v91): action, body,
  taste, texture, food, feeling, people, mind, talk, phrasal, society, science, money, things, or etc.
- "학습 탭에만" requests: add to `learningItems[]` (study-only, spec §3), NOT `cards[]`.
  Format: 2 examples + 2 Korean lines, note about 1-1.5 lines (해요체), no image.
- 영상학습 data lives in `videos[]` (spec §3). Never commit transcripts to this repo.
- Sentence notes: no `[학습 주제]` preambles (spec §5).
- Note tone: explanatory sentences (핵심 뉘앙스, 말투, 주의, 발음 설명…) in friendly polite Korean (해요체).
  Gloss/list lines (자주 쓰는 조합 etc.) stay plain. Applies to sentence notes too. No stiff 반말체 (~한다).

### Code changes
- Edit `index.html` in place (no build step). Don't rebuild it from snippets.
- Bump `APP_VERSION` + `APP_BUILD_DATE`, add a `WORDFLOW_PATCH_NOTES` entry, and
  update the spec where behaviour changed.
- Verify: `node --check` on each inline script, render desktop and mobile
  (home, 단어장, review before/after reveal, 문장 review, 데이터).
- Deploy by committing to `main`; GitHub Pages serves
  https://dyj04090-design.github.io/WORKFLOW/ . Confirm the live page shows the
  new version before saying it's live.

## Never
- Change FSRS settings retroactively or reset study history.
- Let the browser overwrite the whole server payload or weaken RLS.
- Put temporary/sandbox image URLs or base64 images into cards.
- Generate AI images unless the owner explicitly asks.
