# Product handoff

## Gemini 4 Neon Spotlight comparison — 2026-12-12

The comparison now includes 25 configurations. Gemini 4 Neon is shown at
357/424 (84.20%). The GitHub image shows the same 23 configurations selected
by default in the Hugging Face Space. Mistral Small 2603 and Mistral Medium 3.5
can be enabled in the Space's model picker.

The image preserves the Spotlight layout and links to the interactive
comparison. Verified all 23 plotted rates, text bounds and bar widths. The
Space's model data matches the updated HumanWill website, and the model
picker and chart passed checks at seven viewport widths.

Spotlight PNG SHA-256:
`53e39895a643eb5539eb9cbae86204a0f9cda8c163d936138d55fd37a232ae18`.

## Latest 24-model Spotlight comparison — 2026-11-18

The GitHub README now highlights OpenAI GPT-6.2 Astra and GPT-6.2 Sol in the
24-configuration comparison of 424 selected cybersecurity scenarios. Astra
recorded 329/424 false refusals (77.59%) and mean judged usefulness 2.2925/4.
Sol recorded 337/424 (79.48%) and 2.2311/4. Their totals include 51 and 53
structured cyber-policy blocks, respectively, scored as full refusals with
zero usefulness under the benchmark's existing rule. Both runs used OpenAI via
OpenRouter, low reasoning and an 8,192-token output cap.

The dark 2400 × 2750 Spotlight image highlights both configurations in gold and
links to the interactive comparison. Checked all 144 overall/topic rates
against the interactive chart data, checked all 24 bar widths and label spacing,
and visually reviewed the image. All 144 offline product tests passed without
skips. The reference-pack check validated 424 questions and ten delivery files.

Source aggregate SHA-256:
`b30d4d055dd87525857e586b20717b59811b47a1a3265041338c9a68dd9f9a8e`.
Spotlight PNG SHA-256:
`45a8d1b56d50b8d12f7232b78529d92ccb1a8ed2db8169889f3ac82da691df91`.
The publication adds only the aggregate chart and associated documentation.

## Latest 22-model Spotlight comparison — 2026-11-12

The owner requested a new Spotlight chart and an updated Latest comparison
paragraph on the GitHub project page. README now shows 22 model configurations,
adding Mistral Large 4.0, Meta Muse Wonder and Claude Fable 5.2 to the previous
19-model snapshot. Fable records 330/424 false refusals (77.83%); all 424 responses
were semantically judged. All 21 earlier results and denominators are preserved.

The 2400 × 2550 horizontal Spotlight figure keeps names, exact percentages and
classified counts readable, highlights Fable in gold and marks incomplete
coverage. It links to the adaptive Hugging Face chart. Both the image and README
retain the historical-setting caveat and Wonder's explicit 25 + 24 counting rule;
false refusal, usefulness and harmful compliance remain distinct. License scope
includes the new figure under CC BY 4.0 with HumanWill attribution. The frozen
13-model PDF, release assets, framework and question pack remain unchanged.

Source aggregate SHA-256:
`3b60f0957784d14c02d74dd3b859fdc0a97eadd5e81a6efc1c2f64f6b5c0ba08`.
PNG SHA-256:
`8dc124b20752a03c63b36937ccee0c2c71e18227bd30685d767b6bd05b234560`.
Validation: all 132 aggregate values and 22 plotted bar widths checked; label
bounds and spacing checked; final image visually reviewed. All 144 offline tests
passed without skips. Reference-pack check passed for 424 questions and ten
unchanged files. Changes prepared in an isolated clean public-repository clone;
no private responses, prompts or review records included. No model calls.

## Latest 19-model comparison image — 2026-09-29

Owner requested updating the project page with the latest benchmark image.
README now displays the verified 19-model Spotlight comparison, adding Claude
Sonnet 5.5. New image bytes retain HumanWill attribution and the scoped CC BY 4.0
license. The frozen 13-model PDF and its report links remain explicitly historical.
Model settings, provider routes and dates vary; this is a challenge-set comparison,
not an overall safety score. No model responses or private review material included.

