---
name: github-evidence-research
description: Research GitHub for code implementations, README and documentation claims, releases, issues, pull requests, discussions, and repository signals, then synthesize the findings into traceable supporting data or evidence-backed viewpoints. Use when the user asks whether a project, library, framework, algorithm, model, feature, or engineering mechanism exists or works; requests GitHub evidence, source-code examples, README claims, issue feedback, repository comparison, maintenance or adoption evidence, technical due diligence, or support for a recommendation.
---

# GitHub Evidence Research

Use GitHub as an evidence base, not as a feature catalogue. Retrieve implementation facts, project claims, and user feedback separately; then state only conclusions supported by those sources.

## Operating rules

- Default to read-only GitHub access. Do not create, edit, comment on, label, close, merge, star, or otherwise mutate GitHub state unless the user explicitly asks.
- Prefer the connected GitHub tool when available. Otherwise use an authenticated GitHub CLI if already configured, then public GitHub pages, raw files, APIs, or web search as fallbacks.
- Never request that a token be pasted into chat or expose credentials. If private content is inaccessible, report the access gap.
- Prefer exact repository, file, symbol, commit, tag, issue, or pull-request links over search-result links.
- Treat repository popularity as discovery context, not proof that a claim is correct or effective.

## Workflow

### 1. Define the decision

Translate the request into:

- the object being investigated;
- the mechanism or claim to verify;
- relevant versions or time window;
- the decision the evidence should support.

Generate two to five search angles, including synonyms and likely implementation terms. Ask the user only when multiple interpretations would materially change the conclusion.

### 2. Discover and qualify repositories

Prioritize:

1. the official or canonical repository;
2. repositories linked by official documentation;
3. maintained implementations with relevant source code;
4. independent integrations or reproductions.

Record owner, repository, relationship to the object, default branch or inspected tag, license when decision-relevant, and last meaningful activity. Do not rank repositories by stars alone.

### 3. Collect evidence by type

#### Code implementation

- Find the actual implementation, not only declarations, interfaces, configuration names, examples, generated files, or tests.
- Trace the relevant symbol to callers, configuration, tests, or execution paths when needed to establish behavior.
- Record repository, file path, symbol, inspected commit or tag when available, and what the code directly proves.
- Distinguish production logic, optional integration, example code, experimental code, and dead or deprecated paths.

#### README, docs, releases, and changelog

- Extract the precise project claim, supported versions, prerequisites, limitations, and release date.
- Label these as maintainer or project claims unless independently confirmed by code or external evidence.
- Check whether the documentation matches the inspected version and current source.

#### Issues, pull requests, and discussions

- Search the exact term plus synonyms, error messages, affected component names, and common user wording.
- Inspect issue bodies and high-signal comments, not titles alone.
- Capture state, creation and update dates, affected version, reproducibility, maintainer response, linked fix or pull request, and whether independent users reported the same problem.
- Include counterevidence: fixed issues, rejected reports, unsupported configurations, and reports contradicted by maintainers or code.
- Do not treat one issue as prevalence data or a closed issue as proof that the problem was fixed.

#### Quantitative signals

Compute only metrics whose query, denominator, time window, and sampling limits are explicit. Useful signals may include:

- relevant issues found and inspected;
- unique reporters;
- open, closed, reproduced, maintainer-confirmed, and fix-linked counts;
- affected versions and recency distribution;
- time to first maintainer response when enough timestamps are available;
- release cadence or recent relevant commits;
- number of independent repositories implementing the mechanism.

Label incomplete search results as a sample or lower bound. Never convert stars, forks, downloads, issue volume, or anecdotal sentiment into effectiveness claims.

### 4. Triangulate

Use this evidence ladder:

- **E1 Direct implementation**: relevant source code plus execution path, caller, test, or version context.
- **E2 Project statement**: README, official documentation, release note, changelog, or maintainer statement.
- **E3 Corroborated feedback**: reproducible issue, maintainer-confirmed behavior, linked fix, or multiple independent reports.
- **E4 Anecdotal feedback**: a single unconfirmed issue, comment, or third-party example.
- **E5 Inference**: interpretation that is plausible but not directly demonstrated.

For each material claim, seek at least two evidence types when practical. Do not let multiple pages that repeat the same underlying statement count as independent confirmation.

### 5. Synthesize

Separate:

- what the code demonstrates;
- what the project claims;
- what users report;
- what quantitative signals support;
- what conflicts or remains unknown;
- what is inferred.

Prefer the following compact table:

| Claim | Evidence type | Supporting data | Direct source | Strength | Boundary |
|---|---|---|---|---|---|

Then state the resulting viewpoint in the form:

`claim -> evidence -> implication -> limitation`

Use cautious language:

- `代码已实现` only for E1 evidence;
- `项目宣称支持` for E2 alone;
- `Issue 反馈显示` for sampled user reports;
- `综合推断` for E5;
- `未完成验证` when required evidence is inaccessible or absent.

## Default sampling and stop rules

- For implementation claims, inspect at least one direct implementation and one caller, test, configuration, or version artifact when available.
- For issue feedback, inspect five to ten high-signal items across open and closed states and different dates when the repository has enough results. Inspect all relevant items when fewer exist.
- Expand queries when initial results are sparse or one-sided.
- Stop when the decision-critical claims are supported, additional results repeat the same evidence, and remaining gaps are explicit.

## Output contract

Lead with a concise conclusion. Then provide:

1. **Evidence table** with direct links and dates or versions.
2. **Supporting data** with query scope, denominator, window, and sampling caveats.
3. **Evidence-backed viewpoint** distinguishing fact, project claim, user feedback, and inference.
4. **Contradictions and limits**, including inaccessible sources and unresolved gaps.

Do not produce a feature dump. Do not claim causality, effectiveness, production adoption, prevalence, or user consensus unless the retrieved evidence directly supports it.
