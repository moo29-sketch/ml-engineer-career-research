# IS218 Final Portfolio Case Studies

**Mosopefoluwa Opeyemi-Ajayi** · Business Information Systems at NJIT

[Résumé](RESUME.md) · [LinkedIn](https://www.linkedin.com/in/mosopefoluwa-opeyemi-ajayi) · [GitHub](https://github.com/moo29-sketch)

| Selected work | What to look for |
| --- | --- |
| [Barrel Breaker](#barrel-breaker) | A Western arcade game with three modes and private run history. |
| [Bench & Bolt](#bench-and-bolt) | A repair queue with status rules and a history of changes. |
| [Portfolio](#portfolio) | ML engineering career research and a Rock vs. Paper test walkthrough. |

## Barrel Breaker

I designed a Western brick-breaker with Story, Arcade, and Timed modes. I chose capped, difficulty-specific acceleration to increase the challenge while keeping paddle controls simple. The Flask edition associates stage results with authenticated accounts in SQLite. A uniqueness rule prevents duplicate stage results, and queries use the signed-in account to retrieve private history.

Tom reported a blank page during the initial playtest. Restoring the complete game template fixed it, and he confirmed the game loaded. On a later retry, he verified that switching accounts hid the first account’s Story slots and that signing back in restored them. AI assisted with implementation and tests. I used automated checks for repeat saves, account isolation, session expiry, and persistence.

- [Run the app locally](https://github.com/moo29-sketch/barrel-breaker-frontier-trail#run-locally)
- [Source code and project record](https://github.com/moo29-sketch/barrel-breaker-frontier-trail)
- [Peer feedback, changes, and retry](https://github.com/moo29-sketch/barrel-breaker-frontier-trail/issues/1)
- [Automated checks](https://github.com/moo29-sketch/barrel-breaker-frontier-trail/actions)

## Bench and Bolt

Our team built a repair inquiry manager for a bike shop that needed one place to track requests. I implemented the coordinator queue’s accept, decline, and complete actions, enforced allowed transitions, and added status history. Tom reviewed and merged my changes. Validating transitions keeps a request from moving directly from Pending review to Completed.

A classmate found the switch from shop staff to coordinator confusing. The team clarified who each page was for, renamed the rider field, and linked directly to the queue after saving. The classmate confirmed on retry that the roles and field made sense. The final team record reports 40 tests and documents the workflow and accessibility checks.

- [Run the app locally](https://github.com/GaretJax6905/bench-and-bolt-studio#readme)
- [My queue contribution](https://github.com/GaretJax6905/bench-and-bolt-studio/pull/2)
- [Classmate issue and retry](https://github.com/GaretJax6905/bench-and-bolt-studio/issues/3)
- [Team handoff](https://garetjax6905.github.io/bench-and-bolt-studio/#review-4)

## Portfolio

[**Open the career research site →**](https://moo29-sketch.github.io/ml-engineer-career-research/)

### From a game rule to a test

> **Rock vs. Paper → Lose.** The case study traces that rule from the game’s result to the automated assertion that verifies it.

| What I did | Evidence |
| --- | --- |
| **Researched ML engineering** and organized my work into short case studies that connect decisions to code and tests. | [Career research site](https://moo29-sketch.github.io/ml-engineer-career-research/) · [Earlier case study and keyboard check](https://github.com/moo29-sketch/ml-engineer-career-research) |
| **Made the test easier to find.** Tom had trouble finding the result and assertion in the full diff. I added direct links to both lines, and he verified them on retry. | [Peer feedback and retry](https://github.com/moo29-sketch/ml-engineer-career-research/issues/2) · [Rock Paper Scissors source and tests](https://github.com/moo29-sketch/my-rps) |

[**Résumé**](RESUME.md) · [**LinkedIn**](https://www.linkedin.com/in/mosopefoluwa-opeyemi-ajayi) · [**GitHub**](https://github.com/moo29-sketch)
