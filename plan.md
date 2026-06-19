# Automated UX Bug Detection from PostHog Session Replays — Discovery & Framing

> **Status:** Problem framing only. Implementation deliberately **not** disclosed yet (per request).
> This document defines *what* we are detecting, *where*, *what we don't yet know*, and *how we'd judge correctness* — before any *how*.

---

## Context

We want a system that **automatically detects UX bugs from PostHog session replays**, rather than relying on users to report them. This matters because the highest-stakes surface — debtor payment and dispute flows — is full of **one-shot users who will not retry and will not file a ticket**. When they hit a bug, they abandon, and the signal is lost unless we mine it from replays.

The goal of this phase is to agree on the *problem definition and guardrails* so that a later implementation phase is built on a shared, explicit foundation.

### Scope decisions (confirmed)
- **Bug definition:** functional failures **and** behavioral friction (not errors alone).
- **v1 target surface:** debtor **payment / dispute pages** first; client dashboard treated as a separate surface for a later phase.
- **Output:** a **batch triage digest** — a periodic, ranked list of suspected bugs with replay links.
- **Primary consumers:** **Product/UX** and **Engineering**.

---

## 1. What does a "UX bug" look like?

A UX bug is **a gap between what the user is trying to do and what the product lets them do** — observable in a replay, independent of whether the user reports it. We split it into two families.

### A. Functional failures (the product broke)
Observable evidence that the system did not do its job.
- **Hard errors:** uncaught JS exceptions, console errors during a flow, failed/aborted network calls (4xx/5xx, timeouts).
- **Dead ends:** a state with no valid forward action — disabled primary button with no explanation, infinite spinner, blank/partial render.
- **Broken navigation:** back button breaks state, redirect loops, link/CTA that does nothing.
- **Data/UI mismatch:** amount shown ≠ amount charged, status not updating after an action, stale or duplicated content.
- **Input rejection without recovery:** valid input rejected, validation error with no path to correct it.

### B. Behavioral friction (the product "worked" but the human struggled)
The flow technically functioned, but the user's behavior reveals confusion or pain.
- **Rage / thrash:** rapid repeated clicks on the same element, rage clicks, frantic cursor movement.
- **Hesitation:** long dwell with no action, repeated hovering, reading-the-error pauses.
- **Loops & retries:** re-entering the same field, resubmitting, bouncing between two steps.
- **Backtracking:** repeatedly returning to a prior step, re-opening help/FAQ mid-flow.
- **Form abandonment:** partial completion then exit, especially right before a money/commit action.
- **U-turns:** opening a payment method, abandoning it, trying another, abandoning again.

### What is **NOT** a bug (explicit exclusions to control false positives)
- Deliberate user abandonment for external reasons (changed mind, insufficient funds).
- Slow-but-correct flows where the user simply read carefully.
- Known/intended friction (OTP wait, bank redirect latency, 3DS challenge).
- A/B test variants behaving as designed.

> **Severity intuition for the digest:** a bug's weight ≈ *(failure/friction strength) × (proximity to a money or dispute-resolution action) × (frequency across distinct users)*. Friction one click before "Pay" outranks friction on a help page.

---

## 2. Product surfaces (kept separate — they behave differently)

These are **different products** for detection purposes. Mixing their baselines would corrupt both. Each needs its own notion of "normal."

### Surface 1 — Debtor payment / dispute pages *(v1 priority)*
- **Who:** external, often **first-and-only-time** users. Low product familiarity.
- **Behavior shape:** **short, high-stakes, single-attempt** sessions. They will *not* repeat the action to help us reproduce.
- **Implication:** signal per user is **sparse** — we must detect a bug from **one** session, and confirm it by **aggregating many distinct users** hitting the same point, not by one user repeating.
- **Stakes:** highest — directly tied to revenue, failed collections, and dispute outcomes. Errors here are also the most sensitive for privacy (money + identity).

### Surface 2 — Client / merchant dashboard workflows *(later phase, distinct baseline)*
- **Who:** internal-to-merchant, **repeat** users who learn the product.
- **Behavior shape:** longer, multi-session, recoverable. A user *will* retry, which gives richer signal and easier reproduction.
- **Implication:** patterns are learnable over time; struggle stands out against the same user's prior fluent sessions.

> **Why this matters for the headline goal ("bugs users don't repeat"):** Surface 1 is exactly the no-repeat case. The whole detection philosophy for v1 must assume **single-shot evidence + cross-user aggregation**, never "wait for the user to do it again."

---

## 3. Where does "expected behavior" come from?

