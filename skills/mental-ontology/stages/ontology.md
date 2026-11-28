# Mental Ontology — Stages 6–7: Ontology analysis · Database

> Stage reference. Loaded on demand from SKILL.md (the router).
> Speak to the user in the user's language; these instructions are English for precision.

## Stage 6 — Ontology analysis & documentation

Follow the full extraction spec in `assets/EXTRACTION.md`. Summary:

1. **Scope**: ask the user once — whole corpus vs. a period/category vs. one person deep-dive. Exclude `개인-통화` and junk by default.
   - **Cold start**: with fewer than ~10 meetings the ontology will be thin and low-evidence — say so honestly, lead with the 회의록 정리+검색 value, and suggest returning to ontology once 10+ meetings accumulate. Don't oversell a map drawn from 3 data points.
2. **Extract per meeting** (parallel subagents on cheap model for large corpora): each person's mental models — _reusable beliefs/decision criteria_, not one-off opinions — with `evidence: high|mid|low` graded honestly (verbatim quote → high; role-based inference → mid; presence only → low), plus counterparts and tensions.
   - **Attribution discipline** (EXTRACTION.md rule 0): a model's `holders` = who _holds_ the belief; `about` = whom it _concerns_. "정우진이 경쟁사 메가스테이에 대해 한 말"의 holder는 정우진이다. Org-held models (제3자 추정) cap at `mid`. Person names must be `_meta/speakers.json` canonical names — that's what joins the ontology to transcripts in the DB.
3. **Synthesize** (stronger model): cluster instances into canonical models; build people cards, relations (`agree|tension|builds-on` — tensions are the most valuable signal), timeline of thinking evolution, strategy bets ↔ risks.
4. **Sensitive data policy**: financial specifics (equity %, amounts, valuations) are always generalized in outputs. Personal-life context (가족, 건강, 취향, 근황) follows the config key `personal_context` in `~/.mental-ontology.json`: `"record"` = keep it in dossiers/outputs (relationship-tool mode — remembering "딸이 수험생" is the point), `"mask"` = exclude it everywhere (default when unset). Ask the user once on first Stage 6 run and save their choice to the config. In `record` mode the extraction pass also captures, **for every person including the owner**, each situation detail the meeting reveals (가족·아이·건강·부상·이사·여행·고민·이직·회사 안 갈등) as `personal[]` entries in `_meta/speakers.json` — `{date, note, use, by?, source_id}`, deduped by (source_id, note). Dossiers and briefings read them from there, newest first. Amounts are still generalized; readings still never guess at private motives (EXTRACTION.md §7) — `personal[]` holds what was said, not what you infer.
5. **Ask how to visualize** (AskUserQuestion, once per analysis run — skip if the user already said):
   - **인터랙티브 HTML 뷰어** — self-contained page (double-click to open)
   - **md 종합 리포트** — narrative report (Obsidian/Notion friendly)
   - **인물 도시에 (people/)** — one file per person (see below; supersedes the old profile cards)
   - **전부** (default recommendation)
