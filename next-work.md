# Next work

Status: working plan agreed with the owner, 2026-12-13. Follow it in order.
Every step that changes the repository, chooses a model or a voice, or adds a
dependency needs the owner's approval first (`AGENTS.md`, rule 7). Results
from the workstation are recorded here as they arrive.

## Reference workstation (done)

- Ubuntu 26.04 LTS on the 2 TB WD SSD; Windows 11 stays on the Samsung SSD.
- NVIDIA GeForce RTX 4080, 16 GB; driver 620.73.04, CUDA 13.5.
- Ollama 0.40.21 (Jev-style `/v1/systemone` supported).
- Repository at `~/Projects/RaceEngineer`; experiments outside it in
  `~/Projects/re-voci`.
- 113 offline tests pass on Python 3.14.
- First live engineer line: `qwen3.5:4b` answered in 0.25 s warm and was
  accepted. A cold model missed the 1 s deadline and the radio stayed silent.

## Before every test or race

The owner's programming model (`qwen4:35b-a3b` on Magnitude) shares the GPU.
Unload it first, then check `nvidia-smi` and `ollama ps`: a busy GPU makes the
engineer late or silent and falsifies measurements. The startup self-check
should later detect this and warn the driver.

## 1. Evaluation harness measures models as the radio uses them

Done: the harness sends `"think": false`, like the radio, so reasoning
models are measured on their answer.

## 2. A rejected line must not leave the driver hanging

Owner decision (2026-12-13): while driving, the engineer must not get stuck.
When Istinto rejects the voice's line, a default line for that event airs at
once, and the rejection is logged with its reason (for example "invented a
corner" or "too long") so the cause can be found and fixed later.

The default line airs in all three cases: a rejected line, a model that is
down, and a missed deadline. Every case is logged with its reason. If the
speech output itself fails, the radio is still silent.

This changes the 2026-10-27 decision (no canned line on air), so it needs a
journal entry first.

Work: journal entry, `docs/DECISION_MODEL.md`, a reason from
`grounded_or_reject` and the output filters, a rejection log, the default
line per event type, `demo.py` changes, and tests.

## 3. PS5 telemetry from the games

- F1 25: official UDP output (in-game Telemetry settings: UDP on, the PC's
  IPv4 address, port 20777, format 2025). First check on Linux with the
  existing probe:
  `PYTHONPATH=src python3 -m raceengineer.demo --source udp --port 20777 --count 20`
- Gran Turismo 7: the PC must send a heartbeat to the PS5 and decrypt the
  replies (community-documented protocol). The probe does not do this yet;
  it needs new code after the F1 check, and GT7's terms of use must be
  reviewed before an adapter is adopted.
- Other PS5 titles: check which ones publish telemetry before planning them.
- `docs/PS5_TELEMETRY_FIELD_TEST.md` is written for Windows; add the Linux
  steps when the F1 check has run.

## 4. Keep models loaded during a session

- Send `keep_alive` so Ollama does not unload the voice and Istinto between
  calls.
- The startup self-check preloads both models before the session.

## 5. Voices (owner chooses by ear)

Free candidates, Italian and English samples with pit-wall sentences:

| Voice | Licence | Notes |
| --- | --- | --- |
| Kokoro (82M) | Apache-2.0 | light, CPU or GPU; Italian `if_sara`, `im_nicola` |
| Qwen3-TTS (0.6B / 1.7B) | Apache-2.0 | expected best quality; GPU 6–8 GB |
| Piper `it_IT-serena` | CC-BY-4.0 | lightest; already supported |

Measure generation time and VRAM for each. Voxtral TTS is excluded
(non-commercial licence).

## 6. The engineer's voice model

Candidates (skip any tag Ollama does not have):

| Model | Approx. VRAM |
| --- | --- |
| `qwen3.5:4b` | 3 GB (baseline) |
| `gemma3:12b` | 8 GB |
| `qwen3:14b` | 9 GB |
| `gpt-oss:20b` | 13 GB |
| `mistral-small3.2:24b` | 15 GB |

For each:

```bash
python3 tools/eval_models.py --backend ollama --model NAME \
  --output-json ~/Projects/re-voci/eval_NAME.json
```

Record accuracy and latency p50, p95, and max. Remember that the 16 GB are
shared with Istinto, speech recognition, and TTS.

Engine comparison: run the same small model on Ollama and on Magnitude
(Apache-2.0, OpenAI-compatible API) with the same prompts. Its speed claims
are its own and unverified. RaceEngineer speaks Ollama's API, so an adapter is
worth writing only if the gain is clear on this GPU.

## 7. Private style test (owner judges)

About ten race situations, kept in a private file outside the repository,
answered by each candidate. The owner reads them and chooses the engineer
that sounds right. The style reference stays private and is never named in
the repository.

## 8. Train the engineer's style (optional)

Soup (Apache-2.0) fine-tunes an existing model on the local GPU and exports it
to Ollama. Its guide lists models up to about 14B for 16 GB. Use it only after
the voice model is chosen, because changing the model means training again.

- It teaches how the engineer speaks. Facts still come from telemetry and
  rules, and the driver's memory stays in the data matrix.
- Lines the owner approves or corrects in step 7 become the first examples.
  Write our own examples; do not copy real team-radio transcripts.
- Keep a trained version only if it beats the original in the evaluation
  harness and in the owner's judgement.
- Install it outside the repository, never as a RaceEngineer dependency.

## 9. Istinto on a Jev-style decision model

- Ollama candidates: `tev1:0.8b`, `tev1`, and `nimble`; confirm licences.
- Kev candidates: Kev-0.8B and Kev-4B (Apache-2.0, open weights, calibrated
  probabilities, trainable on our own race questions). Kev runs its own local
  server with the same `/v1/systemone` format. Kev-9B is not expected to fit
  beside the voice; Kev-27B does not fit.
- The harness uses one address for voice and decisions. Add a separate
  `--decision-url` before measuring Kev.
- Measure all of them with `--decision-api systemone`.
- Then answer `decision.py`'s questions through `/v1/systemone`.

## 10. English as a second engineer language

New requirement: journal entry, then English prompt, output filters, and
evaluation cases.

## 11. Driver speech recognition

Whisper large-v3-turbo (MIT) for Italian and English. Waits for the physical
push-to-talk button (hardware not chosen).

## 12. Combined load benchmark

Everything that shares the GPU runs together (voice, Istinto, speech
recognition, TTS), measuring VRAM, CPU, and the 1, 3, and 6 second deadlines
(`ROADMAP.md`, phase 4).

## 13. OpenJarvis, outside the race (optional)

Apache-2.0 local-first agent framework from Stanford. Never in the radio
path and never a RaceEngineer dependency. Separate install in
`~/Projects/OpenJarvis` after the voice model is chosen. First prototype: a
post-session debrief from a JSONL recording. Code execution agents and
account connections stay off unless the owner asks.