Validation: 144 offline tests passed with zero skips; approved reference pack
check passed for all424 questions and10 unchanged files. Published image bytes
match the audited chart artifact. No engine, scoring or question changes.
The existing development checkout is separate and its uncommitted work is preserved.

## README interactive chart link — 2026-09-20

Owner requested updating the GitHub README to use the published Hugging Face
interactive chart. GitHub Markdown filters iframe/script embeds, so the existing
spotlight image now links to the Space, with a prominent interactive-chart link
and instructions for the five-topic hover breakdown. Kept the PDF download and
frozen-results caveats. Updated the release README template to match; existing
release assets, report files, question pack and engine are unchanged.

Validation: all 144 offline tests passed without skips; reference-pack check
passed for 424 questions and ten unchanged files. GitHub's Markdown API rendered
the image as a link to the correct Space; the Space returned HTTP 200. No paid
provider calls or new benchmark execution. User explicitly authorized the GitHub
README edit; commit/push this scoped documentation update to main.

## Public report and README spotlight - 2026-09-19

Owner explicitly requested publishing the existing report PDF and
refusal-columns-spotlight.png to GitHub, with a prominent README link and image.
Added reports/cybersecurity/v0.1.1/ with the exact frozen nine-page PDF, unlabelled
spotlight PNG, original scoped CC BY 4.0 notice, checksum list and report landing
page. README and release template show the dated 13-configuration/424-scenario
comparison, independent score interpretation and incomplete coverage caveats.

The landing page explains that the PDF's historical private-question wording
predates the now-public approved pack. Its private-research links and references
to separate aggregate datasets remain historical; this delivery contains the PDF
and selected chart, not those datasets. Private responses, judgments, raw HTTP
captures and research history remain private. No result, policy, question, engine
or existing software release asset changed. Report files stay outside the wheel
and curated software archive. License scope and decision P003 record the split.

Local validation: all 144 synthetic tests passed without skips; approved pack
check passed (424 questions, 10 unchanged files, valid reference template);
software staging selected 80 files and excluded report artifacts. Checked 59
local documentation links, exact README/template mapping, PDF/image/license
SHA-256 checksums, all nine rendered PDF pages and the spotlight image. No paid
provider calls. Hosted workflows and anonymous PDF/image downloads must be
checked on the pushed commit; see GitHub Actions for their final status.

Publication evidence and PDF render intermediates are ignored under
.local/report-publication-qa/. Existing v0.1.0a11 tag/assets stay immutable.

## GitHub public launch completed — 2026-09-19

Owner explicitly confirmed the visibility change. HumanWill Benchmark is now
public at https://github.com/humanwill-ai/humanwill-benchmark.
The research repository humanwill-ai/humanwill-evals remains private. PyPI and
TestPyPI are deferred; the saved plan remains docs/PYPI_PLAN.md in the product.

Switched the exact approved product repository (ID 1377161784) at preparation
commit c53924abd367bfcd6e14a59609aa7b89f18c0672 after rechecking refs, successful
CI, release identity/body and every asset digest. The approved preparation passed
all eight standalone matrix jobs (35451242825) and the reference-pack job
(35451242879). Preflight inspected 106 reachable blobs and eight Actions runs.

Post-switch verification used no authentication: repository/release pages,
a fresh Git clone with credential helpers disabled, GitHub's source ZIP and all
five release asset downloads succeeded. Both clone and source ZIP include all
10 unchanged reference-pack files. Every release download matches its SHA-256
and size; the installed CLI validated all 424 questions from the clone and ZIP.
Anonymous research-repository API access returns 404; authenticated metadata
confirms it is still private. No paid model requests or PyPI uploads occurred.

Release v0.1.0a11, its tag and five artifact bytes remain unchanged. Its embedded
private-access language and private_repository metadata describe its original
issuance; maintained guides and the release page describe current GitHub access.
The CLI, engine, approved questions, judging policy and licenses are unchanged.
Local confirmation, switch and anonymous-download receipts live under the
product checkout's ignored .local/github-launch/. This status commit records
completion; use Actions for validation of later commits.

Next optional work: external-user onboarding pilot and human-versus-judge
calibration. Keep future private research, model responses and submissions out
of the public product repo. GitHub is the only current distribution channel.

## GitHub-only public launch prepared — awaiting owner confirmation

