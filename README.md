# Drawing Scale Preflight: a verified Knolo Knowledge Pack

A small, reusable knowledge image and exact-arithmetic tool for a common problem in architecture, engineering and design education: a drawing can fit on paper while being printed at the wrong scale. The pack distinguishes numerical fit, independent X/Y calibration, and unknown or invalid input. It does not modify any files, change printer settings or certify professional drawings. All examples are fictional.

## Original contribution (Lane 3)

- Original `skills/scale-preflight/SKILL.md` contains three source rules and worked examples. It was exported to `export/skills.v5` with Apache-2.0 licensing using Knolo Box. Only the public skill text was included; private memories, files and transcripts were not mounted.
- `preflight.py` computes exact rational results from a single explicitly millimetre-labelled JSON input. The tool checks sheet margins, nominal and actual extents, the physical calibration factors, effective scale and explicit tolerance. Missing or malformed values produce REVIEW, not an invented PASS.
- `test_preflight.py` contains 12 tests, including 320 calibration combinations, invalid inputs, exact fit and overflow, 1% boundaries, and anisotropic print expansion. No third-party live system is tested.
- `evidence/calibration.receipt.json` is a genuinely exported, caller-redacted local MCP search receipt. `receipt-verify.json` and `receipt-cite.json` are direct official CLI outputs. `rebuild-check.txt` demonstrates byte-identical independent rebuild; `replay-check.txt` documents a fresh local MCP query and independent verified receipt. Integrity and replay are not proof of the physical measurements or factual truth of input.

Pin:

- byteSha256: `030a2defc6456a8eed54dba5f6ee995598a645513f9629501d93aef93e53313b`
- stateRoot: `sha256-f9bc7c2ad8941a56c1f184ed28a675ffdf089fa90b4c725523842753dd739557`
- `receipt verify` reports `ok: true`, `integrity: record-and-replay`, `decision: allow`, `redactedCaller: true`.
- `receipt cite` bundleSha256: `sha256-0896027b1b2460a4a0c4cc648841a6dc9d669e8e35b37cdc75c1805b95dcff1b`.

## Download and source layout

The complete, unmodified source tree is in [Drawing_Scale_Preflight_Knolo_V2.zip](Drawing_Scale_Preflight_Knolo_V2.zip). Extract it to a clean folder before running the commands below. For convenience, this repository also exposes the pinned Knowledge Image, policy, receipt, verify/cite JSON, exact test and replay logs, and both calibration PDFs as individual files; they are exact copies of the corresponding archive files.

## Reproduce

In the extracted archive folder: requires Python 3 (standard library only), Node.js and npm. Dependencies are pinned in the lockfile. Install with `npm ci --ignore-scripts --no-audit --no-fund`. Then:

```sh
python -m unittest -v test_preflight.py
python preflight.py fixtures/pass.json
python preflight.py fixtures/shrunk.json
bash reproduce.sh
bash replay_query.sh
```

The PASS fixture models a 10,000 × 6,000 mm drawing at 1:50; the nominal view is 200 × 120 mm. The second fixture's measured 95 mm bars on a nominal 100 mm calibration test fail the chosen 1% tolerance; the true effective denominator is 1000/19. The exact fraction avoids silent rounding. Inputs are synthetic; the user must supply measurements from their actual print. Tolerance is user-declared, not a legal or technical standard.

The public pack follows the official Knolo [pack-share-mount guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md) and [portable receipt workflow](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md), without copying their example content. Tested with CLI 6.2.11, Box 0.1.4, MCP 0.2.7, Core 6.2.8.

AI disclosure: an OpenAI ChatGPT agent prepared the original knowledge text, implementation, fixtures and tests under the human entrant's authorization. The entrant is the person who submits and confirms the open-source license. Original contribution files are available under Apache-2.0. Third-party dependencies have their own licenses.

## Printable calibration reference
The optional `calibration/Calibration_A4_EN.pdf` and `calibration/Calibration_A4_ES.pdf` are original bilingual A4 reference sheets with vector 100 mm horizontal and vertical rulers (verified by reopening each PDF and measuring rendered vector endpoints within 0.002 mm). Print at actual size (100%, not fit-to-page), physically measure the two tick-centre distances, and enter both readings in millimetres into the checker. This is an input aid, not certification of the physical printer. The optional generator `calibration/make_calibration.py` uses ReportLab, PyMuPDF, and DejaVu Sans fonts at standard Linux paths; the checker itself does not require those dependencies. These supplementary PDFs are outside the Knowledge Image, leaving its pin and verified receipt unchanged.
