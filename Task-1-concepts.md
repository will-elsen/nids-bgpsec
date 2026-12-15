[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Containerlab](Containerlab.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-bgpsec-lab.md) | [Notebook](nids-bgpsec.ipynb)

# Task 1 Guidance: BGPsec Concepts

This page provides implementation guidance for Task 1 of [nids-bgpsec.ipynb](nids-bgpsec.ipynb).

Task 1 has no lab work. Every answer comes from reasoning about the mechanism described in the [Introduction](Introduction.md), and the questions check that you can explain it in your own words before you see it run.

---

## Answering the concept questions

| Question | Where the Introduction covers it |
| --- | --- |
| Q1 | *Router Certificates and Keys*, *The BGPsec_PATH Attribute* |
| Q2 | *The BGPsec_PATH Attribute*, the list of what each AS signs over |
| Q3 | *How BGPsec Stops AS_PATH Manipulation*, *How BGPsec Relates to Origin Validation* |
| Q4 | *BGPsec Path Validation*, what a Valid result does and does not prove; the *Route leak* entry in the [README](README.md) glossary |
| Q5 | *Task 1 Background: Why Deployment Is Hard*, the paragraph on contiguity and its diagram |

> **Gotcha:** Q2 and Q3 are easy to answer with "because the attacker doesn't have the key". That is true of every signature scheme. A full answer names *which* signature the attacker would need, *who* would have had to make it, and *which neighbor* it would have to name.

---

## What Your Write-Up Should Address

- **Q1** — what a router certificate binds, and what BGPsec_PATH adds to an AS_PATH.
- **Q2** — why the target ASN is signed along with the prefix and the signer's own ASN, and the replay or splicing attack that prevents.
- **Q3** — the claim each validator checks, and where the forged path fails.
- **Q4** — whether BGPsec helps against a route leak, the validation result the leaked route gets, and why.
- **Q5** — whether AS65403 can validate the route, and what happens to the signatures at AS65402.

[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Containerlab](Containerlab.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-bgpsec-lab.md) | [Notebook](nids-bgpsec.ipynb)
