# Stage Agents & Planner Overview

This page summarizes the changes introduced on the stage-agent/planner branch so teammates can understand the new workflow without reading every commit. It covers:

1. How stage agents map to the existing Zyra stages
2. The new `zyra plan` capabilities (reasoning trace, suggestions, clarifications)
3. Value Engine suggestions and how they influence the manifest
4. Running the generated plan with `zyra swarm`

## Stage Agents at a Glance

Each Zyra workflow stage now corresponds to a **stage agent** with a normalized spec:

| Stage      | Purpose                                         | Implementation Notes                               |
|------------|-------------------------------------------------|----------------------------------------------------|
| acquire    | Fetch/source data (HTTP, FTP, S3, etc.)         | CLI agent (`zyra acquire …`)                       |
| process    | Transform/clean data (scan-frames, pad-missing) | CLI agent                                          |
| simulate   | Skeleton mock (emits placeholder ensemble)      | Mock agent (ready for future simulation logic)     |
| decide     | Skeleton mock (scores/optimizes results)        | Mock agent (ensures DAG coverage)                  |
| visualize  | Render plots/animations                         | CLI agent (e.g., `compose-video`)                  |
| narrate    | Narration/summary                               | Proposal → CLI (LLM-backed)                        |
| verify     | Quality/completeness checks                     | CLI agent (`verify evaluate`)                      |
| export     | Save or disseminate artifacts                   | CLI agent (`decimate local`, `export s3`, etc.)    |

When you run `zyra swarm`, the orchestrator resolves each spec into an agent, honors `depends_on`, and executes the DAG with optional parallelism.

## Planner Enhancements

`poetry run zyra plan --intent "<request>" --output plan.json --verbose` now:

- Emits a reasoning trace explaining why each stage was selected
- Prompts for missing arguments (e.g., FTP path, pad-missing fill mode)
- Invokes the **Value Engine** to suggest optional stages (narrate summaries, verification checks, retry logic). Suggestions can be accepted interactively.
- Automatically materializes verify stages when `scan-frames` detects missing or duplicate timestamps, wiring `verify evaluate --metric completeness --input <frames_meta>` into the manifest.

### Example Plan Intent

```bash
poetry run zyra plan \
  --intent "Download the last year of Weekly Drought Risk PNG frames from FTP, fill missing frames, compose an MP4 animation, and save to disk." \
  --output plan.json --verbose
```

**What to expect:**

- Verbose output logs the planner/LLM reasoning, clarification prompts, and suggestions.
- `plan.json` contains agents for `fetch_frames`, `scan_frames`, `pad_missing`, `compose_animation`, `save_local`, `verify_animation`, and `narrate_animation`.
- The Value Engine typically suggests adding narration and verification stages; accepting the narrate suggestion inserts a second proposal agent (e.g., `narrate_1`) with a specific intent like “Describe spatial patterns.”
- `plan_summary` now lists human-readable justifications for each agent (helpful downstream and for provenance).

## Value Engine Suggestions

The Value Engine inspects the manifest + semantic intent tags and offers low-cost augmentations (narration, verification, logging, etc.). Key upgrades in this branch:

- Suggestions include `intent_text` so accepted items append context back into the manifest intent.
- Verify suggestions can carry concrete `agent_template` payloads (e.g., `verify evaluate --metric completeness --input data/frames_meta.json`) so the planner inserts runnable agents rather than proposals.
- Accepted suggestions are recorded under `accepted_suggestions`; unaccepted ones remain in `suggestions` for reference.

## Running the Plan with `zyra swarm`

```
poetry run zyra swarm \
  --plan plan.json \
  --memory run.db \
  --log-events \
  --parallel \
  --provider ollama --model gemma --base-url http://host.docker.internal:11434
```

**Highlights:**

- `--memory run.db` records provenance (agent stats, verify/narrate results). Use `--dump-memory run.db` to inspect past runs.
- `--log-events` prints a stream like `[event agent_verify_result] agent=verify_animation stage=verify verdict=passed …`.
- `--parallel/--no-parallel` toggles concurrency (defaults to auto). `--agents simulate,decide,narrate` runs a subset if you need to focus on specific stages.
- `--provider/--model/--base-url` let you override the LLM client without editing `.env`; the planner and Value Engine honor the same settings.

### Sample Output (truncated)

```
[event run_started] {"agent_count": 8, ...}
[event agent_started] {"agent": "fetch_frames", "stage": "acquire"}
...
[event agent_verify_result] agent=verify_animation stage=verify verdict=passed metric=completeness message=verify evaluate: completeness PASSED - all frames present
[event agent_completed] {"agent": "narrate_animation", "role": "narrate", "duration_ms": 15957}
[event run_completed] agent_count=8 errors=0 failed=0 proposals=narrate_1:swarm, narrate_animation:swarm
```

The narrate stages receive enriched inputs (plan summary, frames metadata, verify results) so `narrative_summary.yaml` references missing weeks, sample frames, and completeness verdicts instead of just codec info.

## Sample Manifests

- `samples/swarm/mock_basic.yaml`: Minimal simulate → narrate DAG (mock outputs).
- `samples/swarm/drought_animation.yaml`: Full drought pipeline (FTP download, pad-missing, compose-video, narrate, verify, save).
- `samples/swarm/simulate_decide.yaml` *(new)*: Chains simulate → decide → narrate to exercise the skeleton stages without real data.

Use `poetry run zyra swarm --plan samples/swarm/simulate_decide.yaml --dry-run` to verify the mock pipeline works end-to-end.


