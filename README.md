# emojery-tlog-staging

A partial mirror of the Emojery transparency log of the staging deployment, `log-staging.emojery.app`. The log itself — entry bundles, hash tiles, ENROLL proofs and the current checkpoint — is at [`https://log-staging.emojery.app/g0/`](https://log-staging.emojery.app/g0/); this repository keeps the parts that need a shared, append-only history:

- `g<k>/anchors/` — every anchor: the log's checkpoint with its Sigstore Rekor entry, inclusion proof and shard checkpoint. Committed append-only, so every reader sees the same anchors.
- `index.json` — rewind records, if there ever are any.
- `jwks/<provider>/` — the sign-in providers' public keys, each committed the first time a verification run saw it in the provider's live key set; `jwksAdded` in that run's verdict line names the file.
- `verdicts/<YYYY-MM>.ndjson` — one line per verification run: verdict, origin, size, notes.
- `segments.json` — where each month's entries are archived (Zenodo, Internet Archive), once that archive exists.

A workflow in this repository runs [`emojery-verifier`](https://github.com/khasky/emojery-verifier) every 30 minutes and commits what changed (a run that repeats the previous verdict adds no line; the nightly full run always does); only that workflow writes here. The operator runs it, so this is a record, not an independent audit — run the verifier yourself (`npx @emojery/verifier --log log-staging.emojery.app`) for that.

## Reading the commit history

Each verification run that changes something is one commit by the workflow. The first line names the run's main event, led by an emoji; the body lists everything the commit holds (the verdict with the origin and size it was reached at, how many anchors and keys were added, whether `index.json` moved). When a run holds several events, the first line shows the highest in this table:

| Commit message | What it means |
| --- | --- |
| `❌ anchor conflict <origin> <size>` | the bucket serves an anchor that differs from the one this repository holds at the same size; the new one is kept beside it as `<size>.conflict-<sha256>.json` and the run fails |
| `❌ fail <origin> <size>` | the verifier found the log inconsistent; the notes in the verdict line say what |
| `🧹 new generation <origin>` | the first anchors of a new generation `g<k>`: the log was started over and `tree_size` restarted at 0 |
| `⚓ anchor <origin> <size>` | new anchors were copied; `<size>` is the newest one's tree size, and the verdict is pass |
| `⏳ anchor <origin> <size>` | new anchors were copied while the verdict is wait: a part of the log is not anchored or not checked yet |
| `🔐 add <n> jwks keys` | a sign-in provider's public key was archived the first time a run saw it |
| `🧭 update index` | `index.json` (the rewind records) changed |
| `✅ pass <origin> <size>` | only the verdict line, which differs from the previous one; the verdict is pass |
| `⏳ wait <origin> <size>` | only the verdict line, which differs from the previous one; the verdict is wait |
| `✅ full pass <origin> <size>` | the nightly run that replays the whole log; it commits its line every night |

A line ends in `(wait)` when the verdict is wait and the first line names another event. A quick run that repeats the previous verdict commits nothing.

The log is pseudonymous. Do not attempt to re-identify pseudonyms in this log or link them with other data about a person.

The data is licensed under [CC BY 4.0](LICENSE).
