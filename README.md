# Korean MSK STT Study

[한국어](README.ko.md) · **English**

A research protocol, blank forms, comparison code, and aggregate results for one question: **when Korean musculoskeletal physical-therapy consultations are transcribed by speech recognition, is clinically important information preserved — and how much does a therapist have to edit?**

**Status: public-corpus comparison of 1,800 sentences complete / clinical pilot not recruiting.** This is not an IRB approval, contains no patient recordings, and does not establish the clinical safety of any product or model. It is not a published paper.

---

## Headline result (public corpus, 1,800 sentences)

From [`results/2026-11-18-expanded/`](results/2026-11-18-expanded/README.md), executed 2026-11-18 KST:

| Metric | GPT-Transcribe | Qwen3-ASR 1.7B |
|---|---:|---:|
| Overall CER | 2.85% (744/26,065 chars) | **2.52%** (658/26,065 chars) |
| Normalized exact match | 1391/1,800 (77.28%) | 1409/1,800 (78.28%) |
| CER, `staff`-labelled items | 2.70% | 1.87% |
| CER, `patient`-labelled items | **3.08%** | 3.45% |
| Designated clinical term-string errors | 33/699 (4.72%) | **18/699** (2.58%) |
| Technical failures | 0/1,800 | 0/1,800 |

Two things this table is *not*: CER is character edit distance after removing spacing and punctuation, not semantic accuracy; and the designated term strings are 699 occurrences of 25 pre-fixed lexicon types — not a measure of clinical meaning errors, laterality mistakes, or safety. The rank order between models flips by speaker role, which is why the aggregate CER is not the whole story.

Paired difference (GPT − Qwen) on the common success set is **+0.330%p**, with a resampling range of +0.066 to +0.599%p (2,000 resamples over identical reference-string groups, seed 20261117). That is a sensitivity analysis conditional on the observed corpus, not a population confidence interval, and no p-value is computed.

A separate serial run on 120 items measured median request time of **0.961 s** (GPT API) vs **2.808 s** (resident Qwen), with different measurement boundaries — see the results README before quoting latency.

## The 36-sentence pilot and its GPU rerun

[`results/2026-11-16/`](results/2026-11-16/README.md) re-ran five models across seven conditions on 36 sentences (149.04 s of audio, 504 normalized reference characters), all exiting 0. CER and exact-match counts reproduced the earlier aggregate in 7/7 conditions; speed and memory did not.

| Model | VAD | CER | Exact match | Speed (× realtime) |
|---|---|---:|---:|---:|
| Whisper large-v3 | off | 12.70% | 27/36 | 4.23× |
| Whisper large-v3 | on | 11.11% | 29/36 | 4.31× |
| Whisper large-v3-turbo | off | 1.98% | 28/36 | 9.83× |
| Whisper large-v3-turbo | on | 2.78% | 27/36 | 8.97× |
| Qwen3-ASR 0.6B | not controlled | 1.98% | 31/36 | 1.64× |
| Qwen3-ASR 1.7B | not controlled | 1.19% | 32/36 | 1.82× |
| Nemotron 3.5 ASR 0.6B | not controlled | 11.11% | 14/36 | 1.39× |

`patient` / `staff` are groups from the input file names, not verified identities and not a claim of clinical representativeness. This 36-pair pilot and the planned 40-consultation pilot are separate things.

Two more same-audio comparisons, both on the 36 pairs:

- **GPT-Transcribe vs Qwen 1.7B** ([`results/2026-11-17-gpt-transcribe/`](results/2026-11-17-gpt-transcribe/README.md)): CER 1.19% (6/504 chars) for both; designated term errors GPT 2/37 vs Qwen 0/37; median request 1.07 s (API) vs 3.00 s (resident Qwen). Warm-up was separated; call location and network differ, so this is not a pure compute comparison.
- **`whisper-1` API vs Qwen 1.7B** ([`results/2026-11-17-api-comparison/`](results/2026-11-17-api-comparison/README.md)): CER 3.17% (16/504) for the API vs 1.19% (6/504) for Qwen; term errors 5/37 vs 0/37.

## What is in this repository

