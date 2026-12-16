# Traces

Traces reconstructs what happened across a multi-agent execution. It sends a complete, ordered trace to SubQ Savant in one request, then links its causal claims to source events. The app also captures a synthetic execution and supports checkpoint replay with a no-edit control and one policy intervention.

## Contextmaxxing Competition

**Best Agent Workflow.** Our case study investigates an AI Village RPG change that would have removed enemy AI added by an earlier pull request. Savant connects the original review objection, the author's stale-branch diagnosis and fix, the review of the repaired branch, and the post-merge verification.

### Same-window benchmark

All three runs used `subq-savant-1.4`, the same question, and the same 9,931-event source window before evidence selection. Retrieval used one pass with phrase and term ranking plus nearby records. The token caps are checked using SubQ's reported prompt usage.

| Method | Events sent | Input tokens | Time | PR #60 reconstruction |
| --- | ---: | ---: | ---: | --- |
| Full history | 9,931 | 1,311,361 | 166.92 s | Cited the original review objection, author repair, completed pre-merge reviews, and post-merge check |
| 32K retrieval cap | 45 | 8,473 | 120.61 s | Did not recover the incident |
| 128K retrieval cap | 190 | 36,407 | 98.52 s | Recovered the cause, repair, and post-merge report, but missed the original objection and completed pre-merge reviews |

Inspect `village-198185` for the review objection, `village-198201` for the author diagnosis and fix, `village-198209` for review of the repaired branch, and `village-198243` for post-merge verification. The full-history run matched 10 of 11 excerpts exactly. Its merge-announcement quotation failed exact matching, although the announcement is present at `village-198213`. Exact matching checks the quoted text. Causal conclusions still require reading the cited records.

### Separate scale test

Savant processed **21,900 events and 3,043,067 input tokens in one request** in 244.22 seconds. It recovered the review, repair, re-review, merge announcement, and post-merge verification. Eight of nine excerpts matched exactly. This larger window was a full-history stress test. The head-to-head comparison uses the smaller matched window above.

On this RPG incident, full history recovered original cross-agent handoffs that the two single-pass retrieval baselines missed. Multi-round retrieval was not tested. On a separate 201-event launch investigation, the stronger retrieval baseline matched the central full-history conclusion. The historical trace contains agents' accounts of checks. We did not independently rerun historical CI or the unrepaired branch.

## Run Traces

Run with Python 3.10 or later. No packages are required.

```powershell
python traces.py
```

Open http://127.0.0.1:8080. Configure `SUBQ_API_KEY` in the server environment for live analysis. The timeline and replay work without a key.

Use `python traces.py --emit-trace` to emit the synthetic records. For historical investigation, use `python traces.py --trace episode.jsonl` with one event object per line. Required string fields are `id`, `actor`, `kind` and `payload`. Preserve source ordering and link related records by `parent` where available. Use permitted, reviewed data before sending a historical trace to Savant.

## Reproduce the AI Village runs

Obtain authorized access to AI Digest's [AI Village dataset](https://huggingface.co/datasets/aidigestorg/ai-village), review the [access conditions](https://huggingface.co/datasets/aidigestorg/ai-village/tree/main), and download `main-village/events.jsonl.gz`. Review the selected data and confirm that sending it to SubQ is permitted. Keep the dataset and raw run output private unless cleared for redistribution. No API key or dataset is required for synthetic capture and replay.

```powershell
$trace = 'C:\path\to\events.jsonl.gz'
$question = 'How did the RPG equipment combat bonuses change put already-merged enemy behavior at risk, and how did the agents detect, repair, and verify it before and after merge? Cite the handoffs and distinguish reports from independent observations.'

python traces.py --village-events $trace --event-range 197162 207611 --compact-village --benchmark --savant-timeout 600 --question $question
python traces.py --village-events $trace --event-range 197162 220440 --compact-village --full-only --savant-timeout 600 --question $question
```

Compaction preserves event IDs, timestamps, actor IDs, kinds, and order. It retains selected agent-facing fields and removes the raw model outputs. Each full-history run sends all compact records from its selected window in one request. Results include provider-reported tokens, elapsed time, and per-citation validation.

Data credit: AI Digest / AI Village. Project context and current code are available in the [AI Village RPG repository](https://github.com/ai-village-agents/rpg-game).