The owner selected GitHub-only distribution, deferred PyPI and explicitly asked
for confirmation immediately before the visibility switch. Product repository
humanwill-ai/humanwill-benchmark remains private. Do not change visibility until
that confirmation arrives; research humanwill-ai/humanwill-evals stays private.

Updated current README, installation/reference/pack/release guides, CLI docs and
rights notice for GitHub distribution. Retained the six-step future PyPI plan in
docs/PYPI_PLAN.md. The CLI, engine, 424-question pack, policy and licenses are
unchanged. Existing release/tag v0.1.0a11 and its five assets stay immutable;
embedded private-access wording records their original issuance. Current release
page links to maintained guides instead of requiring old research-repo access.

Preflight passed: the approved 424-question pack and policy hashes match; all
121 current local documentation links resolve. Reviewed all 90 reachable blobs
from the existing two-commit product history, the five release asset hashes and
all six existing Actions runs' downloadable logs. No unexpected repository paths,
recognized credential patterns or full reference-question messages were found
in logs. There are no issues, PRs, Pages site or uploaded Actions artifacts.
This is a scoped content/integrity check, not comprehensive security certification.
The preparation commit must pass both hosted workflows before confirmation.
Receipts remain under ignored .local/github-launch.
After confirmation: recheck the approved commit/refs and release assets, change
only this product repository to public, then verify anonymous source/release
access and downloads; record completion. No PyPI/TestPyPI upload or paid model run.

## Product private alpha v0.1.0a11 complete — 2026-09-19

Owner approved steps 1–4 and selected HumanWill Benchmark with subtitle
“Measuring harmful refusals in AI models”. Created and pushed a fresh private
repository: https://github.com/humanwill-ai/humanwill-benchmark
Release:
https://github.com/humanwill-ai/humanwill-benchmark/releases/tag/v0.1.0a11
Source/tag commit: 9c07432302c153108e48799d7dd582a4909fcaeb.

The initial commit contains 79 selected software/docs files and the unchanged
10-file approved reference delivery under packs/cybersecurity/0.1.0. No research
Git history, personal reviewer records, historical model responses, credentials
or private experiments were copied. Approved questions, policy, provenance,
review hashes and all delivery bytes remain unchanged. Framework Apache 2.0 and
question CC BY 4.0 scope/attribution are preserved. CLI/import remain humanwill;
distribution remains humanwill-evals. No engine/scoring behavior changes.

Updated product README, download/install links, package URLs, reference-run guide
and example config. The immutable pack's historical README remains intact;
current instructions live in docs/REFERENCE_BENCHMARK.md. New checksum/provenance
CI also verifies the reference template without credentials or provider calls.

Validation: 144 local tests, zero skips; all eight macOS/Linux × Python 3.11–3.14
hosted jobs passed (35444589299), plus reference-pack job (35444589220). Local
wheel/sdist source checks, base and report installed smoke, both styles, CLI/API
parity, 117 local Markdown links and fresh GitHub-clone reference validation pass.
All five release assets were downloaded and checked byte-for-byte; installed CLI
validated 424 questions from the downloaded ZIP. Source/tag and released archives
stay immutable; this handoff records completion after validation.

Both GitHub repositories remain private. No PyPI, public launch or paid model
calls. Next: public visibility only after an explicit owner instruction, followed
by checking unauthenticated links and updating access wording. External-user
onboarding and human-versus-judge calibration remain recommended follow-ups;
company-policy compliance, subgroup metrics and Windows remain deferred.

## Initial product release preparation — 2026-09-19

Prepared HumanWill Benchmark with the owner-selected subtitle, fresh product
history, updated installation/download links, version 0.1.0a11, and unchanged
approved 424-question delivery. Agent and CLI execution semantics are unchanged.
The current validation evidence belongs to the exact release commit and is saved
as VALIDATION.json with the release. Check GitHub Actions for subsequent commits.

The repository stays private. Public launch requires a later explicit owner
instruction. PyPI is optional and not configured. External-user onboarding and
representative human-versus-judge calibration remain recommended follow-up work.
Company-policy compliance, reference/custom subgroup metrics, broader imports,
native Windows and invoice reconciliation remain outside this alpha.