| Path | What it is |
|---|---|
| [`docs/protocol.md`](docs/protocol.md) | Prospective paired-comparison study protocol v0.1: background, hypotheses, design, recording, raters, error definitions, editing time, sample-size plan, statistics, ethics |
| [`docs/publication-plan-v0.2.md`](docs/publication-plan-v0.2.md) | Publication-scale plan, separating the public-corpus technical evaluation from the later real-consultation study |
| [`docs/benchmark-method.md`](docs/benchmark-method.md) | Scope and operation of the comparison code (what is reconstructed, what is verified) |
| [`docs/expanded-benchmark-method.md`](docs/expanded-benchmark-method.md) | Fixed-sample expanded run: selection, byte-level audio verification, resumable serial execution, paired aggregation |
| [`docs/reference-review.md`](docs/reference-review.md) | Local tool for reviewing reference transcripts against the original audio (300 items) |
| [`docs/review-release-governance.md`](docs/review-release-governance.md) | Two-reviewer QA, rights/consent checks, and the gate that blocks external review or model reuse before approval |
| [`docs/reference-rescoring.md`](docs/reference-rescoring.md) | Rescoring existing outputs against corrected references and emitting paper tables (CSV/Markdown/LaTeX) |
| [`docs/forms/`](docs/forms/) | Participant information, recording consent, and evaluation forms — **unapproved drafts** |
| [`templates/`](templates/) | Blank CSV record sheets and an annotation dictionary (no filled participant data) |
| [`scripts/`](scripts/) | Benchmark, corpus preparation, metrics, term lexicon, manifest/sealing, API comparison, review app, sample-size planner |
| [`results/`](results/) | Aggregate results and execution evidence, dated per run |
| [`review_ui/`](review_ui/) | Browser UI for the local reference review |
| [`tests/`](tests/) | Synthetic-fixture unit tests |

## Running the code

Requires Python 3.12 (the version the tests were run on) on a POSIX system (`fcntl` is used for the existing GPU lock) and no third-party packages — the test suite, aggregation, and the sample-size planner are standard library only. The scripts print JSON, and private inputs/outputs must stay outside the repository (`.gitignore` covers `private-data/`, `private-runs/`, `data/`, `raw/`, `recordings/`, model weights, and media).

```bash
python3 -B -m unittest discover -s tests -v      # 56 tests, synthetic fixtures only
python3 -B scripts/sample_size_plan.py           # hypothetical assumptions → results/sample_size_scenarios.csv
python3 -B scripts/benchmark.py --help
python3 -B scripts/check_publication.py          # pre-publication pattern scan; not proof that PHI is absent
```

ASR inference needs your own model-specific environment and local weights; **this repository does not install packages or download models automatically**. A single condition:

```bash
python3 -B scripts/benchmark.py \
  --data /path/to/authorized/wav_txt_pairs \
  --model /path/to/local/whisper-large-v3 \
  --family whisper --label whisper-large-v3-vad --vad \
  --out /path/to/private/run.json --device cuda
```

Seven-condition serial suites go through `scripts/run_suite.py`, which uses the existing GPU lock and writes resumable manifests; `scripts/run_expanded.py` runs the fixed expanded sample. The OpenAI path (`scripts/compare_api.py`) only calls a paid API when the audio-rights approval flag and an approved-process key are both present.

Reference review UI (loopback only, model-blind):

```bash
python3 -B scripts/review_app.py --manifest <manifest> --expected-manifest-sha256 <sha> \
  --audio-root <private dir> --db <private db> --reviewer r1
```

## Method in one paragraph

Pick a fixed sample, verify the audio bytes are identical across models, run every model on the same items serially with resumable state, then aggregate paired differences. Terms are scored against a pre-fixed lexicon (25 types) before any output is inspected, so the term metric cannot be tuned to the results. Historical reconstructed aggregates are kept separate from newly executed runs — anything reported here states which it is, and the execution manifests (input digests, code/weight hashes, timestamps) are committed so a reader can check.

## Public scope

**Included:** protocol drafts, public literature links, blank forms, aggregate numbers, measurement method and code, synthetic tests.

**Excluded:** original audio/video, raw transcripts, per-consultation results, signed consent forms, patient/therapist identifiers, private Drive or operations URLs, credentials and internal endpoints, model weights. Test fixtures are synthesized at test time and contain no real recordings.

`.gitignore` and [`scripts/check_publication.py`](scripts/check_publication.py) catch some patterns only; they do not guarantee that no personal data is present. Files are selected explicitly before publication and their content is reviewed.

## Rights, licensing, and citation

- **Code** (`scripts/`, `tests/`, `review_ui/`, and the root helpers) is released under the **MIT license** — see [`LICENSE`](LICENSE).
- **Research materials** — the protocol, participant information, consent drafts, forms, and aggregate results under `docs/`, `templates/`, and `results/` — are **not licensed for reuse**. They are published for reading and citation; reusing a consent or participant-information draft without institutional review is exactly what this repository warns against. Cite them via [`CITATION.cff`](CITATION.cff) instead.
- Rights in the underlying datasets, models, packages, and literature stay with their authors and their terms. This repository is not an IRB approval or a data-use permission.
- The citation entry does not imply publication in a journal.

## Caveats worth reading before citing anything here

- The 1,800-sentence corpus is public medical speech (AI Hub sample), not real MSK consultations; independent speaker/session counts are unknown.
- Reference transcripts were not independently verified against the audio for the full 1,800, and the 300-item review and 699-string context review have blank, pre-committed evaluation sheets with no judgments filled in.
- No clinical-meaning error rate, laterality, negation, or numeric accuracy is measured anywhere in this repository.
- **The clinical pilot has not started.** Recruiting, consent, IRB approval, independent raters, and the 40-consultation pilot — and any sample size derived from it — are future work, and the consent documents are drafts until institution-specific details are fixed and reviewed.