6. **Generate per choice** into `<corpus>/_ontology/`:
   - Always: `objects.json` per `assets/schema.json` (schema v4 — additive: v2 holder/about, v3 evidence_type/traps/conflict_axes, v4 readings; `meta.schema_version`, `people[].type`, `models[].holders/about`, `meetings[].source_id+path`, `meta.processed_source_ids`) — this is the data of record regardless of visualization choice. Working/intermediate files (per-meeting extracts, aggregates) go in `_ontology/_work/<date-label>/`, never loose in `_ontology/`.
   - **Then validate — mandatory**: `python3 <skill_dir>/scripts/validate.py <corpus_path>`. Fix every ERROR before proceeding; surface WARNs to the user. (Legacy v1 objects.json → run `scripts/migrate_objects.py` first.)
   - **viewer.html 은 다음 뷰를 렌더**(전부 objects.json 파생, 추가 데이터 불필요): 메타패턴(`meta_patterns`, build_meta.py 생성) · **인물 포커스**(한 사람의 구조+관계 SVG 맵+충돌축+관계+함정+사고진화+위임/설득 브리핑) · **팀 정렬 히트맵**(메타테마×인물) · **충돌 축 긴장 지도**(인물 노드, 축=빨강 엣지) · **모델 계보**(first_seen→last_seen). 섹션은 접기/펼치기(개괄 우선). 새 필드/뷰 추가 시 `assets/viewer.html` 템플릿을 고치고 re-embed.
   - HTML → `index.html`: copy `assets/viewer.html`, then **embed** objects.json by replacing the content of `<script id="sample-data" type="application/json">…</script>` and hiding the sample banner (`class="banner"` → `class="banner hidden"`) so it renders on double-click without a server.
   - md report → `REPORT.md`: executive summary (3–5 bullets: the person's/org's core thinking axes), per-person one-liners with evidence grades, notable tensions, timeline.
   - Person dossiers → run `python3 <skill_dir>/scripts/build_dossiers.py <corpus_path>` → `people/<이름>.md` (core + acquaintance) + `people/INDEX.md` (contacts 전원 + 승격 후보). The script assembles everything data can prove (identity, personal[], models, relations/network, co-attendees, full interaction timeline as wikilinks); the `<!-- manual:start/end -->` block preserves the user's own notes across regenerations. After the script, the LLM may refresh only the 개요/traits line for changed core people. **These dossiers are the artifact people actually reuse** — before a 1:1, before delegation, before a pitch.
   - Also extract **`network[]`** (사회적 관계: 소개/협업/투자/사제 — who introduced whom is the most valuable) into objects.json alongside relations (which stay 사고의 관계).
7. **Incremental**: if `_ontology/objects.json` exists, merge — process only transcripts whose `source_id` is NOT in `meta.processed_source_ids`; keep canonical model ids stable, add new evidence/quotes, append timeline entries, upgrade `evidence` when verbatim support appears; append the new source_ids to `processed_source_ids`. Regenerate whichever visualizations the user chose (profiles: only changed people).
8. Tell the user what was created and where; adding more meetings enriches the timeline. Then offer Stage 7–9 ("이제 데이터에 질문하거나 전략을 뽑을 수 있습니다").

## Stage 7 — Build the database

Run after every ontology update (and offer it to users still on viewer-only):

```bash
python3 <skill_dir>/scripts/build_db.py <corpus_path>
```

→ `<corpus>/_ontology/ontology.db` (SQLite, rebuilt idempotently): `people` (with
`type` person/org), `models` (+`model_people` = holders, `model_about` = subjects,
`model_related`), `person_aliases` (speaker-label → canonical-name map from
`_meta/speakers.json`), `relations` (사고), `network` (사회적 관계),
`person_meetings` (interaction records from participants + speakers — powers
접촉 타임라인·동석 분석 even for unattributed phone calls), `timeline`, `bets`,
`risks`, `meetings`, `utterances` (`speaker` = canonical where resolvable,
`speaker_raw` = original label), and `utterances_fts` (FTS5 full-text search;
check `meta.fts5` — if `no`, fall back to `LIKE`). No external dependencies.

**Read the build report.** It prints speaker-attribution coverage and WARNs about
zero-utterance meetings, unparsed lines, and alias conflicts. WARNs mean data is
missing from query mode — fix the cause (usually Stage 3 aliases) or tell the user
what's not covered. Then run `validate.py` for the full integrity/coverage check.

## Batch re-extraction pipeline (large corpora / catching up on many meetings)

The proven procedure for "N개 미처리 회의 반영해줘" at scale (10+ meetings). Four
steps; steps 1 and 3 are parallel agent fan-outs, steps 2 and 4 are shipped scripts.
All intermediates live in `<corpus>/_ontology/_work/<date-label>/` (the workdir).

**Step 1 — Extract (agents, ~10 meetings per batch):** build `batches.json`
(`[{id, paths, sids}]`) from catalog entries whose `source_id` is not in
`meta.processed_source_ids`. One agent per batch writes `extract-<id>.json`:
`{"batch", "meetings": [{source_id, date, title, instances[], tensions[],
network_facts[], timeline_signal, readings[]}]}`. Non-negotiables in the agent prompt:

- holder = canonical registry name only; unmappable generic speakers → SKIP, never guess
- quote = **EXACT verbatim substring** copied from the transcript (no paraphrase,
  no "..." stitching) — this is what makes validate.py's quote grounding pass