To call something a bug, we need a reference for what *should* have happened. Candidate sources of truth (to be ranked/selected in implementation phase):
- **The funnel's own population:** the majority/"happy path" through the same step defines normal; outliers are suspects.
- **Designed flows:** PRDs, Figma flows, and intended state machines for payment/dispute pages.
- **Instrumented success events:** existing PostHog events for "payment success," "dispute submitted," etc., as ground-truth endpoints.
- **Backend reality:** payment/dispute status from internal systems — did the replay's apparent outcome match what actually happened server-side?
- **Historical baseline:** the same step's behavior before a release (regression detection on deploy).
- **Support/dispute tickets:** human-confirmed problems we can correlate back to replays (label source).

---

## 4. Known unknowns (must resolve before implementation)

**Data & instrumentation**
- What % of payment/dispute sessions actually have replays captured (sampling rate, opt-out, mobile vs web)?
- Are replays masked? What's already redacted vs visible?
- Is the DOM/event stream rich enough to see *why* a button is disabled, or only *that* it was clicked?
- Are network errors / console errors captured in the replay or only in separate logs?

**Detection feasibility**
- Can we reliably distinguish "user abandoned by choice" from "user was blocked"? This is the core false-positive risk.
- How many distinct users hitting the same point constitutes a "bug" vs noise?
- How do we handle bank/3DS redirects where part of the flow leaves our domain (replay goes dark)?

**Ground truth & evaluation**
- Do we have any labeled set of *known* past bugs + their replays to validate against?
- What precision/recall is acceptable for a digest before it's trusted vs ignored?

**Operational**
- Volume of sessions/day on these surfaces (cost & latency envelope)?
- Who triages the digest, on what cadence, and what's the feedback loop to improve detection?

---

## 5. Clarifying questions for stakeholders

*(Answered items from initial scoping are folded into Context above. These remain open.)*

1. **Reproduction expectation:** Is single-session detection + cross-user aggregation acceptable, or is a reproducible repro required before a bug is reported? *(Affects whether Surface 1 is even viable.)*
2. **Ground truth:** Is there an existing corpus of known past payment/dispute bugs with linked replays we can evaluate against?
3. **Backend correlation:** Can we join a replay/session to the **actual** payment/dispute outcome in internal systems? (Strongest possible "expected behavior" source.)
4. **Tolerance:** What false-positive rate makes the digest useful vs noise to Product/Eng? What's the target digest size per period?
5. **Redirect gaps:** How should we treat the parts of the payment flow that occur off our domain (bank/UPI/3DS)?
6. **Cadence & ownership:** Daily or weekly digest? Who owns triage and the feedback loop?
7. **Severity model:** Do Product and Eng agree on the money-proximity × frequency severity intuition, or is there an existing severity scheme to reuse?

---

## 6. Privacy & compliance concerns (first-class, not an afterthought)

This surface is **payments + disputes** — among the most sensitive data we hold. Detection must be designed privacy-first.

- **PII / PCI exposure:** card numbers, CVV, bank details, names, addresses, dispute correspondence may appear in DOM/inputs. **Assume PCI-DSS and applicable data-protection (e.g. India DPDP) obligations apply.**
- **Masking by default:** all input fields and known-sensitive selectors must be masked **at capture**, not just at viewing. Verify what PostHog currently masks on these pages before trusting any replay.
- **Minimization:** detection should operate on **behavioral/structural signals** (clicks, errors, timings, state transitions) wherever possible, not on raw sensitive content.
- **Access control:** replay links in the digest must respect existing access controls; the digest itself can leak who-paid-what if not gated.
- **Retention:** flagged replays may be retained longer for triage — define a retention limit and deletion path; honor user deletion/opt-out requests.
- **Third-party processing:** if any analysis sends replay content to an external service/model, that is a data-export decision requiring explicit review — flag before building.
- **Auditability:** log who viewed which flagged session and why.

> **Hard guardrail:** if we cannot confirm sensitive fields are masked at capture on payment/dispute pages, that gap is a **blocker** to be closed before this system processes those replays.

---

## 7. What this document intentionally does NOT cover yet

Per request, **implementation is withheld**: no architecture, models, pipelines, signal-scoring formulas, or tooling choices are specified here. The next phase — gated on the answers in §5 and the privacy guardrail in §6 — will propose the detection approach, evaluation method, and digest design.

---

## Next step
Resolve the §5 clarifying questions and confirm the §6 privacy posture with the relevant owners. Once those are settled, produce the implementation plan (detection signals, baselining strategy, evaluation/labeling, and digest format) for the **payment/dispute surface** first.
