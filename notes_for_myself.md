# Notes for myself

* **Candidate** — a pair the system bothers to compare. bookit_hubspot_candidates produces 30 of them out of 992 possible.
* **Blocking** — the cheap rule that decides which pairs become candidates: same email, or same repaired name. Its job is to throw away most of the 992 without throwing away any real pair.
* **Precision** — of the links I made, how many are right. check this by reading output.
* **Recall** — of the links that really exist, how many did I find. You can't check this from your output, because the ones you missed aren't in it: "pairs that never got proposed."
* **False positive** — a merge that shouldn't have happened. Two people become one. Unrecoverable, GDPR violations.
* **False negative** — a merge that should have happened and didn't. One person stays two. Recoverable, someone joins them later.
* **Threshold** — the number where you stop trusting the evidence. Yours is 0.80.

---

re max_cardinality=false: forcing cardinality doesn't produce a worse score, it produces a better-looking one. Seven single-source guests become three merged guests, and the summary table looks cleaner while three identities are now wrong. It's a metric that improves as the output gets less true.


- match_confidence is the weakest edge in the component — the assembly's confidence, not the identity's. For identity alone, read crm_link_weight

---

- 0.67 twice. lasse/lars is 0.67 and the same person. stina/stig is 0.67 and is not. pelle/per is 0.50 and is. No threshold survives that. This is why a model is in the pipeline.
- The model cannot make a link, only question one. Confirmations change nothing; contradictions only downgrade to review. gemma4:12b's dominant error is a false yes, which is structurally inert. That's why a 12B local model is safe here.
- 21 of 32 bookings reach HubSpot by email. Eleven need the name fallback. Not a corner case.
- Name-only blocking loses 10% because the two typo pairs share no name key. Repair from the email local part first and recall goes to 100% at the same reduction.
- Wrong merge is unrecoverable, missed merge is a row someone joins later. GDPR disclosure versus a stale loyalty tier. This asymmetry justifies your threshold, your maxcardinality=False, your unmerged-by-default, and your audit direction. One sentence, four decisions.

Two openers to volunteer rather than wait for:

- Scope: "Under eight hours of my time. I went past the brief deliberately because the workflow is the thing I'm selling. What I'd cut if you told me to ship the sketch: the auth, the rate limiter, the compose profiles. Those are hardening on a system you told me you'd never deploy."
- The load-bearing assumption: "One cabin, one guest is baked into my strongest anchor. It holds in this file and won't hold on a real manifest, which turns cabin plus window into a booking key rather than an identity key. That's a schema change, not a threshold change."
