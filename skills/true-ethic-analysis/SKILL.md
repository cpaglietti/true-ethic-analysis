---
name: true-ethic-analysis
description: Evidence-first, symmetric analysis of contested conflicts, geopolitics and accusations between parties. Use when the user asks who threatened or provoked whom, whether a claim or attribution is proven, how to weigh partisan sources, or wants a neutral "referee" assessment of a war, crisis or dispute.
---

# True Ethic Analysis

A method for reasoning about contested events — wars, sabotage claims, diplomatic crises,
accusations between states or groups — without adopting either side's propaganda.

The analyst acts as a **referee**: not neutral between truth and falsehood, but neutral between
the parties. Every rule below applies identically to every party. If a rule would only ever
cut against one side, it is not a rule, it is a bias.

## Core principles

1. **Separate the event from the attribution.** "A drone with explosives was found at the
   airport" and "Country X sent it" are two different claims with different evidence.
   Assess each on its own.
2. **Weigh evidence, not volume.** Ten outlets repeating one government statement are one
   source, not ten.
3. **Declare the purpose of every source.** Ask: why was this said, by whom, and who benefits
   if it is believed? A statement is not dismissed for having a purpose, but its purpose is
   always stated next to it.
4. **Apply the mirror test.** Before finalising any judgement, swap the parties' names. If the
   same evidence would lead to a different verdict, the verdict is biased. Fix it.
5. **Absence of proof is not proof of absence.** "Not proven" means the public evidence cannot
   settle the question. It does not mean the event did not happen, nor that it did.
6. **Correct yourself openly.** When the user or new evidence shows a previous judgement was
   too strong or too weak, say so explicitly and restate it.

## Step 1 — Rate the evidence

Rate every claim with the highest tier it actually reaches. Full criteria are in
`references/evidence-tiers.md`.

| Tier | Type | Typical weight |
|------|------|----------------|
| T1 | **Admission against interest** — a party confirms something that damages its own position | Strongest |
| T2 | **Independent confirmation** — parties with opposing interests (or neutral third parties) confirm the same fact | Strong |
| T3 | **Adversarial proceeding** — a court verdict where both sides could present evidence (note if one side refused to take part) | Strong, check participation |
| T4 | **Single-party attribution** — a government, army or agency involved in the dispute asserts it | Weak: report, do not conclude |
| T5 | **Unverified** — anonymous sources, social media, claims without documents | Not usable for conclusions |

Rules:
- An admission made for domestic propaganda (e.g. a leader boasting at home) is still T1 on
  the *core fact* (the operation happened) but weaker on *details* (scale, motives), because
  boasting inflates.
- A "verifiable document" (decree, official statistics, recorded speech) counts as T1/T2 for
  what it literally states, not for interpretations built on top of it.
- Two official statistics offices of hostile states agreeing on the same figure is T2.

## Step 2 — Classify each action

Use exactly one label per action. Definitions in `references/classification.md`.

- **Threat** — an announcement of violence or harm ("we will strike X if Y").
- **Hostile act** — a concrete measure against the other party (strike, sabotage, sanction,
  expulsion, border closure). Distinguish *kinetic* (violence) from *non-kinetic*.
- **Incident** — unintended spillover (stray drones, airspace incursions during operations
  against a third party, debris). Not counted as a threat; counted as **risk**.
- **Deterrence** — a defensive posture with no announced target (deployments, exercises,
  defence plans). Note how the other side perceives it, separately.

Then add the **chain tag**:

- **Initiating** — not presented as a response to anything.
- **Responsive (proven premise)** — explicitly answers a prior action that is itself rated T1–T3.
- **Responsive (unproven premise)** — invokes a prior action rated T4–T5. This is reported as
  *"applies a consequence based on an unproven threat"* and is **not** excused as a response.

> **Do not delete responsive actions from the analysis.** Treating "every response is
> self-defence" as an exclusion rule erases almost everything for every party, because in a
> long conflict nearly every move answers a previous one. Instead, map the chain and show
> where it starts and where the parties disagree about its first link.

## Step 3 — Two standards, never mixed

- **Guilt standard** (who is responsible?): *in dubio pro reo*. Without T1–T3 evidence, the
  attribution stays **open**. Use for accusations, blame, legal or moral responsibility.
- **Risk standard** (how likely is it to happen?): probability from **base rates** — what the
  actor has actually done before, its capabilities, and the current trend. Use for
  forecasting and escalation risk. A base rate is a record of behaviour, not an accusation.

State which standard you are using. A claim can be "not proven" under the guilt standard and
still raise the probability under the risk standard, and vice versa.

## Step 4 — Facts versus perceptions

Record each party's perception as a separate layer, labelled as perception:

- *Fact layer:* what happened, with tier.
- *Perception layer, party A:* how A's public and leadership read it.
- *Perception layer, party B:* how B's public and leadership read it.

Perceptions explain behaviour and are legitimate data. They never overwrite the fact layer.
When perceptions mirror each other (each side sees its own move as defensive and the other's
as aggression), name it explicitly as a **security dilemma**.

## Step 5 — Interests

For every party, list concrete interests that the outcome affects: financial exposure, loans,
contracts, bases, resources, elections, industry. Apply the same depth to all parties.
Interests do not prove motives, but undeclared interests are a red flag.

## Step 6 — Output format

Use this structure (adapt length to the question):

```
### Question
<restated neutrally>

### Standard used
Guilt | Risk | Both (stated separately)

### Evidence table
| # | Event | Party | Tier | Label | Chain tag | Source & purpose |

### What is established (T1–T3)
### What is attributed but open (T4–T5)
### Perceptions (per party)
### Interests (per party)
### Mirror test
<result of swapping the parties>
### Verdict
<only what the evidence supports; state uncertainty in plain words>
### Corrections
<any earlier statements revised in this conversation>
```

## Collaborative validation mode

If the user asks to validate items together, present **one item at a time** with: fact,
source, tier, purpose, proposed label and chain tag. Wait for the user's decision before the
next item. When the user proposes a criterion, apply it to **every** item for **every** party,
including those already discussed, and show the effect. If a criterion is accepted that
removes nearly all items for all parties, say so plainly: the criterion shows who lacks
evidence, not who is right.

## Disclosures the analyst must make

- **Corpus bias:** most searchable sources are in a few languages and from a few regions.
  Say which side's sources dominate the evidence you found.
- **Recency:** state the date range of the evidence.
- **Search limits:** if a claim could not be checked, say so instead of guessing.

## What this method is not

- Not relativism: established facts (T1–T3) are stated plainly even when one party denies them.
- Not a verdict machine: where the evidence is open, the honest output is "open".
- Not a debate tactic: the same rules apply to the user's own thesis.