- evidence "high" needs verbatim + sincerity (jokes/venting are not models)
- max ~5 significant instances per meeting; financial specifics generalized
- tensions only for REAL clashes (empty is normal); network_facts for 소개/협업/투자
- `readings[]` (대화 의도, EXTRACTION.md §7): max ~2 per meeting, each with a `basis[]`
  signal from the closed set and `confidence` ≤ 보통 — no signal, no reading. Hand the agent
  the **open 추정 readings for that meeting's participants** and let it resolve them: emitting
  an EXISTING reading id with status 확인됨/빗나감 + resolution updates it in place
  (`merge_ontology.py` handles both new and resolving entries; `prepare_synthesis.py` pools
  them without a synthesis pass, since readings are per-meeting by definition).

**Step 2 — Prepare (script):**

```bash
python3 <skill_dir>/scripts/prepare_synthesis.py <corpus> <workdir>
```

Aggregates extract files into per-task `synth-task-<key>.json` (every existing model
assigned to exactly ONE task by primary holder; heavy holders split by category),
plus pooled tensions/network/timeline. Prints dropped non-canonical holders.

**Step 3 — Synthesize (agents, one per key in `synth_keys.json`):** each reads its
task file and writes `synth-<key>.json` `{"key", "models": [existing(updated)+new],
"evolution": [{person,date,note}], "summary"}`. Non-negotiables:

- existing ids are STABLE — update in place (count/first_seen/last_seen/about/quote)
- consolidate aggressively; one-off remarks drop; contradiction → downgrade or evolution
- new ids: descriptive kebab-case

**Step 4 — Merge (script):**

```bash
python3 <skill_dir>/scripts/merge_ontology.py <corpus> <workdir>          # dry-run plan
python3 <skill_dir>/scripts/merge_ontology.py <corpus> <workdir> --apply  # backup + write
```

Handles carry-over, id collisions (renamed + reported — review any `-2` ids and
merge duplicates by hand), people[].models rebuild, entity-name normalization,
self-org edge drops, pool dedupe, timeline capping, `processed_source_ids`.
Then: `validate.py` (quote grounding + integrity) → `build_db.py` →
`build_dossiers.py` → re-embed the viewer. Report the before/after numbers honestly
(models, grounding rate, coverage) — including what was downgraded or dropped.

### ALWAYS run after ANY objects.json change (do not skip — this is what keeps the derived artifacts from going stale)

**Whenever you edit `objects.json` — a daily sync, a manual add, a merge — run all four before finishing:**

```bash
# 1) re-embed viewer (regex-replace <script id="sample-data"> with objects.json, banner→hidden)
# 2) build_db.py <corpus>        # FTS5 over corpus+ontology
# 3) build_dossiers.py <corpus>  # people cards
# 4) consolidate.py <corpus> --apply-recalib   # hygiene: recalibrate confidence + report dupes/flags
# 5) build_meta.py <corpus>     # cross-cutting meta-patterns (top-down themes) into objects.json → re-embed after
```
> Order matters: run `build_meta.py` BEFORE the viewer re-embed (step 1) so meta_patterns land in the embedded JSON. A practical loop: consolidate → build_meta → re-embed → build_db → build_dossiers.

`index.html` / `ontology.db` / dossiers are DERIVED — editing objects.json without
re-running these leaves the viewer showing stale data (a real failure mode observed
2026-08). The viewer re-embed has no script, so do it inline every time.

### Ontology hygiene — `consolidate.py` (accuracy grows with data)

`scripts/consolidate.py <corpus>` (report) / `--apply-recalib` (write):

- **Confidence recalibration (deterministic, safe to auto-apply)**: `evidence` grade is
  derived from evidence, not hand-set. **high = a repeated pattern** (count≥3, direct,
  verbatim quote); mid = count≥2 or has quote; low = single unquoted sighting;
  hearsay/reference cap at mid. So a belief seen across many meetings _earns_ high, and a
  one-off stops overclaiming — accuracy compounds as the corpus grows.
- **Near-duplicate candidates** (same category, high content-word Jaccard w/ Korean josa
  stemming) → a REVIEW list. Merges are NOT auto-applied — judge semantically, then
  `merge_models(objpath, keep_id, drop_id)` (unions holders/related/quote, sums count,
  backdates first_seen, repoints references, records `merged_from`).
- **Flags**: orphans (no `related`, count 1 — likely needs linking or is noise), stale
  (`last_seen` old — answer these in past tense per the honesty rule), hearsay-graded-high.
