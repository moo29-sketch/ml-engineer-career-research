# ORBIT/ML — IS218 Career Research

Live site: https://moo29-sketch.github.io/ml-engineer-career-research/
Repository: https://github.com/moo29-sketch/ml-engineer-career-research

## Research question
What skills and experiences would help me move toward ML engineering and how does that path compare with FDE work?

## Original employer links and findings
- Accenture, Forward Deployed Engineer (consulting): https://www.accenture.com/us-en/careers/jobdetails?id=R00352354_en — Python/TypeScript, customer problems, rapid prototyping, production data apps; travel may be 0–100%. Posting date unknown.
- Lockheed Martin, AI Machine Learning Engineering Sr (aerospace/defense): https://lockheedmartin.eightfold.ai/careers/job/996477472542 — Python, ML pipelines, GenAI, AI research, mission systems testing; bachelor's in related discipline. Supplied screenshot indicated posted Oct 22, 2026.
- Blackstone, AI Engineer, Analyst (finance): https://blackstone.wd1.myworkdayjobs.com/Blackstone_Careers/job/New-York/AI-Engineer--Analyst---Data-Analytics---AI_45238-1 — Python, SQL, retrieval, LLMs, CI/CD, production systems, 1+ years relevant experience. Posting date unknown.

Descriptions and links were supplied Nov 17–18, 2026. This is a **research capture period, not proof of actual access dates**. The site is based on supplied descriptions; independently reopening the live employer pages and confirming all details is **not yet completed**. Do not invent source dates or mark unchecked tasks done.

## Career comparison
ML engineer: systems/models/evaluation/deployment. FDE: client solutions/prototyping/delivery. Blackstone: applied AI for financial workflows. Provisional preferred career: ML engineer. The space-themed mission-control layout is selected over a light engineering-notes alternative. Four future portfolio story seeds are on the site.

## Remaining requirements
1. Independently verify all original employer pages, their job posting and actual access dates, eligibility and claims. Recheck secondary references as needed.
2. Add the separate AI/programming exploration research site link in `index.html` Review section and reciprocally link back from that site.
3. Ask a partner to file specific GitHub issue feedback; record owner response and linked commit/change/check. Ask reviewer to retry before closing an issue. Do not claim review happened until it did.
4. Keep complete personal eligibility circumstances and reflection private in Canvas.

## Deploy update
Upload all four individual files to the root of the existing GitHub repository, replacing the same-named files, and commit. Pages deploys from main / root. Check Actions for successful Pages deployment and reload the site.

## Canvas short update template
Current work: https://moo29-sketch.github.io/ml-engineer-career-research/ | Repository: https://github.com/moo29-sketch/ml-engineer-career-research | Project record: [existing record] | Issue/change/check: [real URLs or unrun].

Changed: Added 3 employer descriptions, qualifications, skills gaps and a two-career comparison.
Checked: Compared supplied descriptions; independent live checks and peer retest not run.
Next: Confirm source dates/details, cross-link second site, and complete issue feedback/retest.


## Portfolio case study draft: When a model gets it wrong

**Question.** How can a reviewer catch a plausible but incorrect decision in AI-assisted code?

**Example.** The Rock–Paper–Scissors rule takes the player move first. For `determine_winner("rock", "paper")`, the expected result is `"lose"` because paper beats rock. A hypothetical model suggestion of `"win"` would reverse the player’s perspective.

**Pass/fail check.** Pass only if the function returns `"lose"` for that input. The parameterized test checks the other eight matchups too. A Flask integration test sends Rock with the computer fixed to Paper and checks both visible moves and the loss message.

**Evidence.** The implementation and tests live in the separate [my-rps repository](https://github.com/moo29-sketch/my-rps). Open the [Rock versus Paper input and expected result (line 14)](https://github.com/moo29-sketch/my-rps/blob/3626228296a83586d8282aa579a03d75ca3d6e10/tests/test_game.py#L14), then the [assertion (line 26)](https://github.com/moo29-sketch/my-rps/blob/3626228296a83586d8282aa579a03d75ca3d6e10/tests/test_game.py#L26). The [passing automated checks](https://github.com/moo29-sketch/my-rps/pull/3/checks) give the full test result.

**Peer review task.** Find the expected Rock-versus-Paper result and the assertion that would catch a reversed outcome. Record any confusion and retry after a documented change. See the Improve and Hand Off section for the completed peer retry.


## Portfolio checks before peer review

- December 5, 2026 — The published career research page loaded. Pressing Enter on the Skip to main content link navigated to `#main`. This was a targeted keyboard check.
- The Accenture source opened to the employer’s Palantir Forward Deployed Engineer description. The Lockheed Martin and Blackstone URLs were tried, but their posting details could not be verified from the returned pages.
- A phone layout check remains pending. The classmate review and retry are recorded below.


### Improve and Hand Off

[Peer review issue #2](https://github.com/moo29-sketch/ml-engineer-career-research/issues/2) found the expected loss and assertion, but the full diff made both harder to locate. The case study is here in the portfolio. The implementation and tests live in the separate [my-rps repository](https://github.com/moo29-sketch/my-rps).

**Retry task:** Find the [Rock vs Paper case yielding `lose` (line 14)](https://github.com/moo29-sketch/my-rps/blob/3626228296a83586d8282aa579a03d75ca3d6e10/tests/test_game.py#L14), then open the [assertion that compares the actual and expected results (line 26)](https://github.com/moo29-sketch/my-rps/blob/3626228296a83586d8282aa579a03d75ca3d6e10/tests/test_game.py#L26). The [Flask integration test](https://github.com/moo29-sketch/my-rps/blob/3626228296a83586d8282aa579a03d75ca3d6e10/tests/test_game.py#L29-L40) and [passing CI run](https://github.com/moo29-sketch/my-rps/actions/runs/47561874477) provide supporting evidence.

**Review status:** Direct links added. On December 6, Tom retried the task manually and confirmed that line 14 opened the expected loss case and line 26 opened the assertion. [Peer retry evidence](https://github.com/moo29-sketch/ml-engineer-career-research/issues/2).


## First Working Slice

The [published career research site](https://moo29-sketch.github.io/ml-engineer-career-research/) is the first working portfolio slice. It presents the machine-learning engineering research and its sources. The [Rock versus Paper case study](#portfolio-case-study-draft-when-a-model-gets-it-wrong) adds a concrete example of checking an AI-assisted implementation against an expected result. [Peer issue #2](https://github.com/moo29-sketch/ml-engineer-career-research/issues/2) records the review and retry. The [portfolio source](https://github.com/moo29-sketch/ml-engineer-career-research) and [GitHub profile](https://github.com/moo29-sketch) are available. Résumé and LinkedIn links and a separate Creative Project case study are still pending in this record.

## Integrated Build

- [Career research site](https://moo29-sketch.github.io/ml-engineer-career-research/) and [source repository](https://github.com/moo29-sketch/ml-engineer-career-research).
- [RPS testing case study](#portfolio-case-study-draft-when-a-model-gets-it-wrong), with direct links to the test case and assertion verified by a classmate on retry.
- [Bench & Bolt group project](https://garetjax6905.github.io/bench-and-bolt-studio/#review-3): Mo’s contribution was the coordinator’s Accept, Decline, and Complete actions, server-side rules for legal status changes, and persistent status history. [Merged queue PR](https://github.com/GaretJax6905/bench-and-bolt-studio/pull/2) includes Tom’s review and the passing checks.
- **Verification:** The keyboard skip link worked on the career site. Tom confirmed the direct test links worked. The phone check, résumé and LinkedIn links, and separate Creative Project case study remain pending in this record.
