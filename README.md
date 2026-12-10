# emojery-tlog-staging

A partial mirror of the Emojery transparency log of the staging deployment, `log-staging.emojery.app`. The log itself — entry bundles, hash tiles, ENROLL proofs and the current checkpoint — is at [`https://log-staging.emojery.app/g0/`](https://log-staging.emojery.app/g0/); this repository keeps the parts that need a shared, append-only history:

- `g<k>/anchors/` — every anchor: the log's checkpoint with its Sigstore Rekor entry, inclusion proof and shard checkpoint. Committed append-only, so every reader sees the same anchors.
- `index.json` — rewind records, if there ever are any.
- `jwks/<provider>/` — the sign-in providers' public keys, each committed the first time a verification run saw it in the provider's live key set; `jwksAdded` in that run's verdict line names the file.
- `verdicts/<YYYY-MM>.ndjson` — one line per verification run: verdict, origin, size, notes.
- `segments.json` — where each month's entries are archived (Zenodo, Internet Archive), once that archive exists.

A workflow in this repository runs [`emojery-verifier`](https://github.com/khasky/emojery-verifier) every 30 minutes and commits what changed (a run that repeats the previous verdict adds no line; the nightly full run always does); only that workflow writes here. The operator runs it, so this is a record, not an independent audit — run the verifier yourself (`npx @emojery/verifier --log log-staging.emojery.app`) for that.

## Reading the commit history

Each commit is one verification run that changed something here, written by the workflow. The first line says what happened, in plain words, with the number of log entries it concerns; a second paragraph appears only when the run did more than that line says. Three terms:

- **entry**: one record in the log: a vote, an account's sign-up, a revocation. The count only grows.
- **timestamp in Rekor**: an anchor. The log's signed summary (its checkpoint) at that many entries, recorded in [Sigstore Rekor](https://docs.sigstore.dev/logging/overview/), a public log Emojery does not run. Once it is there, the log cannot later show a different history up to that point without the change being visible.
- **generation**: the log's numbering run. It starts at 0; an operator restart (rare, and recorded in `index.json`) opens the next one and starts the count over.

| First line | What it means |
| --- | --- |
| `✅ Verified 163 entries` | the check passed at that size; only the result line in `verdicts/` was added |
| `⚓ Timestamped the log at 163 entries in Rekor` | a new anchor was copied here, and the check passed |
| `🔍 Nightly full check: all 163 entries replayed and verified` | the once-a-night run that re-reads every entry from the start; it always commits |
| `🔐 Saved 1 new sign-in provider key` | a public key of a sign-in provider (Google, Apple, ...) was archived the first time a run saw it, so old sign-ups stay checkable after the provider rotates it |
| `🌱 Log started: first timestamp in Rekor at 3 entries` | the first anchor of the log |
| `🧹 Log restarted as generation 1` | the first anchor of a new generation |
| `🧭 Updated the record of log restarts (index.json)` | `index.json` changed |
| `⏳ Check waiting at 163 entries: ...` | the newest part is not timestamped yet, or the log was out of reach; the next run retries |
| `❌ Check failed at 163 entries: ...` | the log is inconsistent; the notes in that run's line in `verdicts/` say what |
| `❌ Anchor conflict at 163 entries: ...` | the log served an anchor that differs from the one already recorded here; the new one is kept beside it as `<size>.conflict-<sha256>.json` and the run fails |

A line ending in `(check waiting)` names another event while the check itself is waiting. `(generation 2)` after the count names a generation past the first. Commits before 2026-12-10 use an older, terser form (`✅ pass log-staging.emojery.app/g0 162`, `⚓ anchor log-staging.emojery.app/g0 162`); they mean the same events.

The log is pseudonymous. Do not attempt to re-identify pseudonyms in this log or link them with other data about a person.

The data is licensed under [CC BY 4.0](LICENSE).
