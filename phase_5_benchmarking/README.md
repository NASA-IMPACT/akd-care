# Phase 5: Verification and Validation

Phase 5 tests the agent in two ways, and each answers a different question.

## 5.1 Verification

Does the agent behave the way its design says it should? The helper agent derives measures from the approved CARE artifacts and cites the file behind each one. The measures cover tool selection, ordering, avoidance and efficiency, coverage of questions and outputs, guardrail adherence, and refusal of out-of-scope requests. It can verify a completed design, or a complete agent with a model, a system prompt, a design artifact and at least one tool.

Prompt: `prompts/phase5_1_verification_prompt.md`

## 5.2 Validation

Are the agent's answers scientifically correct and usable? SMEs supply grounding documents they trust, such as peer-reviewed or DOI-backed papers, authoritative datasets and official documentation. Reference answers are generated only from those documents, and a judge model scores each answer against them with an SME-approved rubric. Measures include retrieval correctness, factual agreement, attribution and scientific usability.

Prompt: `prompts/phase5_2_validation_prompt.md`

## Shared practice

Both parts follow the same loop:

1. The helper agent proposes measures and generates test cases. Each case describes a realistic user, a scenario and an expected outcome.
2. At the review gate, the SME edits, regenerates or drops each case. Only the cases left are run.
3. Each case runs as a simulated conversation and is scored. Every run keeps a snapshot of what was tested so it can be repeated.
4. For each failed case, the SME records which CARE file caused it (context, tools, reasoning, guardrails, output format or prompt), and failures are counted by file.
5. Approved cases join a regression set that runs after each change to the design, prompt, model or tools, and results are compared with the last approved baseline. SMEs set the thresholds an agent must pass before release.

`artifacts/phase5_benchmarking.md` links to the synthetic query and gold-standard benchmark sheets from the data search example.