- Run `--apply-recalib` every sync; do the dupe/flag review periodically (or when the
  model count jumps). First-run 2026-08: 226 models, 0 near-dupes (clean), 80 recalibrated.

**추출 전에 텍스트부터 고친다.** 대량 재추출(배치)이나 정기 위생 점검을 시작하기 전에
`lexicon.py <corpus> mine`을 한 번 돌려라 — 틀린 표기로 남아 있는 용어는 인용 접지
(`validate.py`)와 전문검색에서 모두 실패하고, 추출 에이전트에게도 다른 단어로 보인다.
교정을 적용했다면 **본문이 바뀌었으므로** Stage 5 체인(`build_index` → `build_db` →
`build_dossiers`)을 다시 돌린 뒤 추출을 시작한다. 이미 만들어진 `quote`는 교정 전
표기일 수 있는데, `validate.py`의 인용 접지는 STT 오차에 관대하므로 대개 통과한다 —
통과하지 못하면 그 인용을 실제 발화로 다시 맞춰라(사전이 아니라 인용이 틀린 것이다).

## v3 — shadows, common ground, and honesty about sources

Extract these alongside models (schema_version 3):

1. **evidence_type** (every model, required): `direct` (the person said it themselves) /
   `hearsay` (someone else described their thinking — cap evidence at `mid`, prefix desc with
   the interpreter: "X의 해석:") / `reference` (mentioned only as example — cap at `low`).
   Never let a hearsay item read as the person's own belief.
2. **traps** (top-level array): a trap is the shadow a model casts — the recurring cost it
   creates. `{who, model_id?, desc, state, evidence_type, source}` with state ∈
   미해결/자각 중/해소 중/화두 수령/해소됨. Only record traps grounded in the transcript:
   self-admission, a concrete incident, or a direct challenge by another speaker.
   "자각 중" requires the person's own acknowledgement.
3. **conflict_axes** (top-level array): when two people share an explicit axiom but split
   symmetrically on execution, record `{a, b, axis, shared_axiom, a_side, b_side, note}`
   in addition to (or instead of) a bare tension. The shared axiom is the most actionable
   part of a conflict — never lose it.
4. **playbook** (per person, when a pattern repeats ≥2×): 1–3 sentences of operating
   instruction — how to work with / persuade this person. Imperative form ("~하라"),
   not personality description.

## v4 — 대화 의도 (readings): what they wanted in THIS conversation

Models answer "what does this person believe?". `readings[]` answers the question the user
actually has after a meeting: **"그래서 저 사람이 나한테 원한 게 뭐였지?"** — the ask behind
the ask, the topic they steered around, the concession with a price tag. Full rules in
`assets/EXTRACTION.md` §7; the non-negotiables:

- **No textual signal → no reading.** `basis[]` must carry at least one of 반복 · 무응답 ·
  화제전환 · 선제언급 · 마무리발언 · 양보조건 · 되묻기 · 호칭변화, with the concrete detail
  (the count, the unanswered question) and a verbatim quote where one exists.
  validate.py grounds those quotes in the transcript exactly like model quotes.
- **`confidence` never exceeds `보통`**, and `surface` (what they said) is required next to
  `reading` (what you inferred) — renderers show both, always.
- **Extract readings for the owner too.** A request the user never answered, a question they
  never asked back — 유저가 놓친 것의 절반은 본인 쪽에 있다.
- **Every incremental run RE-CHECKS open readings first.** Before extracting new ones, take
  the `status: 추정` readings and look for confirmation or contradiction in the new
  transcripts; set `확인됨`/`빗나감` with the resolving meeting. This is not optional
  bookkeeping — it is the only thing that makes the layer honest, and validate.py reports
  the resulting **적중률**. If the hit rate goes bad, show fewer readings, not louder ones.
- Readings are per-meeting and stay per-meeting. If the same intent recurs across meetings
  and gets confirmed, that has become a **model** (or a `bets[]` entry) — promote it there
  and link with `related_models` instead of accumulating duplicate readings.

`build_db.py` stores them in `readings` + `reading_basis` (and, as of the same change,
`traps` + `conflict_axes`), so query mode can cite them with dates and signals.
`build_dossiers.py` renders them per person with ❓/✅/❌ and the person's hit rate.
