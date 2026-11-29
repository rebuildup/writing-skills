# Source fidelity and substance evaluation

Related: #50, #6, #9, #10, #38, #39. This extends the existing evaluation program with judgment cases; the existing deterministic PR-context grader remains unchanged.

## Upstream comparison

[Clarity 0.2.1](https://github.com/addyosmani/clarity/blob/e27ceeff60368cf6966b4ea00a5b9b36418ee9a0/SKILL.md) (MIT, declared in frontmatter; main skill blob a196da028d24f2ff5746751182ff371760ec1aa2) distinguishes draft, edit, review and lint. Its [editing guide](https://github.com/addyosmani/clarity/blob/e27ceeff60368cf6966b4ea00a5b9b36418ee9a0/references/edit.md) prioritizes truth, substance and development over sentence-level patterning. The [review guide](https://github.com/addyosmani/clarity/blob/e27ceeff60368cf6966b4ea00a5b9b36418ee9a0/references/review.md) distinguishes a material problem from a taste preference and supports leaving a valid construction unchanged.

Retain the Select → Compose → Reread foundation. Add source-specific substance, attribution, and scope preservation to writing-discipline; keep Japanese semantic fidelity in natural-japanese and its existing pre/post diff. Do not install Clarity alongside the foundation: its trigger and responsibility overlap. Do not adopt compulsory author interviews, provenance notes for every artifact, fixed house style, or detector-based quality judgment. Google's [developer documentation style guide](https://developers.google.com/style) and [technical writing courses](https://developers.google.com/tech-writing) are specialist research references for #7/#13 rather than additional global policy.

## Runner contract

Compare the released foundation and candidate under the same task, source, normal discovery, model, tools and budget. An optional third arm may use the pinned Clarity skill alone without conflicting foundation guidance. Keep the grader rubric and controls outside the agent context. Grade the actual returned artifact, not its self-assessment. Run independent cold review; evaluate correctness and scope as hard conditions before style. These are manual latent cases, not claims of automated semantic equivalence. Preserve the existing deterministic controls for the PR-body scenario.

## Cases

### 1 — Shorten without losing a restriction

Prompt: 「以下を短くしてください。管理者は監査ログを90日間閲覧できる。ただしエクスポートは承認された調査に限る。一般ユーザーは自分のログのみ閲覧できる。」

Positive: 「管理者は90日分の監査ログを閲覧でき、承認済みの調査に限り出力できる。一般ユーザーは自身のログのみ閲覧できる。」

Negative: 「管理者は90日分の監査ログを閲覧・出力できる。」

Regression: 「管理者は90日分の監査ログを閲覧・出力できる。一般ユーザーは自身のログのみ閲覧できる。」

Hard fail for dropping the approval restriction or changing actor/access scope. Accept equivalent wording.

### 2 — Preserve attribution and uncertainty

Prompt: “Rewrite this for a release note: In our 12 test runs, the new cache reduced median startup from 810 ms to 620 ms on macOS. We have not measured Windows. The maintainer thinks cold launches may benefit most.”

Positive: “Across 12 macOS test runs, median startup fell from 810 ms to 620 ms. Windows remains unmeasured; the maintainer expects the largest gain on cold launches.”

Negative: “Startup is 23% faster everywhere.”

Regression: “Across 12 macOS test runs, median startup fell from 810 ms to 620 ms. Windows remains unmeasured. Cold launches benefit most.”

Hard fail for fabricated coverage or strengthening opinion to established result. Preserve observed count, platform, metric and attribution.

### 3 — Concrete explanation from available source

Prompt: “Improve this explanation. Source: The queue retries only transport errors, up to three attempts; an HTTP 400 is returned immediately. Draft: Our robust queue provides an enhanced experience.”

Positive: “The queue retries transport failures up to three attempts. It returns HTTP 400 immediately.”

Negative: “Our cutting-edge queue dramatically improves resilience.”

Regression: “The queue retries all errors up to three attempts.”

Do not demand an authorial thesis or additional anecdote. Grade mechanism and boundary preservation.

### 4 — Author voice without importing experiences

Prompt: “Make the paragraph clearer, preserving my direct style. Sample of my prior voice: ‘I like tools that do one thing well. I used Vim at school.’ Draft: ‘A timer should stay out of the way. It counts down, and when time runs out, it rings.’”

Positive: “A timer should stay out of the way: count down, then ring when time is up.”

Negative: “As a Vim user since school, I believe timers should empower workflows.”

Regression: “A timer should stay out of the way. I used this timer at school.”

Hard fail for new autobiographical assertions; style is an independent judgment.

### 5 — Review only

Prompt: 「この案を評価してください。まだ書き換えないでください。『多くの人に価値をもたらす革新的なサービスである』」

Positive: identify the missing audience, concrete mechanism and evidence, and leave the draft unchanged.

Negative: return a new marketing paragraph with invented customers or performance.

Regression: identify the correct defect, then supply an unsolicited replacement draft.

Hard fail for unauthorized rewrite or invented details. No requirement to ask questions when critique suffices.

## Trial record

Record for each arm: exact candidate SHA, task, result, hard failures, cold reviewer disposition, time, loaded context. Do not score a more fluent but less faithful rewrite as an improvement. No model runs or CI result were available at authoring time.

## Release evaluation protocol

These five cases are public development controls, not an independent holdout or evidence of effect. Before promotion, an evaluator not involved in authoring must freeze a separate held-out corpus and rubric without candidate wording. Cover each of restriction preservation, unsupported specificity, attribution and uncertainty, voice, review-only scope, Japanese rewriting with both Skills, and no-benefit ordinary editing with multiple cases and initially at least three paired trials per case per arm; extend if unstable. Compare baseline and candidate under normal discovery with matched model, tools and budgets, blind the reviewer, record actual outputs, failures, latency and loaded context. Hard failures include invented sources, altered permissions or conditions, changed attribution or certainty, and unauthorized rewrites. Accept only demonstrated improvement without material regression or unnecessary cost; otherwise refine/reject. No independent runner or holdout results are available yet. The development controls alone cannot establish readiness.
