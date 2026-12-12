# Driftwood

Finds documentation that has quietly stopped being true about the code, and measures how
well it did.

Not a linter and not a spell-checker. The target is the class of defect no tool currently
catches: a README that promises a flag the code renamed, a tutorial whose import moved, a
compatibility claim that a `setup.py` change silently falsified two years ago. Docs do not
fail loudly. They just become wrong.

## Why this matters for agent-facing documentation

An agent-facing document is a README, specification, prompt, or instruction file that an
AI agent reads before taking action. The same semantic drift — a document becoming
internally inconsistent after a change — can steer an agent toward the stale instruction
before a person notices it. Driftwood's historical evidence and benchmark make that risk
measurable against a real corpus.

This is an offline detector and benchmark, not a real-time collaborative editor. It reports
evidence that a document may no longer be true about the code; it does not approve a
correction or publish one. A result is a reason to review the source, not permission for an
agent to act on the proposed fix.

## Relationship to Release-to-Learning Radar

[Release-to-Learning Radar](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/RELEASE_TO_LEARNING.md)
is the intake and human-review layer for official-source changes and affected
learning material. Driftwood is the offline evaluator and benchmark for whether
documentation still matches the implementation.

They are intentionally separate. The composed workflow is:

1. The radar identifies a possible source or learning-content change.
2. A human verifies the authoritative source and affected target.
3. Driftwood evaluates documentation/code consistency.
4. A human approves, defers, or rejects the update.

This repository does not fetch provider releases or publish corrections, and
the radar does not replace Driftwood's historical benchmark. The
[public portfolio demonstration](https://julie-elkins.github.io/agent/release-to-learning-radar.html)
shows how the two responsibilities fit together with synthetic data.

**Status: stages 1 through 4 are built and measured. Stage 5 is deliberately not built.** The
ground-truth miner, retrieval, the judge and the run-to-run null run all have numbers below.
What none of them has is a win: every judge arm lost to a free floor, and that is reported here
rather than buried. The null run then took most of this file's margins with it — running the same
command three times with nothing changed moves F1 by **0.160** on 70 cases and **0.131** on 95,
which is wider than every gap stage 3 ever reported, including the losses. What survives is accuracy
against a constant, where the judge is **17.9 points *behind* against a run-to-run width of 2.1
points, both sides measured on the same 95 cases** — the 21-point version of that sentence had a
70-case numerator against a 70-case denominator and was replaced rather than rescaled.
Everything below is a measurement, not a projection — where a number is unreliable, this README
says so, and where a number belongs to a corpus that has since grown, it names the corpus.

That line read **"stage 1 of 5. The retrieval and agent layers are not [built]"** until
2026-09-25 — four stages after it stopped being true, in the front matter of a repository whose
entire purpose is catching documentation that has quietly stopped being true. It is recorded
here rather than silently corrected. The defect was invisible for the same reason the mined
ones are: nothing fails when a status line decays, so nobody reads it again.

---

## Score your own detector against this corpus

If you have built something that flags stale documentation, this repository will tell you
whether it cleared the bars that matter. You need no API key, no clones and none of the
model machinery — just a file of predictions.

```
driftwood bench --predictions yours.jsonl --name my-detector
```

One JSON object per line: `{"example_id": "...", "answer": false}`, where `answer` is true
when your detector says the documentation **was** false about the code at that commit,
false when it says it was not, and null to abstain. Exit status is 0 for admissible, 1 for
not, 2 for a refusal — so it works as a gate in your own pipeline.

**There are three bars, and they are deliberately not a leaderboard.**

| Bar | Why it is there |
|---|---|
| Beat the best **free floor** by more than the measured **run-to-run width** | A detector that edges out a keyword rule by less than this harness moves on its own has shown nothing — and a table sorted by F1 would still rank it first |
| Beat the **constant** on accuracy | `always-not-false` — answer "not stale" every single time — scores **69.5%** here, because most changes invalidate nothing. That is the real competitor, and it is the one most published detectors are never shown against |
| Clear the **chance range** on F1 | Scoring inside the band a random answerer occupies is not evidence of signal |

Fail any of the three and the verdict is **NOT ADMISSIBLE**, which is a different claim from
*worse*: it means the result does not survive this corpus's own error bars.

**Two things the bench refuses to do, both learned here the expensive way.** It will not
score you against floors measured on a different number of cases — the floors move every
time a sheet is labelled, so `always-false` F1 has been 0.444, 0.415 and 0.458 at three
corpus sizes, and the mismatch is checked rather than warned about. And it will not rank an
**abstaining** detector against floors computed on every case, because a detector that
abstains on the hard cases and is right about the easy ones reads as near-perfect on a
denominator nobody agreed to. That is reported as NOT COMPARABLE.

**What is actually scarce here is the labels.** 175 hand-written verdicts across 8 sheets,
155 of them scoreable, on real documentation from five real repositories — plus a
run-to-run width bought twice, which is the number that decides whether any gap is real.
Benchmarks for this problem are otherwise synthetic, and a synthetic corpus cannot tell you
what a real one will.

**And what it does not show, stated before you quote anything from it.** 155 scoreable cases
is small and its positive class is thin. Anchoring cannot be ruled out on one batch, which
was labelled in a session whose stated motivation was needing more positives — the caveat is
written up in full further down rather than parked in a footnote. A result here is a result
on this corpus, not a claim about documentation in general.

The report also prints a **`false_flag_rate`** — the share of no-fault cases flagged anyway.
It is not a bar and does not decide admissibility, but it is the figure to quote next to one.
Roughly seven in ten cases here invalidate nothing, so a detector's real cost is how often it
interrupts somebody over a change that was fine, and F1 is silent about that: it is computed
over the positives and never asks how much noise the negatives absorbed. A detector built and
tuned only on changes known to contain a fault has never been shown this number at all.

---

## The part worth reading: three rounds, wrong three different ways

Drift labels are mined from git history. When a human commit corrects documentation, the
tree immediately *before* that commit contained documentation that was false, and a human
confirmed it by fixing it. That is a label nobody had to hand-write.

Two candidate shapes were mined, because guessing which was cleaner seemed worse than
measuring:

- **Shape A — co-change.** One commit modifies a doc and some code, and the two diffs share
  an identifier.
- **Shape B — doc-only fix.** A commit modifies documentation and touches no code at all.
  The code did not move, so whatever was corrected was already false.

Shape B looked obviously cleaner on paper. Predictions were written down first, every time,
then hand-labelled — 40 cases from one repo, 45 from five, then 20 drawn to settle a
specific question:

| | predicted | round 1 (n=40) | round 2 (n=45) | round 3 (n=20) |
|---|---|---|---|---|
| shape A precision | ~35% | 6/20 = 30% [15%, 52%] | 7/25 = 28% [14%, 48%] | — |
| shape B precision | **~80%** | **0/20 = 0%**, ub 14% | **7/20 = 35% [18%, 57%]** | 5/20 = 25% [11%, 47%] |
| dominant shape-A error | `new` — feature plus its docs | **zero `new`** | **`new`, 8 of 25** | — |

Read down that table rather than across it, because almost every cell overturned something.

**Round 1.** The shape predicted to carry the project produced nothing at all, and `new` —
the failure mode the "only *modified* docs count" filter existed to defeat — did not occur
once. The obvious conclusion was that shape B was dead and `new` was a phantom risk.

**Round 2 falsified both of those conclusions.** Shape B went from provably nothing to the
better-scoring arm, with non-overlapping intervals. And `new` came back as the single largest
shape-A error class. Round 1 had drawn all 40 cases from one repo, and that repo was an
outlier in both respects — so the "lesson" learned from it was an artifact of the sample, and
believing it would have meant deleting the arm that now scores highest.

Note also what round 2 says about round 1's *fix*. Four filters were added between the rounds
and a retention test showed them keeping 6/6 true positives while dropping 14/14 false ones.
That looked decisive. On cases they had not been designed against, shape-A precision went
30% → 28%: **no measurable improvement.** The retention number was fitted to its own test
set, and this is what that costs.

**Round 3 was designed to answer one question**, because round 2 had left rules and corpus
confounded — both changed at once, so neither before/after was attributable to the rules
alone. Twenty fresh shape-B cases from `psf/requests`, the repo that had scored 0/20, under
the current rules. Round 2's shape-B sample happened to contain no `requests` cases at all,
so the two comparisons each vary exactly one thing:

| contrast | holds fixed | varies | result | Fisher p |
|---|---|---|---|---|
| round 3 vs round 1 | repo | rules | 0/20 → 5/20 | **0.047** |
| round 3 vs round 2 | rules | repo | 25% vs 41% | 0.48 |

**The rules get the credit.** Shape B improved on the very repo where it had measured zero,
out of sample, and there is no detectable repo effect left. That confound is retired.

And then the interesting part. Four predictions were recorded before labelling; the point
estimate was called *exactly* — 5 of 20 — and the mechanism behind it was still wrong:

> **The dominant error class is now `unclear`, not `cosmetic`. Round 1 was 12/20 cosmetic and
> the new filters drop all 12.**

Cosmetic went 12/20 → 10/20 (p = 0.75). It is still the largest class; the gain came out of
`unclear` instead. The filters select on *evidence shape* — was a marked-up literal withdrawn,
is this a tutorial renumber — and "cosmetic" is not an evidence shape. It arrives in all of
them. So the filters removed round 1's particular cosmetic cases without reducing the rate at
which the arm admits cosmetic ones, exactly as the fitted retention number had implied and
exactly as the fresh sample denied.

**Being right about the number is not being right about the cause**, and only the error
breakdown could tell the two apart. A harness that reported precision alone would have
scored this round as a clean confirmation.

This is the argument for building the eval harness before the model. Every wrong belief above
was held confidently, was reasonable given the evidence at the time, and was corrected only
by a measurement that did not care what had been predicted.

## One bug, four times — the fourth inside the fix for the first three

Tracing two true positives that a new filter discarded turned up a root cause that had
nothing to do with the filter. `_TOKEN_RE` requires a leading letter and token
normalisation dropped anything `isdigit()`, so **the identifier system was blind to version
numbers.** Two Python-version corrections survived only as the bare noun `python`, which a
platform stoplist then removed. They looked like stoplist casualties; the claim itself had
never been tokenisable.

The same bug appeared twice more:

| documentation change | registered as | why |
|---|---|---|
| `Python 3.7` → `3.8` | no change | version literals unextractable |
| `verify=True` → `verify=False` | no change | `True`/`False` stoplisted as prose |
| `timeout=None` → `timeout=30` | no change | bare integers dropped as digits |

Three instances of one disease: *the token carrying the factual claim was the one the
tokeniser threw away.* The fix is principled rather than a patch — inside a marked-up code
span the stoplist and the digit filter are switched **off**, because there `True` and `30`
are code, not English. All nine cases are regression tests in `tests/test_identifiers.py`.

**Then round 3 found a fourth instance, in the code written to fix the first three.** The
version pattern was `\b\d+(?:\.\d+)+…`, and `\b` does not fire between `v` and `0`. So a
leading `v` did not prevent a match — it *truncated* it, silently, from the second component:

| documentation change | registered as | why |
|---|---|---|
| `v0.5.0` mentioned | `ver:5.0` | the `v` shifted the match start |
| `v1.0.0` → `v2.0.0` | **no change** | both collapse to `ver:0.0` — same token |

That last row is the disease itself, one more time: a version bump written the way projects
actually write it produced two identical tokens, so the correction withdrew nothing and added
nothing. The same pattern also matched `127.0.0.1`, `179.13.100.4` and a MIME boundary
`127.0.0.1.502.21746.1321131593.786.1` — a dotted numeric run is not a version. It is now
capped at three components and absorbs the `v`; genuine four-component versions are the
knowing price of rejecting IP addresses.

Worth being precise about how this was found, because it was not found by reading the regex.
It came out of a single anomalous label — one `new` verdict on a doc-only commit, which the
arm's design says is impossible — and pulling that thread led to the regex four steps later.

## What is honest about the current numbers, and what is not

The unbiased estimates are the ones from rounds 2 and 3, because both were labelled after the
rules were frozen and drawn from cases the rules had not been tuned against:

```
shape A                      7/25 = 28%   95% CI [14%, 48%]
shape B, five repos pooled  12/37 = 32%   95% CI [20%, 49%]
```

Shape B nominally leads, but those intervals overlap almost completely — the ordering of the
two arms is **not** established by this data, and any claim that one is better needs a larger
sample than 85 cases.

One rule change is priced against round 2 and projects shape A to 38%. **That figure is a
hypothesis, not a result**, for the same reason the round-1 retention number was: it was
designed against the cases it is scored on. It gets believed or discarded by a shape-A round 3.

A second change — dropping shape-B cases whose only evidence is a version literal — removes a
class measured at zero and costs no true positive on the sample available:

```
shape B, evidence is only a version literal    0/10 =  0%   [0%, 28%]
shape B, evidence includes a real symbol      12/27 = 44%   [28%, 63%]
true positives lost                           0 of 12
```

**That 44% is a hypothesis too, for exactly the reason the last one was.** Nine of the ten
dropped cases were labelled before the rule existed, which is better than round 1 — but the rule
was designed by reading all ten, so it is still scored on its own design set. Structurally this
is the same shape as the 6/6-kept-14/14-dropped retention that looked decisive and preceded a
30% → 28% no-op. Recognising the pattern is not the same as escaping it.

What is *not* fitted here is the mechanism, which is argued from the arm's structure rather than
from the sample: shape B has no code diff, so a withdrawn version literal has nothing it can be
checked against. That argument would hold even if the ten cases had never been labelled. It is
also why the filter ships **off by default**, with a fresh batch drawn to test it.

The distinction this section keeps making — a measured number versus a number fitted to the
cases that motivated it — is the single thing the eval harness exists to preserve. Every figure
above is marked one way or the other, because the project's own history is that the fitted ones
felt the most convincing at the time.

The recall side is unmeasured throughout. Precision is cheap to estimate from a sample of
what a rule fires on; recall needs to know what it missed, which needs labelled cases the
rule rejected. That work is not done, so **no claim is made here about how much drift this
finds** — only about how much of what it flags is real.

Other limits, stated rather than buried:

- **A doc nobody fixed is not a doc that was correct.** It may be drift nobody noticed.
  Positives here are strong evidence; negatives are weak, and no published false-positive
  rate is meaningful without that caveat.
- **The false-positive denominator exists but has not been used yet.** Until now the only
  negatives were *matched* ones — the same doc/code pair one commit after the fix — and those
  cannot measure a false-positive rate at all, because in a matched negative the doc genuinely
  *is* about that code. A detector that fires on every pair scores well on them. The corpus now
  also carries pairs that never co-changed, in two tiers reported separately: random pairs
  whose paths suggest nothing (a floor), and pairs whose paths look related but have no shared
  history (much closer to what retrieval will hand the detector). No detector exists yet, so
  there is no number here — only a denominator that will support one.
- **The first 40 cases all came from one repo**, `psf/requests`, which turned out to be an
  outlier. Measured on the pre-filter corpus it yielded 61 shape-A positives against 785
  shape-B — 12.9:1 — where every other repo was balanced or the reverse (pydantic 809:348, a
  ratio of 0.4). Shape A was being judged from the one repo that barely produces it. The
  corpus is now five repos and the sampler takes a `--repo` filter so a draw cannot silently
  come from one again. (Those ratios are from the corpus as it stood when the confound was
  found; the shape-B filters below have since cut that arm by about 4x, so the current
  manifests show different absolute counts.)
- **`doc_literals_only` trades recall for precision knowingly.** A doc naming a symbol in
  bare prose without backticks is invisible to shape B. The two shape-B filters together cut
  that arm from 2788 candidates to 523 — 5.3x — and the decision was taken when shape B had
  zero demonstrated positives, so precision was the only measurable quantity. Round 2 then
  found 7 positives in the surviving set, which means the cut can no longer be assumed free:
  a 5.3x reduction on an arm that does contain real drift is now a recall risk nobody has
  measured.
- **The English and platform stoplists are hand-built and will miss whole families.** A
  known live example: a reworded sentence still leaks the token `well`. A general scan for
  non-ASCII characters also turned up a corrupted entry — `from` had a stray CJK character
  glued to it, so the stoplist held the nonsense token `from给` and not `from`. Inert, as it
  happens: `from` is a Python keyword and the keyword stoplist caught it anyway, and the
  tokeniser's `[A-Za-z_][A-Za-z0-9_]*` could never emit a token containing that character. But
  it was invisible to reading and to 43 tests, and only a scan found it. Measured at 0
  occurrences across 2134 shape-A positives before being fixed; the stoplists are now
  ASCII-clean.

## Stage 2: retrieval, and what a shuffled ranking is for

The mined pairs are relevance judgements: a doc and a code file that co-changed while sharing an
identifier is a human-confirmed statement that the doc makes a claim about that code. So the
question "given a documentation file, can we find the code it is about?" has 1025 judged queries
without anybody labelling anything new. That is the retrieval step the pipeline needs — an agent
holding a doc claim has to fetch the code to check it against.

Three arms, none of them a model. `path` matches filename tokens. `lexical` ranks by IDF-weighted
identifier overlap. `shuffle` ranks at random, forty times, and is the reason the other two are
readable at all:

```
repo                ranker            pool~    n    R@1    R@5   R@10    MRR
encode/httpx        shuffle (floor)      24  148   0.04   0.20   0.41   0.25
encode/httpx        path                 24  148   0.03   0.34   0.58   0.27
encode/httpx        lexical-ablated      24  148   0.26   0.59   0.82   0.67
pallets/flask       shuffle (floor)      35  396   0.04   0.20   0.36   0.19
pallets/flask       path                 35  396   0.09   0.14   0.34   0.19
pallets/flask       lexical-ablated      35  396   0.36   0.66   0.82   0.66
pydantic/pydantic   shuffle (floor)     101  346   0.01   0.05   0.11   0.10
pydantic/pydantic   path                101  346   0.13   0.18   0.25   0.31
pydantic/pydantic   lexical-ablated     101  346   0.18   0.40   0.57   0.47
fastapi/fastapi     shuffle (floor)     685   82   0.00   0.01   0.01   0.02
fastapi/fastapi     path                685   82   0.09   0.25   0.28   0.21
fastapi/fastapi     lexical-ablated     685   82   0.28   0.49   0.61   0.45
```

**A shuffled ranking scores recall@10 = 0.41 on `encode/httpx`.** Its candidate pool is 24 files
and a query has several right answers, so drawing ten at random finds one about half the time.
The first version of the lexical ranker scored 0.25 there — *below chance* — and without the
shuffle arm that would have been written down as "25% recall@10", a number with a percent sign
on it and nothing wrong with it on its face. The floor is per repo and computed on each query's
own pool, because a 24-file haystack and a 685-file haystack are not the same measurement and a
mean across them describes the corpus rather than the ranker.

The trial spread does the second job. Forty shuffles on flask give recall@10 between 0.32 and
0.40; that range is the noise floor of the metric on this data, so a gain smaller than it has
not been shown to be a gain. It is the same discipline as putting a Wilson interval on a
precision figure instead of quoting the point estimate.

**`path` is not shown to work on two of five repos.** On flask it lands at 0.34 against a 0.36
floor and its MRR exactly equals the floor's; on `psf/requests` it sits inside the noise range.
It earns its keep on fastapi and pydantic, whose docs mirror their module layout. One baseline,
two opposite verdicts, and only the per-repo breakdown shows it.

### The number that was too good, and the ablation that priced it

`lexical` reaching recall@10 = 0.85 should not be believed on sight, because the ground truth
was **mined using identifier overlap** and this ranker scores by identifier overlap. The labels
were selected for the signal being tested. That is structurally the same error as quoting a
retention figure computed on the cases its filter was designed against, which this project has
now done three times.

It is also, unusually, testable: every record names the identifiers the miner accepted as its
reason, so the eval runs a fourth arm with exactly those tokens struck out of the query — the
same ranker, the same tree, the same IDF, a strictly harder task.

```
                    lexical   ablated
encode/httpx  R@10     0.86      0.82
pallets/flask R@10     0.85      0.82
psf/requests  R@10     0.81      0.76
fastapi       R@10     0.63      0.61
```

Two to five points. The circularity is real and small, and **this is the first time in the
project that a suspected fitted number came back mostly clean once it was actually priced.**
Every figure quoted above is the ablated one.

What the ablation does *not* cover, stated plainly: it removes the specific tokens the miner
matched on, not the selection effect. Shape A picks doc/code pairs that were lexically related
enough to share a changed identifier, so the whole *population* of queries may be easier than a
random doc/code relation is. Settling that needs relevance judgements produced without lexical
overlap — hand-labelled doc→code pairs — and that has not been done, so no claim is made here
about performance on docs the miner would never have paired.

The strongest evidence is fastapi's, and for a reason worth noticing: its floor is 0.01, so
recall@10 = 0.61 on a 685-file pool is a 60x lift, where httpx's headline 0.82 is a 2x lift over
a floor of 0.41. The largest haystack produces the least impressive number and the most
convincing one.

### Two design decisions that cost more than they look

**Each query is scored on the tree its judgement was made at**, not on one recent sha per repo.
The recent-sha version was written first and was cheaper. It cost 64% of flask's judged pairs and
30 of requests' 36, because both projects moved to a `src/` layout inside the mining window and
`requests/adapters.py` is not a path that exists any more. That loss is not attrition — it
deletes exactly the core library modules and keeps `setup.py` and `docs/conf.py`, leaving a
sample biased toward the odd pairs while still reporting a confident number. Scoring at the
judged sha loses nothing: `lost = 0` for all five repos, and the corpus went from 127 queries
to 1025.

Following the renames instead was tried and rejected, and the reason is a good one. `git diff -M`
between the two trees returns three renames for `psf/requests`, of which two are wrong:

```
R100  requests/packages/urllib3/contrib/__init__.py  ->  tests/testserver/__init__.py
R100  docs/dev/internals.rst                         ->  src/requests/py.typed
```

Both pairs are near-empty files, so git's similarity scoring rates them identical. It never found
the real module moves. A remap built from that would have scored a documentation file against
`py.typed`, at 100% confidence, silently, forever.

**`path`'s first version was confidently wrong rather than weak**, and the difference matters.
It matched any shared path token, directory names included. Every flask doc lives under `docs/`,
most flask doc paths reduce to that one token once pieces under four characters are dropped
(`docs/api.rst` → `{docs}`), and `docs/conf.py` is the shortest pool path sharing it — so the
length normaliser gave `docs/conf.py` rank 1 for **388 of 396 flask queries**. A shared token now
has to involve at least one of the two filenames, on the general ground that a directory both
files merely sit in says nothing about *which* file. Fixing it moved fastapi's MRR from 0.15 to
0.21 and left flask at the floor — so flask's verdict survived the correction, but a broken
baseline understates the bar every later model has to clear, which is the entire reason for
measuring a baseline.

## Stage 2b: the embedding arm lost to the free baseline, five repos out of five

The result first, because it is the interesting part. `dense-ablated` against
`lexical-ablated` — the two comparable rows — on `BAAI/bge-small-en-v1.5`, chunked 1600/200,
max-pooled over chunk pairs:

| repo | pool~ | n | dense R@10 | lexical R@10 | dense MRR | lexical MRR |
|---|---|---|---|---|---|---|
| encode/httpx | 24 | 148 | 0.77 | **0.82** | 0.50 | **0.67** |
| fastapi/fastapi | 685 | 82 | 0.52 | **0.61** | 0.39 | **0.45** |
| pallets/flask | 35 | 396 | 0.76 | **0.82** | 0.56 | **0.66** |
| psf/requests | 23 | 53 | 0.62 | **0.76** | 0.30 | **0.37** |
| pydantic/pydantic | 101 | 346 | 0.35 | **0.57** | 0.30 | **0.47** |

The dense arm works — fastapi's 0.52 R@10 on a 685-file pool against a shuffled floor of 0.01 is
real retrieval, not noise. It simply loses to IDF-weighted token overlap with no dependencies, on
every repo, on both metrics.

**Two-thirds of that is not individually readable, and saying so is the point.** Compared against
each repo's own noise range, only pydantic (0.22 gap vs 0.06 spread) and fastapi (0.09 vs 0.04)
show a loss larger than the metric's noise on this dataset; httpx, flask and requests are all
inside it. What carries the conclusion is not any single repo but that the direction is consistent
**five for five**, which a sign test puts at p ≈ 0.03. Three of these repos, reported alone, would
be "not shown".

**The comparison that was pre-registered and then not made.** pydantic's dense arm falls 0.47 →
0.35 R@10 under ablation where lexical only falls 0.59 → 0.57, which looks like the dense arm
leaning far harder on the miner's own evidence tokens. That inference is unavailable, and it was
written down as unavailable *before* the run: the dense ablation redacts words from text, the
lexical one subtracts tokens from a set, and deleting `HTTPTransport` perturbs the sentence around
it. A harsher intervention producing a larger drop is not evidence of more circularity.

### Worse overall is not the same as useless, so that was measured too

A ranker can lose on average and still be right about cases the winner misses — that is the whole
premise of hybrid retrieval. `scripts/complementarity.py` tests it as hit@10 per query, both arms
ablated:

```
repo                    n  both lex only dense only neither  lex@10  union  lex@20 union wins
encode/httpx          148   133        7          1       7    0.95   0.95    0.99         no
fastapi/fastapi        82    49       10          6      17    0.72   0.79    0.80         no
pallets/flask         396   332       24         10      30    0.90   0.92    0.96         no
psf/requests           53    35        7          2       9    0.79   0.83    0.96         no
pydantic/pydantic     346   179       82         14      71    0.75   0.79    0.85         no
```

Dense does find queries lexical misses — 1 to 14 per repo, and a union of the two top-10s lifts
hit@10 by 1 to 7 points. **That lift is an artefact of the budget, not a property of the ranker,
and the last column is the control that shows it.** A union of two top-10s inspects twenty files,
so the honest comparison is not lexical@10 but *lexical@20* — the other thing the same budget
buys. Lexical@20 wins on all five repos, `psf/requests` by 0.96 to 0.83. More lexical results are
worth more than dense results, so the dense arm does not earn its half of the candidate budget
either.

Without that control every second ranker that is not actively harmful shows a lift, and the lift
is the budget. It is the same failure the shuffled floor exists to catch, one level up: a number
that goes up for a reason that has nothing to do with the thing being tested.

### What this does and does not license saying

It does **not** show that embeddings lose at doc→code retrieval. The ground truth is shape-A
mined pairs, and shape A only ever proposes a doc and a code file **that already share an
identifier** — so the corpus is selected for precisely the signal the lexical ranker consumes.
The dense arm is being asked to win on the other arm's home ground. The already-documented weak
ablation is the same limit seen from the other side: striking evidence tokens bounds one
circularity channel and cannot touch the selection effect.

So the finding is narrow and real: **on identifier-overlap-selected ground truth, a 384-dim
general-purpose text encoder is not worth its dependencies.** Testing the embedding hypothesis
needs ground truth this mining rule did not select — a ground-truth problem, not a modelling one,
and the reason stage 2c sits ahead of `bge-m3` in the roadmap. Buying a model 17x the size to win
on a corpus built around the competitor's strength would answer a question nobody asked.

Stage 2c has since built that ground truth and scored it. **It half-confirms this section and
half-contradicts it**, which is written up below rather than folded into the numbers above.

### The design, and the measurement that set it before any model was installed

Everything below was settled before the numbers above existed, and each choice would have gone
the other way by default.

**The default design does not survive the corpus.** Embed each file, embed the doc, take a
cosine — that requires both to fit in the encoder's window, and neither does. Code files have a
median of 7.9k characters and a 90th percentile of 47k; 17% exceed roughly 8k tokens and the
largest is 396k characters. Docs are no smaller: median 11.6k characters, with 94% over 2000. So
something has to give, and the two candidates are truncate or chunk.

**Truncation was priced with the free ranker, before committing to either.** `Lexical` can be
handed a shortened file just as easily as a model can, so the cost of a truncating design was
measurable for the price of two extra eval runs:

```
MRR, ablated       full   8000 chars   2000 chars (~512 tokens)
encode/httpx       0.67         0.51         0.45
pallets/flask      0.66         0.52         0.36
pydantic/pydantic  0.47         0.38         0.30
psf/requests       0.37         0.25         0.20
fastapi/fastapi    0.45         0.33         0.34
```

**A third to a half of the retrieval signal is not in the first 512 tokens of a code file.** A
truncating dense arm would therefore start handicapped below the free baseline, and would lose
for a reason that has nothing to do with embeddings — the experiment would run, produce a number,
and answer a different question than the one asked. So both sides are chunked at 1600 characters
with 200 of overlap, and nothing is dropped. The overlap is what keeps a definition that lands on
a window boundary intact *somewhere*, a loss that is otherwise invisible in the score.

That measurement is now a regression test rather than a paragraph:
`test_a_match_at_the_end_of_a_long_file_still_ranks_first` fails if someone later optimises this
by embedding only the head.

**Scoring is max over (doc chunk, code chunk) pairs — two maxes, no mean.** Justified by what a
positive actually *is* here: the doc makes one claim, about one function, in one file. Mean-pooling
either side averages that against every unrelated paragraph in a 12k-character document and every
unrelated method in a 47k-character module, diluting the exact localised match the label is about.
This is late interaction at chunk granularity rather than token granularity — ColBERT's MaxSim
reasoning, done coarsely because the vectors have to fit in memory on a laptop. The cost is
recorded: a file that merely *mentions* the right symbol once scores as highly as one built around
it. Term frequency has the same weakness in `Lexical`, and it is written down in both places.

**The cache is keyed on content, and stamped.** Queries are scored at the tree their judgement was
made at, which means 629 distinct trees — but only 8148 unique code blobs behind them, because most
files are byte-identical from one sha to the next. A path-keyed cache would miss nearly every one of
those hits and turn minutes into hours. The subtler half is the stamp: the model id and the chunking
parameters are folded into the key *and* written into the file, and a mismatch refuses to load.
Changing the chunk size changes no shape, no column and no schema, so a cache that ignored it would
keep serving vectors built under the old windows and the run would look entirely clean. Cosines
between two different encodings are finite, plausible and meaningless, and nothing downstream can
detect them — refusing is the only safe behaviour.

**The dense ablation redacts text; the lexical one subtracts tokens. These are not the same
operation.** `Lexical` can remove the mined evidence tokens exactly, because it consumes tokens.
A model consumes text, so the only available analogue is deleting the words — which perturbs the
sentence around them too. The dense ablation is therefore *strictly harsher* than the lexical one,
and **a wider dense gap is not by itself evidence of more circularity.** This is written here, in
the module docstring, and in the eval's own output, because the two gaps will be printed in
adjacent rows and that invites exactly the wrong inference.

**The bar was `lexical-ablated` per repo, not the shuffled floor**, and it was set in writing
before the run. Beating a shuffled ranking is not an achievement — `path` failed to do it on two
repos, but a free tokeniser clears it comfortably. Naming fastapi's 0.61 R@10 in advance is what
makes the result above a finding rather than a disappointment: had the bar been the floor, the
dense arm's 0.52 against 0.01 would have been written up as a success.

The whole arm is an optional extra (`uv sync --extra embed`), so stages 1 and 2 stay regenerable
in CI years from now without resolving an inference stack.

## Stage 2c: the ground truth the 5/5 result needs, and the plan it falsified

The 2b loss is confounded with how the corpus was built. Shape A proposes a doc/code pair only
when the two already share an identifier, so the ground truth is selected for exactly the signal
`Lexical` scores with, and "embeddings lose at doc→code retrieval" is not a claim that measurement
supports. Stage 2c builds judgements that rule never touched: **documents read by a person, with
the repository's whole code pool as the candidate list.**

18 documents were sampled and labelled by hand. **The result splits: the MRR ordering survives,
the recall ordering reverses, and neither is readable at this sample size.** Details below the
design, because the design is what makes the numbers mean anything.

**The stage as first specified does not exist, and the check that showed it took four minutes.**
The roadmap line above used to read "hand-labelled pairs sharing no identifier." Across the 2135
pairs already judged, that population is **2 pairs** — 0 of 343 in httpx, 0 of 180 in fastapi,
0 of 727 in flask, 0 of 75 in requests, 2 of 810 in pydantic — with a median pair sharing 18 to
65 identifiers. At file granularity a 10k-character document and a 5k-character module share
tokens regardless of what either is about. So overlap is not a usable partition here, and the
answerable question is not *pairs with no overlap* but **pairs no overlap rule selected**.

### Who proposes the candidates decides the answer

Two cheaper designs were rejected, and the reasons are the design:

- **Label a ranker's top 10.** This measures whether that ranker's suggestions are good. A pair
  the dense arm finds and the lexical arm misses can never enter the corpus, so whichever ranker
  generates the candidates wins the evaluation it is then graded by.
- **Label random pairs.** Unbiased and unaffordable: pools run 22 to 685 files with a handful
  relevant, a positive rate near 1%, so thirty judgements would return roughly zero positives.

The unit of judgement is therefore the **document**, and the candidate set is the repository tree
— which has no opinion. Every pair either ranker could return is reachable, including pairs
neither one ranks.

### Four decisions in the sheet itself

18 documents, six each from httpx, requests and flask, sampled uniformly at a recorded seed from
one pinned tree per repo.

- **`NONE` is an answer, and it is distinct from an unmarked case.** A doc that makes no claim
  about any specific module is a real judgement. Both have zero ticked files, and scoring an
  unmarked case as "about nothing" would add a query every ranker necessarily loses — dragging
  recall down by an amount set by what the sample happened to draw, and reporting it as a fact
  about the rankers.
- **A freehand `EXTRA:` line**, so the checklist cannot cap the answer at what was listed.
- **The sample is a shuffled prefix, not `random.sample`.** Equally uniform, but nested: at the
  same seed, nine documents per repo contains every one that six chose. Sheets get extended when
  `NONE` turns out common, and a redraw would strand judgements already made. What that does not
  license is drawing twice and reporting the nicer answer — extending is only sound because every
  drawn case is labelled and counted, so the stopping rule is a query count fixed in advance.
- **Both the documents and the entire code pool are written to disk.** The clones are bare, so
  there is no working tree to open, and "does this document make a claim about this module" is
  usually not answerable from the document alone.

### No ablation here, and that is correct rather than missing

The ablation arm exists to bound circularity injected by the mining rule — it strikes the tokens
that caused a pair to be proposed. These pairs were proposed by a person reading prose, so there
is no such channel and nothing to strike. Every query carries empty evidence, pinned by a test,
and the ablated rows are dropped from the output rather than printed as byte-identical copies of
their unablated twins. A duplicated row in a results table reads as a measurement that was made.
**The 2c rows are compared against the *ablated* rows of the 2b table.**

### The result: 18 documents, 14 scoreable queries, a split verdict

All 18 cases were answered. **Four were marked `NONE`** — requests' `install.rst`,
`contributing.rst` and `community/recommended.rst`, and flask's `patterns/mongoengine.rst`:
installation guides, contribution process, and a third-party integration recipe, all of which make
claims about the world outside the tree rather than about a module in it. That is 22% of the
sample, which is the whole argument for `NONE` being a first-class answer — scored as queries they
would have pulled every ranker's recall down by a quantity set by the draw.

| repo | n | ranker | R@1 | R@5 | R@10 | MRR |
|---|---|---|---|---|---|---|
| encode/httpx | 6 | shuffle (floor) | 0.05 | 0.22 | 0.46 | 0.38 |
| | | *noise range* | *0.00–0.21* | *0.09–0.40* | *0.28–0.63* | *0.18–0.57* |
| | | path | 0.00 | 0.53 | 0.70 | 0.27 |
| | | lexical | 0.15 | **0.70** | 0.94 | **0.81** |
| | | dense | 0.15 | 0.64 | **0.96** | 0.76 |
| pallets/flask | 5 | shuffle (floor) | 0.03 | 0.14 | 0.28 | 0.31 |
| | | *noise range* | *0.00–0.15* | *0.03–0.35* | *0.13–0.54* | *0.12–0.60* |
| | | path | 0.08 | 0.08 | 0.08 | 0.43 |
| | | lexical | **0.17** | **0.49** | 0.68 | **0.82** |
| | | dense | 0.12 | 0.44 | **0.78** | 0.73 |
| psf/requests | 3 | shuffle (floor) | 0.06 | 0.24 | 0.47 | 0.39 |
| | | *noise range* | *0.00–0.17* | *0.00–0.58* | *0.17–0.83* | *0.10–0.72* |
| | | path | 0.00 | 0.08 | 0.42 | 0.17 |
| | | lexical | **0.33** | **0.83** | **0.92** | **1.00** |
| | | dense | 0.08 | 0.50 | 0.83 | 0.49 |

**On MRR the 2b direction survives: lexical wins 3 of 3.** Where the first correct answer lands is
the metric the pipeline actually spends money on, and on ground truth no overlap rule selected,
IDF-weighted token overlap still puts it earlier than a 384-dim encoder. The 5/5 result was
therefore not purely a selection artefact — which is the one thing 2c was built to find out.

**On recall@10 it reverses: dense wins 2 of 3** (httpx 0.96 vs 0.94, flask 0.78 vs 0.68), having
lost 3 of 3 on these same repos in 2b. Dense *finds* relevant files that lexical does not and
*orders* them worse — the same find-but-don't-rank pattern `scripts/complementarity.py` measured
independently, arrived at here from a different corpus and a different metric.

**Nothing in the table is individually readable, and the per-query view says why.** Every
dense-vs-lexical gap sits inside its repo's noise range; the widest, requests' 0.51 MRR, is inside
a 0.62-wide range. Decomposed to the 14 queries, **8 are ties at MRR 1.00** — both rankers put a
relevant file first, so the task as sampled is easy and the entire difference lives in 6 documents.
Paired per query: lexical takes MRR 5–1, dense takes R@10 5–2. Sign tests give p ≈ 0.11 and
p ≈ 0.23; the repo-level 3/3 on MRR gives p ≈ 0.125. **This is a direction, not a result.** And
requests' MRR gap is one document — `community/faq.rst`, where lexical scores 1.00 and dense 0.12.
One doc out of three carrying a repo's headline number is what n=3 looks like from the inside.

**The magnitudes are not comparable across the two corpora, only the orderings.** Lexical's MRR
here (0.81 / 0.82 / 1.00) towers over its ablated MRR on the mined corpus (0.67 / 0.66 / 0.37),
and almost none of that is retrieval getting better:

| repo | 2c relevant/query | mined relevant/query | 2c pool~ | mined pool~ |
|---|---|---|---|---|
| encode/httpx | 4.00 | 2.32 | 23 | 24 |
| pallets/flask | 4.40 | 1.84 | 35 | 35 |
| psf/requests | 3.33 | 1.42 | 22 | 23 |

A person reading a document marks about twice as many files as the miner proposes for it, out of an
identically-sized pool. Twice as many correct answers makes hitting one at rank 1 roughly twice as
easy, so MRR rises mechanically; recall@k, needing to cover a doubled denominator, gets *harder*.
Dense holding roughly its 2b recall against twice the denominator is the quieter half of the
reversal above. The two corpora differ in ground-truth provenance and in relevant-set size — not
in pool size, which is the confound that would have been fatal and is the one that is absent.

`path` collapses on flask: R@10 of 0.08 against a floor of 0.28, meaningfully *below chance*. Its
whole signal is filename-to-filename token overlap, and flask's docs are named for tasks
(`errorhandling`, `templating`) while its modules are named for structures (`app.py`, `blueprints.py`).
A bare 0.08 reads as a weak baseline; only the floor shows it is an actively misleading one.

### The limitation, stated because it is not recoverable

**pydantic (267 code files) and fastapi (685) are excluded** — a checklist that long is not a
usable instrument. Those are the only two repos where the dense loss was individually readable
against its noise range. 2c could therefore test whether the ordering survives ground truth the
mining rule did not select, and it did; it **cannot confirm or overturn the readable half of the
5/5 result**, and the split verdict above must not be read as doing either. The three repos 2c
covers are exactly the three that 2b already reported as "not shown" individually.

With three to six queries per repo the noise ranges came out 0.35 to 0.62 wide, and that width is
the finding rather than something to average away. The honest summary of the whole two-stage
exercise is that **the direction has now been observed on two corpora selected two incompatible
ways, and has not once been observed at a magnitude larger than its own noise.** Fixing that needs
more labelled documents, not a better model — which is what makes 2d (a reranker over `lexical`'s
top 20, scored on both corpora) the next thing worth building and `bge-m3` still not worth buying.

*Superseded in one clause, by stage 2d below.* "Not once at a magnitude larger than its own noise"
was true of both corpora available here and is no longer true: run on the mined corpus, the
reranker loses readably on pydantic's four metrics and on the R@1 and MRR of two more repos. The
rest of the paragraph stood up — it was the extra labelled documents that made the magnitude
legible, not a bigger model.

Two silent defects in already-shipped code surfaced the first time the new command printed a
table, both in the results footer: it named the module's default trial count rather than the
run's, so a low-trial run claimed forty trials and understated its own noise range; and it
explained the `lexical-ablated` row whether or not that row existed, implying numbers had been
bounded for circularity when they had not. Both are now parameterised, gated, and tested.

## Stage 2d: term frequency, one readable gain in five, and four predictions that cost nothing to keep

`Lexical` scores IDF-weighted **set** overlap — a token is present or it is not. Its own docstring
named the missing increment and the weakness it would fix: set overlap has no notion of a token
being *central* to a file, so two incidental shared helpers outrank one class named eleven times.
`LexicalTF` adds BM25's saturating factor `tf / (tf + k1)` on the candidate side and nothing else.

**One lever, and the nesting is what makes that checkable.** IDF unchanged (still document
frequency, so the weighting is not itself a function of term frequency). Length normaliser
unchanged — still the square root of the candidate's *distinct* token count; normalising by total
length against the pool average is full BM25 and a second experiment. Query side untouched, so the
ablation arm measures exactly what it measured before. As `k1 → 0` the factor is 1 for every token
present at all and the score collapses onto `Lexical`'s **exactly**; a test pins that by ranking
this repository's own source tree with both and asserting identical order, including the
zero-scoring tail. A loss is therefore attributable to term frequency rather than to a rewrite.

The saturating form is chosen *because* of the docstring's argument, not despite it. "A doc
mentioning `HTTPTransport` once is about the transport module, and it being mentioned eleven times
in the code does not make it more so" is an argument against **raw** term frequency — which is what
a first attempt reaches for — and not against a bounded one.

### The result, and it is one repo out of five

fastapi, 685-file median pool, 82 queries:

| arm | R@10 | MRR |
|---|---|---|
| `lexical-ablated` | 0.606 | 0.455 |
| `lexical-tf(k1=1.2)-ablated` | **0.649** | **0.484** |
| Δ | +0.043 | +0.029 |
| noise width on this repo | 0.037 | 0.027 |

Both clear their noise width, and both clear it *barely*. On the other four repos every gap is
inside noise, and on httpx, requests and pydantic the MRR sign is negative. So: **term frequency
buys a readable gain on the 685-file pool and nothing that can be shown anywhere else.** That repo
is the hardest of the five and the one where the dense arm's loss was also individually readable,
which is the only reason the cell is worth reporting rather than being the best of thirty.

`lexical-tf` does not become the baseline. One readable repo of five does not replace the floor
every committed number is measured against, so it is an extra row and `--tf-k1` stays off by
default — a run without it prints a table byte-identical to the committed ones, which is what makes
two months' results diffable by eye.

### Four predictions written before the run, and the run was free

Free is the reason they were written down. A no-cost experiment can be re-run until it agrees with
whatever was hoped for, and nothing in the artefacts would record that it had been.

1. **FALSIFIED — on the repo the prediction named as most likely to falsify it.** "No repo moves
   further from `lexical` than its own noise width." True on four, false on fastapi. Naming fastapi
   in advance, because its 0.027 width was the narrowest of the five, is the whole difference
   between this being a result and being a fishing expedition.
2. **HALF CONFIRMED, and the confirmed half was not worth writing.** Predicted positive on both
   large pools; fastapi (685) yes, **pydantic (101) negative**. The small-pool half was predicted
   "ambiguous" and came out ambiguous — but a prediction of ambiguity cannot fail, and one of five
   slots went to it.
3. **CONFIRMED, and this is the one that had to hold.** The `lexical` − `lexical-ablated` gap did
   not widen: 0.012→0.014, 0.021→0.018, 0.019→0.018, 0.025→**0.013**, 0.018→0.018. Term frequency
   is not amplifying the mining rule's own evidence tokens, which is how this experiment could
   have produced a number that looked like retrieval and was circularity.
4. **CONFIRMED.** The 2c hand-labelled corpus cannot answer this either way. 14 queries; two repos
   unchanged to two decimal places and requests 1.00 → 0.83 MRR against a noise range 0.62 wide.
   That move is **one query slipping from rank 1 to rank 2 out of three** — (1/3)(1 − 1/2) = 0.167
   — which is what n=3 looks like once it is written as a number with two decimals.

A fifth prediction covered a k1 sweep over {0.5, 1.2, 2.0} and was **confirmed**: the largest
spread across the three settings was 0.030 MRR against that repo's 0.138 width, and every cell on
every repo sits inside the noise. There is no best k1 in this data; 1.2 is kept because BM25 uses
it, not because it won. The sweep does show one thing that is not noise even though its magnitude
is unreadable — **the sign is consistent within a repo across all three settings**, rising
monotonically with k1 on fastapi and flask and falling monotonically on the other three. The
direction is a property of the repo. It is not pool size (flask is 35 files and rises, pydantic is
101 and falls) and no mechanism is claimed for it here.

### What it changes for the reranker, which is the next thing

The bar on fastapi is now `lexical-tf(k1=1.2)-ablated` R@10 0.649 rather than 0.606 — raising the
bar before building the thing that has to clear it is why this ran first. It also left the
candidate-set decision needing re-measurement rather than re-deciding, since "lexical@20 is the
best candidate set on all five repos" was asserted from a table that stopped at k=10; `--ks` now
exists and the next section is that measurement. The binding cap is untouched either way: 13% of
queries are missed by every arm at k=10, and reranking cannot surface what retrieval never
returned.

### The reranker's ceiling, measured before the reranker exists

Stage 2d's reranker was designed to run over `lexical`'s top 20, on the grounds that lexical@20 is
the best candidate set on all five repos. That was an extrapolation — the eval reported k up to 10.
It now reports k=20, and the extrapolation does not survive contact:

| repo | pool~ | top-20 is | best free R@10 | ceiling R@20 | headroom | R@10 noise | must capture |
|---|---|---|---|---|---|---|---|
| psf/requests | 23 | 87% | 0.76 | 0.94 | +0.187 | 0.349 | **impossible** |
| encode/httpx | 24 | 83% | 0.82 | 0.97 | +0.154 | 0.168 | **impossible** |
| pallets/flask | 35 | 57% | 0.83 | 0.93 | +0.103 | 0.077 | 75% |
| pydantic/pydantic | 101 | 20% | 0.57 | 0.73 | +0.162 | 0.060 | 37% |
| fastapi/fastapi | 685 | 3% | 0.65 | 0.71 | +0.059 | 0.037 | 62% |

Two things fall out, and both are about the design rather than about any model.

**On httpx and requests, a perfect reranker over the top 20 cannot produce a readable gain.** The
whole headroom between the best free arm at k=10 and the ceiling at k=20 is smaller than the
metric's noise width on that repo. Not unlikely — arithmetically unavailable. And on those two
repos "top 20" is 83% and 87% of the entire code pool, so it is not a shortlist at all; a reranker
there re-does the retrieval on a pool where a *shuffled* ranking already reaches R@20 of 0.81 and
0.66. Those are two of the three repos the hand-labelled corpus covers, which means that corpus is
the one least able to say anything about this stage.

**pydantic is the most favourable repo, not fastapi** — 37% of its headroom against fastapi's 62%
and flask's 75%. And which ranker feeds the reranker turns out not to be a decidable question:
`lexical-ablated@20` against `lexical-tf@20` is 0.97/0.97, 0.70/0.71, 0.93/0.93, 0.94/0.94,
0.70/0.73, every difference inside its own noise width. Term frequency, meanwhile, already took
44% of fastapi's total available headroom for free — R@10 0.606 → 0.649 against a ceiling of 0.70
— which is why the cheap experiment ran first.

A run that reports "the reranker gained 0.04 R@10 on httpx" would look like a result and would be
noise on a pool the floor nearly saturates. The table above is what stops that being written.

### The reranker itself: built, priced, and a loss on the corpus it could be run on

`rerank(lexical@20)` reorders `lexical`'s top 20 with a cross-encoder — `ms-marco-MiniLM-L6-v2`,
free and local — and leaves position 21 onward in base order. That split is the measurement rather
than an optimisation: **R@k for every k ≥ 20 is the base ranker's by construction**, so R@20 is
pinned and the only movable quantities are R@1, R@5, R@10 and MRR. The results table prints a
footer saying so, because a row where R@20 matches the baseline exactly looks like a model that
did nothing and is in fact a number that cannot move. A test asserts the invariance, including
against a deliberately inverted scorer, rather than trusting the argument.

Its chunking is **800/100, not the dense arm's 1600/200**, and that is forced rather than tuned. A
bi-encoder gives each side its own 512-token window; a cross-encoder reads both sides inside *one*
512-token window. Reusing 1600 would truncate roughly two thirds of every pair — the exact failure
the dense arm was designed around, reintroduced by inheriting its numbers. Measured on real httpx
chunks, a pair at 800/100 tokenises to min 262, median 461, max 509. Pooling is max over
(doc chunk, code chunk) pairs, matching `Dense` exactly so that a difference between the two arms
is attributable to the model and not to the pooling. The price of that parity is quadratic, and the
price is the second thing that was measured before the score.

**What it costs to run on the mined corpus, counted with a stub before any weights were loaded:**

| repo | queries | pool~ | forward passes | duplicate | unique | unique/query | hours |
|---|---|---|---|---|---|---|---|
| psf/requests | 53 | 23 | 414,669 | 24% | 314,324 | 5,931 | 0.5 |
| encode/httpx | 148 | 24 | 1,257,329 | 19% | 1,017,947 | 6,878 | 1.7 |
| fastapi/fastapi | 82 | 685 | 1,452,280 | 8% | 1,329,271 | 16,211 | 2.3 |
| pallets/flask | 396 | 35 | 4,731,602 | 15% | 4,044,683 | 10,214 | 6.9 |
| pydantic/pydantic | 346 | 101 | 24,697,850 | 8% | 22,632,907 | 65,413 | **38.3** |
| **total** | 1025 | | **32,553,730** | 9.9% | **29,339,132** | | **49.7** |

Hours are unique passes at 164 pairs/s, which is the measured rate — 47 hours of that total is
model time and the surrounding code is not the cost. Throughput was benchmarked on real pydantic
and httpx chunks rather than random bytes, because token length is the whole variable:

| device | precision | batch | pairs/s | full corpus |
|---|---|---|---|---|
| mps | fp32 | 64 | **164** | 49.7 h |
| mps | fp32 | 256 | 113 | 72.1 h |
| mps | fp16 | 64 | 207 | 39.4 h |
| cpu | fp32 | 64 | 60 | 135.8 h |

Batch 256 is *slower* than batch 64, which is worth knowing before anyone raises it for speed. fp16
buys 26% and changes the arithmetic the scores are produced by, so it is a second variable bought
for a 1.26× discount and is not the default.

Two facts about that table matter more than its total. **Pair-cache reuse is 9.9%, not the
embedding cache's near-total** — and the reason is structural, not a bug: the embedding cache wins
because the same module is encoded once and reused across every query, whereas here *every query is
a different document*, so the doc side of nearly every pair is new. A cache that saves 97% in one
arm saving 10% in the next arm is the kind of thing that gets assumed rather than counted.
And **pydantic alone is 77% of the bill** — while also being the repo the ceiling table names as
*most favourable*. The cheapest repo to run and the likeliest repo to show something are not the
same repo, so "run the cheap ones first" and "run the informative one first" are opposite
instructions here.

**The hand-labelled corpus was run, because it is free (7.5 minutes) and it is the corpus with the
honest provenance — and the ceiling table already said it is the corpus least able to show a
gain.** It lost on all three repos:

| repo | n | arm | R@1 | R@5 | R@10 | R@20 | MRR | MRR noise width |
|---|---|---|---|---|---|---|---|---|
| encode/httpx | 6 | `lexical` | 0.15 | 0.70 | 0.94 | 1.00 | 0.81 | 0.39 |
| encode/httpx | 6 | `rerank(lexical@20)` | 0.15 | 0.72 | 0.75 | 1.00 | 0.79 | 0.39 |
| pallets/flask | 5 | `lexical` | 0.17 | 0.49 | 0.68 | 0.83 | 0.82 | 0.48 |
| pallets/flask | 5 | `rerank(lexical@20)` | 0.12 | 0.40 | 0.74 | 0.83 | 0.72 | 0.48 |
| psf/requests | 3 | `lexical` | 0.33 | 0.83 | 0.92 | 1.00 | 1.00 | 0.62 |
| psf/requests | 3 | `rerank(lexical@20)` | 0.08 | 0.58 | 0.92 | 1.00 | 0.57 | 0.62 |

R@20 held exactly, 3/3, which is the construction working and not a finding. Every MRR drop is
**inside its own noise width** — 0.02 against 0.39, 0.10 against 0.48, 0.43 against 0.62 — so no
single repo here says the reranker is worse. What is not noise is that the direction is the same on
all three, and the honest weight of that is *weak*: 14 scoreable queries over three repos, two of
which the ceiling table already ruled arithmetically incapable of showing a gain in either
direction. requests' MRR 1.00 → 0.57 is legible at this n precisely because n is 3 — it is two of
three queries demoted out of rank 1, to ranks 2 and 5. That is a sentence about three documents.

**So on this corpus the claim was "not measured yet", not "cross-encoder reranking does not work
here."** The corpus that could answer cost 49.7 hours. There were four ways to make it cheaper and
every one of them changes what the resulting number means, which is why none was taken: capping
chunks per side is truncation, and truncation was already measured on the dense arm at 30–45% of
MRR; dropping `top_n` to 10 halves the bill and also halves the headroom, moving flask and pydantic
into their own noise widths; a long-context reranker with an 8192-token window would be roughly 10×
cheaper net, but the prediction registered before this stage named an ms-marco-class model and
swapping it is a different experiment rather than the same one run faster; mean-pooling instead of
max saves nothing at all, since every pair is scored either way.

The 49.7 hours were then spent instead.

### The mined corpus was run, and the one gain in the table is the label rule read back to itself

Three overnight sessions on the laptop, 32.5M forward passes, **55 hours of wall-clock against 49.7
priced** — the price was unique passes at 164/s and the run held 157–161/s, which is the gap.
Artefacts:
`data/scores/retrieval-rerank-top20-no-pydantic.json` and `retrieval-rerank-top20-pydantic.json`.
Every delta is a rerank row against **its own base row**, with that repo's shuffled-floor noise
width deciding what counts as readable. Per repo; nothing pooled. `ks` is {1, 5, 10}, all below
`top_n`, so every cell below is one that can actually move.

`rerank(lexical@20)` against `lexical`, then the same pair with the mining rule's evidence tokens
redacted from the document — the ablated row, and the defensible one, because the base ranker is
ablated too so the reordered head is the ablated head:

| repo | noise width R@1 / R@5 / R@10 / MRR | ΔR@1 | ΔR@5 | ΔR@10 | ΔMRR |
|---|---|---|---|---|---|
| psf/requests | 0.107 / 0.236 / 0.349 / 0.133 | −0.096 | −0.082 | −0.094 | −0.065 |
| psf/requests *ablated* | | −0.061 | +0.003 | −0.063 | −0.044 |
| encode/httpx | 0.062 / 0.124 / 0.168 / 0.138 | **−0.117** | −0.081 | −0.147 | **−0.157** |
| encode/httpx *ablated* | | **−0.112** | −0.078 | −0.100 | **−0.167** |
| pallets/flask | 0.063 / 0.096 / 0.077 / 0.078 | **−0.141** | −0.092 | −0.035 | **−0.157** |
| pallets/flask *ablated* | | **−0.107** | −0.053 | −0.030 | **−0.116** |
| pydantic/pydantic | 0.025 / 0.045 / 0.060 / 0.056 | **−0.071** | −0.031 | −0.052 | **−0.102** |
| pydantic/pydantic *ablated* | | **−0.091** | **−0.085** | **−0.087** | **−0.142** |
| fastapi/fastapi | 0.012 / 0.033 / 0.037 / 0.027 | **−0.088** | **+0.052** | **+0.037** | **+0.035** |
| fastapi/fastapi *ablated* | | **−0.174** | +0.028 | +0.002 | **−0.053** |

Bold is readable — the delta exceeds that repo's own noise width. **On the ablated row there is not
one readable gain, on any repo, on any metric.** pydantic loses readably on all four, and pydantic
is the repo that mattered: the ceiling table names it as the only one whose headroom (0.162)
comfortably exceeds its noise (0.060), so it is the one repo where the instrument had room to
register a win. Its `lexical-ablated` R@10 came in at 0.570 against the ceiling table's 0.57, so
that measurement reproduced.

**The prediction, graded without editing it.** It said *no readable gain on any of the five repos*.
It holds on the ablated row, 5 of 5. It is **falsified on the non-ablated row**, where fastapi gains
R@5 +0.052 against a 0.033 width and MRR +0.035 against 0.027 (R@10 +0.037 against 0.037 is 1.02×
and should not be leaned on alone). The prediction did not say which row, so the honest grade is
*held on the row that counts, falsified on the row that does not* — recorded that way rather than
resolved in its own favour.

**That split is the finding, not the bookkeeping.** fastapi's gain exists before ablation and
vanishes after it: R@5 +0.052 → +0.028 (inside noise), R@10 +0.037 → +0.002 (gone), MRR +0.035 →
−0.053 (a readable loss). The gain lives in the evidence tokens the mining rule used to build the
label. Stage 2d put that same question to term frequency as its load-bearing prediction — *does the
ablated gap widen?* — and term frequency passed, never widening it by more than 0.002. The
cross-encoder fails it, worst on the two repos where it looked best. `lexical` minus
`lexical-ablated`, base gap → rerank gap:

| repo | R@10 gap | MRR gap |
|---|---|---|
| psf/requests | +0.057 → +0.025 | +0.025 → +0.004 |
| encode/httpx | +0.038 → −0.008 | +0.012 → +0.022 |
| pallets/flask | +0.027 → +0.022 | +0.019 → −0.022 |
| pydantic/pydantic | +0.020 → **+0.054** | +0.018 → **+0.057** |
| fastapi/fastapi | +0.029 → **+0.065** | +0.021 → **+0.109** |

**The cross-encoder is more dependent on the label rule's own evidence tokens than the IDF-weighted
tokeniser it is reranking** — 2.7× on pydantic's R@10, 5.2× on fastapi's MRR. An ablation built
before the model is the only thing standing between that non-ablated fastapi row and a headline.

Three further things the tables say that nothing predicted:

- **R@1 collapses, and it is the largest effect in the stage.** Readable loss on 4 of 5 repos in
  both rows; fastapi ablated is −0.174 against a 0.012 width, 14× the noise. Where the model helps
  at all it helps at k=5, by pulling misses up while wrecking a rank-1 the base ranker already had.
  For this project's actual use — a drift finding is read at rank 1 — that is the worst available
  trade.
- **The ceiling table's "impossible" verdict held, and its scope is narrower than it reads.**
  requests shows nothing readable in either row, exactly as the arithmetic said. httpx shows
  readable *losses*, because headroom caps how large a **gain** can be and says nothing about how
  far a ranker can fall. "Cannot produce a readable result" was never the claim; "cannot produce a
  readable gain" was.
- **The price was exact.** The stub count predicted 24,697,850 unique passes for pydantic; the
  finished cache holds 24,697,850. A harness run with a counting stub in place of the model priced a
  42-hour job to zero error, for free, before anything was spent.

So the sentence this stage set out to test is now supported four independent ways rather than three:
**on this task, more labelled documents buy resolution and bigger models do not.** Dense embeddings
lost 5/5 on mined labels and 3/3 on hand labels; term frequency bought one readable repo of five for
free; a cross-encoder second pass loses on the defensible row of all five, and its single apparent
gain is traceable to the label rule. No further escalation of model class is worth buying on this
corpus without first enlarging the corpus.

### Two bugs the design of this arm was shaped to avoid, one of which was nearly shipped

**A default of 0.0 for an unscored candidate would promote whitespace.** Cross-encoder outputs are
logits, not cosines — they go negative, and on this data most of them do. A candidate file that
chunks to nothing therefore has to sort to the *back* of the head via `-inf`, not to the front on a
zero that outranks two thirds of the real scores. The stub scorer in the tests returns overlap
*minus five* for exactly this reason: a stub whose every output was positive would let that default
pass every test in the file.

**The pair cache stamp folds in the model id and the chunking, and refuses to load on a mismatch.**
Mixing two encoders' vectors is bad; mixing two cross-encoders' logits is worse, because they are
not even on a common scale, so the resulting ranking is arbitrary *and the run looks clean*. The
keys are also written as fixed-width ASCII bytes rather than UTF-32, which sounds like
housekeeping and is 1.1 GB against 4.3 GB at 32.5M pairs on a file rewritten after every repo.

## Reproducibility

Every mine writes a manifest next to its output recording each repo's pinned sha, the commit
window, the full rule config, the miner's own commit, and a sha256 of the result. Its `replay`
field regenerates the label set byte-identically:

```
$ driftwood mine --out labels.jsonl --limit 4000 --pin psf/requests=dae7ef6...
$ # sha256 in the new manifest matches the old one
```

**Two of those fields are there because the mechanism was broken and said nothing.** Both are
worth reading as findings rather than features, since a provenance system that fails silently
is worse than none:

- `--pin` was declared `nargs="*"`, so argparse kept only the **last** occurrence of a repeated
  flag — and the `replay` line the tool emits is `--pin a=sha --pin b=sha …`. Following the
  documented replay command therefore pinned one repo out of five and mined the other four at a
  moving HEAD. No error, a plausible-looking corpus, a different one. A mistyped slug was
  equally quiet, because `pins.get(slug, "HEAD")` cannot distinguish a typo from "no pin asked
  for". Both now refuse loudly; `tests/test_pinning.py` asserts *both* spellings keep every pin,
  and asserts the count, because the old behaviour returned a non-empty list and would have
  passed any weaker check.
- The manifest pinned every repo sha and the entire rule config, which felt complete. But the
  rules live in code, and correcting the version pattern above changed which tokens get
  extracted. **Every manifest written before that fix promises a regeneration the current code
  cannot deliver, and nothing in the file said so.** A config dict is not a version; the
  manifest now records the miner's commit and whether `src/` was dirty.

For a project about documentation that has quietly stopped being true, having it happen to the
reproducibility documentation is the most on-the-nose thing in the repo. It is the second
instance: the `mine` usage example below destroyed the one irreplaceable label file first.

The manifest has already earned its keep as more than a replay mechanism. It records how many
examples were written; the scorer keys by `example_id` and reported two fewer. That
two-example gap was a duplicate-id bug — the same doc state corrected by two sibling commits,
counted twice, and silently collapsed by every dict-keyed consumer. No error, no warning, just
two numbers that disagreed. Nothing else in the system would have surfaced it, and it is
fixed with a regression test that reproduces the cherry-pick shape in a scratch repo.

This is why the mined `.jsonl` files are gitignored while the manifests are committed. The
label sets are derived data — one day of iteration produced seven of them, 16 MB — and
provenance is the thing worth versioning. Two exceptions are tracked deliberately:
`review/*.md`, the hand labels, which are irreplaceable; and `data/labels.jsonl`, the one
label set that predates manifests and therefore cannot be regenerated.

## Design notes

- **Zero dependencies in the mining stage** (pytest aside). The ground-truth layer should be
  regenerable in CI years from now without resolving an inference stack. The dependency
  budget gets spent later, where it buys something.
- **`label_basis` on every record, not just `label`.** A blended precision number can be
  reported but not improved; per-basis precision tells you what to fix.
- **Stable `example_id`** — sha256 of repo/sha/paths/label. Makes label sets diffable across
  runs, and makes it possible to score a subtractive rule change against existing hand
  labels without relabelling anything. It omits the *fixing* commit deliberately, because it
  identifies the tree state being labelled rather than the commit that corrected it — so two
  cherry-picked fixes off one base collide, and collapsing them is right. The miner
  deduplicates; matched negatives key on the fix instead and stay distinct, because those
  really are two different trees.
- **Every proportion carries a 95% Wilson interval.** 6/20 reads as "30%" but spans 15% to
  52%; a twenty-case sample cannot distinguish 30% from 45%. Reporting the point estimate
  alone is how you come to believe a threshold change helped when it did nothing.
- **`unclear` counts as a miss, not as excluded.** A case a competent reviewer cannot
  adjudicate from the evidence the miner surfaced is a case the miner should not have
  surfaced.
- **Matched negatives**: the same doc/code pair at the fixing commit itself. Same file, same
  repo, seconds apart in project time, differing only in whether the correction landed. A
  detector that fires equally on both is not detecting drift.
- **The same signal can be evidence in one arm and noise in the other.** Version literals were
  added because three false negatives traced to them, and on shape A they earn their keep: there
  the literal must appear in the *code* diff too, which is how a `python_requires` change gets
  caught. On shape B there is no code diff, so a withdrawn version literal cannot be checked
  against anything — and what actually withdraws one is a doc rewriting its own example output
  (a `User-Agent` header, a console transcript), or listing other projects' versions. Even the
  genuine cases (`supports Python 3.3–3.5`) came back `unclear` every time, because a doc-only
  commit dropping a support line does not show whether support ended. Same token, opposite
  value, and the arm is what decides which. A filter that reads "drop version-only evidence"
  would be wrong applied globally; scoping it per arm is the whole content of the rule.
- **Never-co-changed negatives come in two tiers, not one**, because a uniformly random
  doc/code pair is trivially unrelated and a specificity number built only from those would
  price the problem far below reality — in production the detector sees pairs *retrieval*
  thought were plausible. Retrieval is stage 2, so the real distribution cannot be sampled
  yet; the harder tier samples pairs whose paths look related but share no history, as a
  stand-in. Two things surfaced from printing fourteen sampled pairs and reading them, neither
  of which any test written from the design would have caught: `docs/api.rst` against
  `src/requests/api.py` was being filed as a *random* pair (`api` is stoplisted, so both paths
  reduced to no tokens), which inverts the meaning of the arm cited to show the detector does
  not fire on nonsense; and `tests/certs/README.md` was being sampled as documentation, 74 of
  739 negatives, including every single hard negative for one repo. The harder tier is also
  **scarce exactly where a repo is small and well maintained** — asking 100 per repo yields 100
  from fastapi and pydantic but 1 from `requests`, because in a mature small repo nearly every
  plausible-looking pair *has* co-changed. So it is reported per repo and never pooled; pooling
  would rebuild round 1's single-repo confound in a new place.

## Stage 3: the judge, and the free half of it that runs first

The question the project is named after: shown a document and some code *at one commit*, does
the document say something false about the code? 125 hand-written verdicts already exist across
seven review sheets, so this stage is scored rather than demonstrated.

Nothing has called a model yet, and that is the point of the ordering. Everything below runs with
no key, no network and no `anthropic` installed, because a model's number is uninterpretable
without it.

### The five labels are not the target, and using them would have been silent

The sheets ask for one of `drift`, `new`, `cosmetic`, `unrelated` or `unclear`. Three of those
five are defined by the *correcting* commit, not by the state being judged — a judge that sees
only the parent cannot separate "cosmetic" from "unrelated" even in principle, because both mean
"nothing was false". So the space collapses to one binary: was this documentation false about the
code at this commit?

| label | n | prospective target |
|---|---|---|
| `drift` | 30 | **false at parent** |
| `new` | 10 | not false |
| `cosmetic` | 61 | not false |
| `unrelated` | 4 | not false |
| `unclear` | 20 | held out — abstention calibration, not a class |

`new` is the trap, and I had it backwards. The legend reads "documenting something that did not
exist yet", which sounds like a doc that ran ahead of its code — a positive. Reading two actual
cases first: they are "Added support for signals", the feature and its documentation landing in
one commit. At the parent neither existed, so nothing was false, and the miner proposing the pair
is itself the false positive. Ten of 105 cases turn on that one constant, and a flipped label
there would have penalised a judge for being right.

`unclear` is held out rather than scored. Julie could not decide *with both diffs in front of
her*; a judge working from strictly less has no defensible answer either. Those 20 become the
calibration set for abstention instead.

### Accuracy is near-useless here, so the floors are the result

At a 28.6% positive rate, answering "not false" every single time scores **71.4% accuracy**. Any
accuracy in the sixties or seventies is consistent with a judge that has learned nothing. So the
primary metric is F1 on the positive class — where that same constant scores 0.00.

But F1 has its own floor, and it is not zero. Answering "drift" every time scores **F1 0.44** on
the corpus this table reports. Both constants are reported on every table, because they catch
opposite failures — and because, as the next subsection shows, they move when the corpus does.

Retrieved arm, k=5, 105 scoreable cases:

| judge | F1 | precision | recall | accuracy |
|---|---|---|---|---|
| `always-not-false` — the majority floor | 0.00 | 0.00 | 0.00 | **71.4%** |
| `always-false` — the F1 floor | **0.44** | 0.29 | 1.00 | 28.6% |
| `lexical-absence(>=1)` | 0.45 | 0.30 | 0.97 | 33.3% |
| `lexical-absence(>=3)` | 0.45 | 0.29 | 0.93 | 34.3% |
| `lexical-absence(>=6)` | 0.42 | 0.29 | 0.80 | 38.1% |
| *chance, 200 trials, p5–p95* | *0.18–0.39* | *0.19–0.40* | | *52–67%* |

`lexical-absence` flags a document that marks up an identifier — backticked or fenced, never bare
prose — which appears in none of the code files shown. It is the thing you would write in an
afternoon without an LLM, and it is the comparison that actually matters. At its best threshold
it beats a stuck switch by **one point of F1**, on a chance range 0.21 wide, and tightening the
threshold makes it worse. Its confusion matrix says why: it answers "false" on 29 of 30 drift
cases *and* 58 of 61 cosmetic ones. It is a constant with extra steps.

Two claims this pre-empts, both of which I would otherwise have been able to make:

- "Our judge beats a non-LLM baseline." The non-LLM baseline is not a baseline.
- "Our judge scores F1 0.40." That is worse than a stuck switch, and against the accuracy floor
  alone it would have read as a respectable result.

### A floor is not a constant of nature — and it does not even move in one direction

The corpus grew from 125 verdicts to 150 on 2026-09-20, and to 175 on 2026-09-25: two shape-A
batches of 25, all 50 scoreable, none held out. Scoreable went 105 → 130 → 155 and every floor above
moved each time.

| | 105 scoreable | 130 scoreable | 155 scoreable |
|---|---|---|---|
| positive rate | 28.6% | 26.2% | **29.7%** |
| `always-not-false` accuracy — the majority floor | 71.4% | 73.8% | **70.3%** |
| `always-false` F1 — the F1 floor | 0.444 | 0.415 | **0.458** |
| chance F1, 200 trials, p5–p95 | 0.18–0.39 | 0.16–0.36 | **0.21–0.39** |
| best free judge | `lexical-absence(>=3)` 0.45 | `lexical-absence(>=3)` 0.44 | `lexical-absence(>=3)` **0.47** |

**Every row went down and then back up, and two of them ended past where they started.** That is the
stronger version of this section's point: the floors do not drift in a direction that a reader could
mentally extrapolate, they wander with whatever the last batch happened to contain. A number pinned
to "the floor" in any document outside this table is wrong twice over — stale, and stale in an
unguessable direction.

**This is why the floors are asserted as literals in the tests rather than recomputed from the
corpus.** Seven assertions failed the moment the sheet was filled in, which is the control working:
a floor derived from whatever the corpus currently is cannot detect the corpus changing, and the
corpus changes whenever anybody labels a sheet — `review/*.md` is globbed, so growth is the normal
case rather than the exception. A dynamic floor would have absorbed the move in silence and every
stage-3 comparison after it would have been against a moving target.

Two consequences worth stating plainly rather than leaving for a reader to work out.

**Every stage-3 result below was measured on the 105-case corpus, against the 0.444 floor, and is
not comparable to anything scored from here on.** The score files say so themselves —
`provenance.corpus.cases` is `125` in each — which is the reason that field exists. The free arms
have been re-scored twice (`data/scores/judge-floors-150.json`, then
`data/scores/judge-floors-175.json`); the model arms have not, and re-scoring them is not free,
though it is cheap: judgements cache by content, so the old cases cost nothing and only the new ones
are billed, roughly a fifth of the original arm per batch. **The one model arm that has been re-scored
on the enlarged corpus is the stage-4 seeded arm** (`data/scores/judge-null-run-paid-95.json`, 95
cases, alongside the 70-case `judge-null-run-paid.json` which is kept rather than overwritten) — and
the cheapness held: 210 of its 285 calls were cache hits. Price it in tokens rather than calls, for
the reason recorded in that section.

**The margin on the claim this section exists to block got narrower, then widened past where it
started.** "A judge at F1 0.40 is worse than a stuck switch" was true by 0.044, then by 0.015, and
is now true by **0.058**. This paragraph used to end by predicting the danger: *"one more batch of
labels in the same direction would make it false — not because the judge improved, but because the
floor came down to meet it."* One more batch arrived and went the other way. The prediction is kept
rather than edited, and it was wrong in the direction of having been too pessimistic, which is the
only comfortable way to be wrong and still worth recording as a miss.

**Stage 4 has since retired this whole line of argument, and the retirement is worth more than the
argument was.** The run-to-run F1 width on the seeded arm is 0.160 at 70 cases and 0.131 at 95, so
neither 0.015 nor 0.058 is a difference this project can see on either — and the re-run that enlarged
the arm did not rescue any of them. Re-checking the margin after every batch was re-checking noise,
and watching it recover was watching noise recover. The claim it exists to block is still true, but
the evidence for it is the accuracy gap, not any of these three numbers.

No prediction was registered for these 25 before they were labelled, which breaks the rule this
project applies everywhere else. It is recorded here rather than papered over: the 150/130 numbers
are a pin on an observed corpus, not a prediction that survived contact. What *can* be said
retrospectively is that batch 01's pre-registered 30/75 held — the new batch came in at 4 positive
and 21 negative, 16% against the established 28.6%, which is 1.4 standard deviations on a binomial
at n=25 and therefore not a readable difference.

One observation from the new batch that does have a mechanism: it held out **zero** cases as
`unclear`, where batch 01 held out 20 of 125. At a 16% rate that is p≈0.013, which would be
suspicious on its own — and the explanation is structural rather than statistical. All 25 are shape
A, so the reviewer had a code file in front of her. Every `unclear` in the whole corpus comes from a
shape-B sheet, where the commit touched documentation only and there is no code side to read. A
test now asserts that, so a future all-shape-A batch producing `unclear` cases is a finding rather
than a shrug.

**That one was then confirmed prospectively, which is rarer here than it should be.** Batch 04 was
drawn from a different mining version and a near-inverted repo mix, its zero-`unclear` outcome was
registered as a prediction before a verdict was written, and it came in at zero — 0 of 95 on shape A
against 20 of 80 on shape B. The competing explanation offered at registration time was that
`unclear` tracked reviewer familiarity with `flask` and `requests`; a batch that is 48% `pydantic`
kills it. Shape is the mechanism.

### The retrieval ceiling, measured rather than assumed

80 of the 125 cases are doc-only commits with **no code side at all**, so the code has to be
retrieved and stage 2 is load-bearing here rather than an add-on. The other 45 carry the file the
commit actually touched, which makes the retrieval ceiling a free measurement:

| | hit@1 | hit@3 | hit@5 | hit@10 | hit@20 |
|---|---|---|---|---|---|
| commit's own code file, `lexical` rank | 20% | 38% | **60%** | 87% | 98% |

Median rank 5; the file is present in the pool all 45 times. So the planned k=3 would have capped
the arm near 38% on shape A before a judge read a word, and an oracle-vs-retrieved gap would
mostly have been that cap. k=5 buys 22 points for two more files; k=10 buys 27 more but shows
seven distractors, and this arm's job is an end-to-end number rather than the best number.

Three arms. Two were fixed before any model ran; the third was added after the first paid run,
because reading the model's own reasons showed the first could not answer the question it was
built to ask.

**Oracle** (45 cases) hands over the commit's own file and nothing else — not a product
configuration, since in production nobody hands you the file. It was built to isolate judging
skill from retrieval quality and **it does not do that.** The judge abstained on 31 of 45, and on
the 10 `drift` cases it abstained on its stated reason was one file being insufficient seven
times: `requests/__init__.py` "merely imports these names", `setup.py` cannot speak to SOCKS
support, `flask/testing.py` is not where `before_request` lives. A documentation page makes claims
about a package and one module is not a package, so this arm's ceiling is file count rather than
judging skill. Its number is kept rather than corrected.

**Seeded** (45 cases) is what isolating judging from retrieval actually requires: the commit's own
file *plus* retrieval's top hits up to k, so the known-relevant file is guaranteed present and a
failure here cannot be retrieval missing it, while the judge still sees enough of the package to
decide. A separate arm rather than a redefinition of `oracle`, because `oracle`'s number is
already published in `data/scores/` and silently changing what a published arm means is worse than
carrying a superseded one.

**Retrieved** (all 125) is the only arm that covers shape B and the only end-to-end number. A
fourth diff-shown arm exists as a diagnostic ceiling and must never be reported as product
performance.

Code files are **windowed rather than head-truncated** — `select_relevant` keeps the regions
mentioning identifiers the document marks up. Same reason the seeded arm exists: 29 of the 45
oracle files were over the 6,000-character budget, `flask/app.py` is 70,003 characters, and three
of the ten `drift` abstentions named the cut as their reason. The selection signal is the document
alone, which it has to be or this would be a leak rather than a retrieval step.

### Two fields on every record are the answer

The corpus was mined *from* the correcting commit, so the record describes that commit more than
it describes the state being judged. Two fields give it away outright: `subject` is the fix's
commit message, and this corpus contains subjects like "Fix the incorrect timeout default
documented in the config guide". `shared_identifiers` is the doc diff's removed-only side — the
identifiers the fix *deleted* from the prose, which is a pointer at the drifted sentence and is
the miner's own selection evidence.

Both were sitting on the dataclass the context builder reads. They are named in a
`LEAKING_FIELDS` constant, `render` is the single path from a case to a model, and six tests
assert on the rendered *string* rather than on the context object — a field can be excluded from
the object and still be formatted into the prompt. Leakage of this kind does not fail a test
suite. It produces an excellent F1.

### Three things the harness refuses to do quietly

- **An unparsed reply is an abstention, not a negative.** Defaulting a malformed reply to "not
  false" would earn free credit on 75 of 105 cases. They are counted, warned about, and written
  to disk *before* parsing so they can be read by hand.
- **Abstentions are reported twice and folded into neither.** One accuracy column counts an
  abstention wrong; the other divides by answered cases only. A judge can reach perfect precision
  by abstaining on everything, so precision quoted without an abstention rate is not a result.
- **Abstention is scored by lift, not rate.** The test is whether a judge abstains
  *differentially* on the 20 `unclear` cases versus the 105 scoreable ones. A 90% abstention rate
  everywhere carries no information, however high it is.

And one it refuses to do at all: the response cache is keyed on a hash of the rendered context,
the prompt and the model, not on the case id. Temperature 0 is not determinism, so the cache is
what makes a re-run reproducible — but only if editing the prompt invalidates it. Keyed on the
case id, a prompt change would have appeared to have no effect.

### The corpus was not reproducible from this repository

Found by running the suite in a detached `git worktree` at HEAD instead of in the working tree.
Four failures, all of them the tests that pin the real corpus.

**79 of the 125 hand-written verdicts join to records that exist only in `data/labels-v3.jsonl`
and `data/labels-v10.jsonl`, and `data/labels-v*.jsonl` is gitignored as derived data.** A clean
checkout rebuilt 46 cases, reported 7 positives instead of 30, computed a different majority-class
floor, and raised nothing — one warning, and then every number correct against a corpus two thirds
smaller than the one described three sections above.

The tests that pin 125 / 105 / 30 had been passing all along. They were reading this machine's
`data/` directory, which has every mined version. **A test that reads the repository's own data
directory verifies the developer's disk, not the repository.**

The gitignore already contained the argument and it had not been applied. `data/labels.jsonl` is
tracked because "the hand-labelled verdicts in `review/` join to it by `example_id`. Losing it
would make the ground-truth sheets unattributable." That is true of v3 and v10 for 79 cases.

The fix is `data/judged-records.jsonl`: the 125 records the hand labels actually join to, written
by `driftwood judge-freeze` and tracked. Derived data committed anyway, on the same grounds v1 is —
regenerable *in principle* is not the same as present. Three details are deliberate:

- **Frozen is the preferred source even where the live versions survive**, so `resolved_from` is
  identical on every machine. Otherwise the provenance block in the results JSON differs by
  checkout, and two people comparing results are comparing their checkouts.
- **The live versions are still read**, and one disagreeing with a frozen record is reported: that
  is what a stale freeze looks like.
- **Each record keeps a `frozen_from`** naming the mining run that produced it. That is the field
  needed to explain a case, and it is exactly what a naive concatenation drops.

`judge-freeze` is re-run whenever a sheet is labelled, so the file has gone 125 → 150 → **175
records**. Skipping it is the failure this section describes, arriving quietly: the sheet is tracked,
the labels are tracked, and the label versions they join to are not.

**`frozen_from` was not sufficient to diagnose the batch-04 drift-rate finding, which is worth
recording because it looked as though it would be.** Split by `frozen_from` alone, the older 70
shape-A cases give `labels.jsonl` 6 of 22 (27%) and `labels-v10.jsonl` 11 of 48 (23%) — no effect at
all. The variable that separates them is whether the case *is still minable today*, i.e. present in
the current `data/labels-v11.jsonl` pool, and the two cut across each other: all 14 of the drift-free
cases are v1-frozen, but 8 other v1-frozen cases are in the current pool and carry 6 `drift` between
them.

So the finding is not "old cases are different". It is **"cases the miner no longer produces are
different"**, and the direction is that the miner stopped producing a group that was 0 for 14 on real
drift. That is the first evidence in this project that the mining rule improved across versions in a
way the eval could see, and it was found by accident while explaining something else. A provenance
field naming the run is necessary for this and not sufficient; reachability from the *current* pool is
the discriminating fact, and nothing in the record stores it.

### The model arm, and it is a loss

Four paid runs, roughly $5.90. The first three measured this harness rather than the model,
and each is written up above. The fourth is the first readable model result. The probe in the
section after this one adds two more runs and about $0.60.

Seeded arm, 45 shape-A cases, k=5, document budget 12,000 characters, code budget 6,000
windowed. **These floors are this arm's own** — the 105-case retrieved table above has
different ones, and pairing a number with the wrong arm's floor flips how it reads:

| judge | F1 | precision | recall | accuracy, answered | accuracy, all |
|---|---|---|---|---|---|
| `always-not-false` — the majority floor | 0.00 | 0.00 | 0.00 | **71.1%** | 71.1% |
| `always-false` — the F1 floor | **0.448** | 0.289 | 1.00 | 28.9% | 28.9% |
| `lexical-absence(>=1)` | 0.473 | 0.310 | 1.00 | 35.6% | 35.6% |
| `lexical-absence(>=3)` | 0.481 | 0.317 | 1.00 | 37.8% | 37.8% |
| `lexical-absence(>=6)` | **0.488** | 0.357 | 0.769 | 53.3% | 53.3% |
| `model:claude-sonnet-5` | **0.364** | 0.364 | 0.364 | 57.6% | 42.2% |
| *chance, 200 trials, p5–p95* | *0.087–0.457* | *0.100–0.467* | | | *48.9–68.9%* |

**F1 0.364 is below every free judge that scores an F1 at all, and inside the chance range.** The
one it beats is `always-not-false`, which scores 0.00 by construction and is the reason F1 is the
primary metric — and on accuracy that same constant wins, 71.1% against 42.2%. So this is not a
judge that is 36% good. It is worse than a stuck switch, and the thing beating it by 0.124 is
`lexical-absence`, which this file has already called a constant with extra steps. It abstained
on 12 of 45, and the confusion matrix on the 33 it answered is tp 4, fp 7, fn 7, tn 15.

**Fixing the instrument made the number worse, and that is the most useful thing in this
section.** The run before this one scored F1 0.421 — with 4 replies truncated at the token
ceiling and 4 unparsed. Re-asking only the truncated ones took it to 0.364: false negatives
went 5 → 7 and false positives 6 → 7, while true positives did not move. Truncation had been
flattering the result, because two of the truncated cases are `drift` positives the model gets
wrong once it has room, and **an abstention costs recall less than a wrong answer does.** An
instrument's failures are not neutral. They tend to fail in the direction that reads well.

Three things the tables do not say on their own:

- **Abstention lift is not measured on this arm, and the printed 0.0 does not mean it is zero.**
  The lift test compares abstention on the 20 held-out `unclear` cases against the scoreable
  ones, and 0 of those 20 are in these 45. A metric with an empty denominator reports the same
  number as a metric that came back clean.
- **The only cell that looks good is the one marked unreadable.** Per-repo, pydantic scores F1
  1.00 — on 8 cases, below the 10-case minimum this harness requires before it will call a cell
  readable. The readable cells are flask 0.286 over 12 and requests 0.182 over 22.
- **The error mode is false negatives, and they do not read as hedging.** All 7 say a version of
  *this matches the source I was shown*, and 5 of the 7 quote no claim at all — so the prompt's
  defensive "these are NOT false" list is not the mechanism it was suspected of being.

### The document budget was the obvious fix, and it bought nothing

Nine cases carry the recall loss: the 7 false negatives plus the 2 `drift` abstentions. Measured
for free off the cache, on **3 of them the sentence the fixing commit deleted sat beyond the
12,000-character document cut** — character 22,461 of a 38,830-character `docs/user/advanced.rst`
— so the false claim was never in the prompt at all, and no code budget or better model could
have reached it. Document truncation had been *counted* since the first paid run; whether the cut
removed the claim under test was not asked until then.

So the claim was put on screen: `--doc-budget 30000` over those nine, with nine predictions
written down first. **No F1 from that probe is quotable** — the cases were selected because they
failed, all nine are positive, and the run's own noise range is [1.0, 1.0, 1.0]. It is readable
per case and nowhere else.

**Zero of the three flipped.** Both 38,830-character cases came back `not-false` with an **empty
claim field**, reasoning about `Session`, `merge_setting` and `hooks` — the *opening* of the page
— and never reaching the region the claim lives in. Raising the budget also pushed two prompts
past the reply ceiling, so changing the instrument moved the number for the third time in this
project.

Of the nine predictions, **5 were right and all 5 were about the harness**: which prompts would
be cache hits, the control group holding, a token estimate accurate to 2.2%. Every prediction
about the model was wrong, and they are kept here rather than revised:

| predicted | measured |
|---|---|
| the 3 document-cut cases flip to `false` once the claim is visible | none of them flipped |
| the case whose deleted prose is absent from its page does not flip | it flipped — to a correct `false`, about a *different* claim |

That last row is the construct-validity problem arriving as a scored win. The flip was correct
about `max_keepalive_connections` in the newly-visible text, which the fixing commit never
touched, so the corpus cannot record it and the label it was scored against is about something
else.

**The conclusion is that context was the wrong lever, measured rather than assumed.** A bigger
budget cannot help a judge that stopped reading before the claim; the binding constraint is that
one question is asked about a whole page, and three of these pages are over 38,000 characters.
The next thing to try is asking per claim, which is also the only version of this that makes
construct validity checkable — a per-claim answer has a location, and a location can be compared
against the median 1.6% of the page the commit actually touched.

### Asking per claim instead: also a loss, and the refusals are the finding

One question per sentence instead of one per page, eight sentences to a call. Same 45 shape-A
cases, same k=5, same budgets, so the floors below are the same floors as the per-page table and
are directly comparable to it. 45 of 45 answered or abstained, 0 replies truncated, ~$9.60 across
both runs of the arm.

| judge | F1 | precision | recall | accuracy, answered | abstained |
|---|---|---|---|---|---|
| `always-not-false` — the majority floor | 0.00 | 0.00 | 0.00 | **71.1%** | 0 |
| `always-false` — the F1 floor | **0.448** | 0.289 | 1.00 | 28.9% | 0 |
| `lexical-absence(>=6)` — the best free judge | **0.488** | 0.357 | 0.769 | 53.3% | 0 |
| `model:claude-sonnet-5` — per page, for comparison | 0.364 | 0.364 | 0.364 | 57.6% | 12 |
| `per-claim/8:claude-sonnet-5` | **0.333** | 0.333 | 0.333 | 56.8% | 8 |
| `per-claim/8` **[located]** | 0.200 | **1.00** | 0.111 | 69.2% | 19 |
| *chance, 200 trials, p5–p95* | *0.087–0.457* | *0.100–0.467* | | | |

**F1 0.333 is below every free floor that scores an F1, and inside the chance range.** It is not a
judge that is 33% good; `always-false` is a stuck switch and beats it by 0.115. It is *also* below
the per-page judge's 0.364 on these same 45 cases — but 0.031 is far inside a noise band 0.37 wide,
so **"worse than asking per page" is not established** and is not claimed. What is established, for
the second arm in a row: neither paid judge beats a lexical baseline that costs nothing.

#### The five predictions, as written down before the run

1. **FALSIFIED.** "F1 rises above `always-false` 0.448." It fell, to 0.333. The reasoning was that
   the false negatives came from never reaching the claim, and this removes that mechanism. The
   mechanism was removed and the number went down, so the diagnosis was incomplete: not reaching
   the claim was not what was costing the recall.
2. **CONFIRMED.** "Abstentions fall below 12 of 45." 8 of 45, against the per-page judge's 12.
3. **VOID, and unfalsifiable as written.** "The `claim` field is non-empty on every reply." The
   reply schema never asks for a claim — the model answers by index and the text is attached
   locally from the enumerated unit, so it could not have come back empty. Recorded as void rather
   than confirmed: a prediction that cannot fail is not evidence.
4. **CONFIRMED in direction, not in magnitude.** Precision fell, 0.364 → 0.333. Chance precision
   here spans 0.100–0.467, so a move of 0.031 is inside the noise and the fall is not *shown*.
5. **CONFIRMED.** Three pages returned ≥2 `false` verdicts about different claims, and all three
   are hand-labelled `drift`. The per-page schema cannot express any of those answers.

#### The finding nobody predicted, and it is the useful one

Over **1,195 individual claim verdicts: 647 `not-false`, 526 `unclear`, 22 `false`.**

**The judge declines on 44% of the claims it is asked about.** Asked about a whole page it answers;
asked about one sentence with k=5 files of code, it says — correctly, by the prompt's own
instruction — that what it needs to decide is not in front of it. This arm did not make the judge
better at finding drift. It made it countable how often retrieval has not given it enough to
judge, and the answer is nearly half the time. `answerability` already said so on this arm at a
median 57% identifier coverage; 526 explicit refusals is that number with a voice.

**That moves the next lever off the question and onto the code side**, which is stage 2d and costs
nothing to try.

#### The motivating page was caught, and the location check does not credit it

`f6ff7af97ac3c31c` is the 38,830-character `docs/user/advanced.rst` whose deleted sentence sat at
character 22,461 — the case the previous section could not reach at any document budget, and the
reason this arm exists. Enumerated per claim it yields 74 units, 10 calls, and **two `false`
verdicts on a page correctly answered `false`**. The mechanism worked on the case built for it.

Neither of those two flagged sentences names an identifier the fixing commit touched. So the
**[located]** row does not count it, and the same construct-validity problem the document probe
surfaced as a flip arrives here as a scored win that cannot be attributed. Location-strict scoring
finds exactly **one** case in 45 — `8c5f05476eef28d9`, 3 of its 9 flags on shared identifiers — at
precision 1.00 and recall 0.111. **n=1 is not a result and is not quoted as one.** It remains the
only signal in this project that a high-precision mode exists at all.

#### Two harness notes, because both changed a number

- **The token ceiling was flattering the result again.** The first run of this arm left 2 of 45
  replies truncated at 6,000 tokens and still scored them from their surviving batches — partial
  evidence counted as whole, which is quieter than a missing answer and worse. Re-asking only
  those two took F1 from 0.30 over 41 cases to 0.333 over 45, and took `8c5f05476eef28d9` from 5
  flagged claims to 9. Third time in this project that repairing the instrument moved the score.
- **There is a hard ceiling at 21,333 output tokens, and it is the SDK's, not a choice.** A
  non-streaming request whose `max_tokens` implies more than ten minutes is refused inside
  `messages.create`, which on a fresh run means dying partway through after paying for every case
  before it. `--retry-max-tokens 24000` did exactly that. Both ceilings are now checked when the
  judge is constructed, so a bad value is a message instead of a bill; a rung above 21,333 needs
  streaming, which is a change to `_reply` and not a flag.

## Stage 4: the null run, and the control that was missing under every number above

Every result in this file is phrased as inside or outside a width. Stage 2's width is a shuffled
ranking; stage 3's is a coin weighted to the corpus positive rate. Both are controls over the
**data**. Neither answers the question a reader assumes has already been answered: run the same
command twice, change nothing, and how far does the headline move?

That gap is not pedantic here. Stage 3's largest margin over a constant is **0.015 F1**, and stage
2d's one readable gain is a tenth of a point wide. A run-to-run width of 0.05 would make both of
them unreadable, and until this stage nothing in the repository could have said so either way.

It came out at **0.160**, so both are unreadable, and so is a good deal more than both. The
measurement is below; it was worth its price precisely because it did not come back small.

`judge-null-run` judges one arm K times, then reports min–max per metric, per-case stability split
by *kind* of flip, and the run-to-run width next to the chance range it may replace as the binding
floor.

### The free half ran, and it is a test of this harness rather than of any judge

`always-false`, `always-not-false` and `lexical-absence` are pure functions of their context, so
their width **must** come out at exactly 0.000. Three trials, `retrieved` arm, 150 contexts built
once and shared, 130 scoreable:

| judge | F1, every trial | width on F1, precision, recall, accuracy | cases answered identically every trial |
|---|---|---|---|
| `always-not-false` | 0.000 | 0.000 | 130 / 130 |
| `always-false` | 0.415 | 0.000 | 130 / 130 |
| `lexical-absence(>=1)` | 0.426 | 0.000 | 130 / 130 |
| `lexical-absence(>=3)` | 0.437 | 0.000 | 130 / 130 |
| `lexical-absence(>=6)` | 0.391 | 0.000 | 130 / 130 |

**0.000 on all four metrics of all five judges, and 130 of 130 cases stable.** That is not a finding
about those judges — a constant that did not hold still would be a broken constant. It is the
instrument calibrated before anything is quoted from it. Case ordering, contexts rebuilt per trial,
a judge holding state between passes, or two trials sharing a cache directory would each show up
here, on a judge that cannot vary, and the report then refuses to print a width at all: *HARNESS
FAULT … Do not buy a paid trial until this reads 0.000.*

**It says nothing whatever about the model's width.** Zero on a constant is a property of the
constant. The number stage 3 needs was bought after this control passed, and it is two sections
below.

### Three decisions, each of which reports a NARROWER width if it is got wrong

- **The reply cache is bypassed by giving every trial one of its own.** `.cache/judgements` is
  keyed on the rendered prompt, the system prompt and the model — deliberately, because that is
  what makes a published result re-readable without a key. Run a null run over it and every trial
  after the first is served byte-identically off disk: **width 0.000, from a run that made no
  calls.** Perfectly clean, and perfectly wrong. `cache_dir=None` would fix the wrongness and throw
  the replies away, which loses the audit trail and makes re-reading the analysis cost the whole
  bill again. So each trial writes `.cache/null-run/trial-NN/`, the historical cache is neither
  read nor written, and the `cached` column in the report is what actually came off disk. Two
  things come free with that: a dead run resumes, and `--trials` can be *raised* later for the
  price of the new trials alone — which matters, because the honest trial count is higher than the
  affordable one.
- **Trials run one after another, not interleaved case by case.** Asking one case K times back to
  back puts its K draws within seconds of each other, which narrows anything that varies over
  minutes or hours: a model snapshot rolling mid-run, load-dependent routing, a cache warming
  upstream. Sequential is the conservative order — it can only widen what this reports.
- **A width from K trials is a lower bound, not a range.** A p5–p95 over three values is arithmetic
  on nothing: it returns the extremes under a label claiming they are not the extremes. min–max
  says what it is, every line that prints a width says *A LOWER BOUND*, and the trial count sits
  next to it in the score file — a 3-trial width and a 10-trial width are not the same quantity.

Two smaller ones. The contexts are built **once** and shared by every trial, so a difference
between trials cannot be retrieval having moved. And cases whose rendered prompt is byte-identical
share a cache key, so within a trial the second is served the first's reply and the two *cannot*
disagree — correct, since one prompt is one purchase, and it suppresses measured variance, so it is
counted and printed: **6 of the 150 contexts on this arm.** For a per-claim arm the check is
unavailable rather than passing, and the report says `NOT CHECKED`.

A stable headline is also not a stable judge, which is why stability is counted per case and split
into *contradictions* (answered both ways) and *abstention flips* (answer ↔ abstain). Eight cases
flipping to `false` and eight to `not-false` leave F1 almost exactly where it was.

### The paid half: priced first, predicted second, bought third

The width stage 3 needs is on the arm stage 3's headline was measured on: `--arm seeded`,
`model:claude-sonnet-5`. That arm is **70 shape-A cases now, not the 45 the 0.364 was measured on**
— the 25-case batch added 25 more — so three trials is 210 calls and **~2,686,347 estimated input
tokens**, priced by `--dry-run` on the prompts actually built, with no key present and nothing
sent. At the rate the 45-case pass was billed that is on the order of $13.

Which makes the comparison one step longer than it looks, and the step is the one this project
exists to catch: **the F1 the null run reports is not comparable to 0.364**, because it is measured
on a corpus 25 cases larger. The width is transferable and the level is not. Reading the two as one
number would be quoting a score against another corpus's floor, which this file has already done
once and kept.

Five predictions, written before any trial is bought:

1. The run-to-run F1 width will be **≥ 0.03** — wider than the 0.015 margin the floors table now
   turns on, and therefore enough on its own to make that comparison unreadable.
2. It will still be **narrower than the chance range**, which was 0.370 wide on the 45-case version
   of this arm (0.087–0.457) and is recomputed on the 70 by the run itself, which prints the two
   widths against each other. So the chance range stays the binding floor for the stage-3 tables
   rather than being replaced by this one.
3. **More cases will flip between an answer and an abstention than will answer both ways.** 12 of
   45 abstained on this arm and the per-claim arm declined on 44% of individual claims, so what the
   model is least settled about is whether it has enough in front of it to decide — not which way
   to decide.
4. **The instability will be concentrated on the `drift` positives**, at more than twice the
   negatives' rate. F1 is computed from that half, so it will move further than the overall flip
   rate predicts.
5. At least one case will be **answered both ways** across three trials. A contradiction rate of
   exactly zero at temperature 0 is the result that would make me look for a shared cache first.

#### The width is 0.160 F1, which is wider than anything this file had to compare

`--arm seeded --judges model --trials 3 --retry-max-tokens 12000`, `model:claude-sonnet-5`, 70
shape-A cases, 17 positive (24.3%), nothing held out. 210 calls. **0 replies served from any
trial's own cache and 0 truncated in any trial** — the per-trial directories did the job they
exist for, and the retry ceiling kept the pipeline the same one the 0.364 was measured on.

| trial | F1 | precision | recall | accuracy | abstained |
|---|---|---|---|---|---|
| 0 | 0.303 | 0.294 | 0.312 | 51.4% | 15.7% |
| 1 | **0.160** | 0.182 | 0.143 | 51.4% | 18.6% |
| 2 | **0.320** | 0.364 | 0.286 | 54.3% | 21.4% |

Widths, each **a lower bound** over three draws: F1 **0.160**, precision 0.182, recall 0.170,
accuracy 0.029. Medians 0.303 / 0.294 / 0.286 / 0.514.

**So the minimum detectable effect on this arm is 0.160 F1.** A difference smaller than that cannot
be told from running the same command twice, whatever produced it. Three things in this file are
smaller than that, and all three stop being results:

- The **0.015** margin behind *"a judge at F1 0.40 is worse than a stuck switch"* is 10.7× below the
  width. It was never a measurement. Two sections above, that margin is described as needing
  re-checking after every batch; the honest correction is that no number of batches would have
  helped, because the quantity was smaller than the instrument's resolution the whole time.
- Stage 2d's one readable gain, a tenth of a point, is inside it.
- **And so is this arm's own loss.** The free floors on these same 70 cases, re-measured for nothing
  in the same session (`judge-eval --judges floors --arms seeded`): `always-false` 0.39,
  `always-not-false` 0.00, `lexical-absence` 0.41 / **0.42** / 0.41 at thresholds 1 / 3 / 6. Best
  trial 0.320 against the best floor 0.42 is a gap of 0.10 — **inside 0.160.** *"The judge lost to
  grep"* is therefore not readable on F1 either. This file has been making that comparison in the
  right direction and with the wrong confidence.

**One comparison survives, and it is not close.** Accuracy is 51.4 / 51.4 / 54.3% against
`always-not-false` at **75.7%** on the same 70 cases: 21.4 points behind, against an accuracy width
of 2.9 points — 7.4× the noise. Every trial also lands below the *bottom* of the chance accuracy
range (0.557 .. 0.714) — **a 70-case fact that is false at 95, where the chance range descends to
0.495 .. 0.653 and every trial is inside it; the section on the re-run works through why, and it is
not because the judge improved.** Accuracy counts an abstention as wrong, which is the metric's own bias and
is stated where it is defined; here it is the bias that makes the loss visible, since the judge
abstains on 16–21% of cases and a constant abstains on none. **The judge is worse than a stuck
switch. That claim holds, it just never held on F1.**

**And the positive class rests on two to five cases.** Flags raised per trial: 17 (5 true, 12
false), 11 (2 true, 9 false), 11 (4 true, 7 false). Of the 17 positives, **2 are caught in all three
trials, 6 are caught at least once, and 11 are never caught at all.** An F1 computed over two to
five true positives is not a stable statistic regardless of the model, so the 0.160 is partly a
property of this corpus and not only of this judge — which is an argument for more labels before
more model, and the one lever stage 3 has left.

#### The five predictions, graded and not edited

1. **CONFIRMED, by 5.3×.** ≥ 0.03 predicted, 0.160 measured.
2. **CONFIRMED.** 0.160 against a chance range recomputed on these 70 at 0.065 .. 0.412, width
   0.347 — 2.2× wider. Chance stays the binding floor for the stage-3 tables, so nothing quoted
   against *it* needs revisiting. Same on accuracy (5.5×) and precision (1.9×).
3. **CONFIRMED, 2.4 to 1.** 19 cases flipped only between an answer and an abstention against 8 that
   answered both ways; 43 of 70 were identical every trial (61.4%). What the model is least settled
   about is whether it has enough in front of it to decide, not which way to decide.
4. **FALSIFIED, and kept as written.** It predicted the instability concentrated on the `drift`
   positives at more than twice the negatives' rate. Measured: **41.2%** on the 17 positives against
   **37.7%** on the 53 negatives — a ratio of 1.09, not 2. And `drift` is not even the least stable
   class: `new` is 8 of 17 (47.1%), `drift` 7 of 17 (41.2%), `cosmetic` 12 of 31 (38.7%),
   `unrelated` 0 of 5 (n<10, not readable). Instability is close to uniform across the label
   taxonomy, which is what a judge with no traction looks like rather than one that finds positives
   hard. That prediction's second clause — *"F1 will move further than the overall flip rate
   predicts"* — carried no threshold and cannot be graded either way, the same defect as stage 2d's
   prediction of ambiguity.
5. **CONFIRMED, 8 cases, and worth the least of the five.** A contradiction rate of zero would have
   sent me looking for a shared cache, so this was written to catch a harness fault, not to say
   anything about the model. A prediction whose falsification would mean *the instrument is broken*
   is a control, and counting it as a hit inflates the score.

**Four of five, and the failure is the informative one.** The pattern from the doc-budget probe was
5 right and all 5 about the harness, with every model prediction wrong. This looks like the opposite
and mostly is not: predictions 1, 2, 3 and 5 all ask *how much does the model wobble*, and a
variance prediction on a judge already known to be near chance is an easy target. Prediction 4 is
the only one that named a **mechanism** — *this* class is where the wobble lives — and it is the one
that failed. Nine stage-3d predictions and five here now say the same thing: this project can
predict its own instrument and cannot predict this model.

#### The batch the width argues for, pre-registered before a single verdict is written

The null run's last finding is the one with an action attached: F1 on this arm is computed over two
to five true positives, so the next thing that moves stage 3 is **more positives**, not a better
judge. `review/shape-A-batch-04-v11.md` is 25 fresh shape-A cases — `--labels data/labels-v11.jsonl
--shape A -n 25 --seed 23`, every prior sheet passed to `--exclude`, 175 case entries across eight
sheets and 175 of them unique. Shape A rather than B because shape B carries no code file and never
enters this arm at all.

**This section exists before the sheet is labelled, which is the part batch 03 got wrong** — those 25
cases were labelled with nothing registered first, and this file says so a few sections up. The
predictions below are therefore visible in the commit that adds the blank sheet, and the labels
arrive in a later one.

One thing is already known and worth stating because it puts prediction 2 at risk: **the batch's repo
mix is nothing like the corpus's.** It is `pydantic` 12, `flask` 5, `httpx` 4, `fastapi` 4 and
**`requests` 0**, against an existing shape-A corpus that is `flask` 35 and `requests` 24 with
`pydantic` at 8. That is a consequence of drawing what has not been drawn yet, not a choice, and it
is declared rather than corrected — reshaping the draw to match the old mix would be selecting the
corpus on the thing being measured.

1. **`drift` comes in at 4 to 9 of 25**, point estimate 6, from the 24.3% rate on the existing 70.
2. **Zero `unclear`.** Shape A has produced 0 of 70; shape B produced 20 of 80. If that is a property
   of the *shape* — a code diff is there to be read — a `pydantic`-heavy batch stays at zero. If it
   is partly a property of `flask` and `requests` being familiar, this is where it breaks.
3. **`cosmetic` is still the largest single class, at 8 or more**, against 31 of 70 today.
4. **The seeded arm's positive rate stays inside 23–27%**, so the `always-false` floor moves by less
   than 0.03 F1 and this batch does not rescue any stage-3 comparison by moving a floor.
5. **One batch does not make the F1 comparison readable.** With positives going from 17 to about 23,
   a re-run null run on the enlarged arm will still report a width larger than the judge's gap to the
   best free floor. Falsified if the width narrows enough to expose that gap — which would mean the
   0.160 was mostly small-n rather than the model, and would be much better news than the
   alternative. **This is the only one of the five that names a mechanism, which is the class this
   project has got wrong every previous time.**

#### Graded: one of four held, and the misses are a class this project had not failed at before

The sheet came back **`drift` 12, `cosmetic` 6, `new` 5, `unrelated` 2, `unclear` 0.**

| | prediction | result | |
|---|---|---|---|
| 1 | `drift` 4–9 of 25, point 6 | **12** | **FALSIFIED** |
| 2 | zero `unclear` | **0**, so 0 of 95 on shape A | **CONFIRMED** |
| 3 | `cosmetic` still largest, ≥ 8 | **6**, and `drift` is now the largest class | **FALSIFIED**, both clauses |
| 4 | positive rate stays 23–27%, no floor moves > 0.03 F1 | **30.5%**, `always-false` +0.08 | **FALSIFIED** |
| 5 | one batch does not make the F1 comparison readable | needs a paid re-run | not yet gradeable |

Four previous rounds in this file failed at predicting *the model*. These three failed at predicting
*the corpus* — the part that is arithmetic on labels, with no model in it anywhere. That is worse,
not better, and the reason is in every one of the three: all of them extrapolated the 24.3% `drift`
rate on the existing 70 as if the undrawn pool were exchangeable with the drawn one. It is not, and
the next subsection shows what the difference actually was.

**Prediction 1's band was badly built as well as wrong.** 4–9 covers only 82.9% of the binomial at
p = 0.243, n = 25, so a perfectly correct model of the corpus would have failed it about one time in
six. A real 95% band is 2–10. Registering an interval narrower than the interval claimed is its own
defect, independent of the answer — and 12 falsifies the honest band too, so the miss is not an
artefact of the sloppiness.

**Prediction 4 is the consequential one, because it moved a floor in the direction that hurts.**
`judge-eval --judges floors` on the 95-case seeded arm (`data/scores/judge-floors-175-seeded.json`):

| judge | F1, 70 cases | F1, 95 cases | accuracy, 95 |
|---|---|---|---|
| `always-false` | 0.39 | **0.468** | 30.5% |
| `always-not-false` | 0.00 | 0.00 | **69.5%** |
| `lexical-absence(>=1)` | 0.41 | 0.479 | 35.8% |
| `lexical-absence(>=3)` | 0.42 | 0.487 | 37.9% |
| `lexical-absence(>=6)` | 0.41 | **0.490** | 47.4% |

The best free floor went 0.42 → 0.490, which moves the bar **away** from the judge rather than
toward it. So the batch drawn to make the F1 comparison readable made the thing being compared
against harder to reach; whether the net effect is readable at all was prediction 5, and it has since
been bought and graded — **it held**, three sections down. The two consequences below were written
before that, and both are now resolved there rather than open:

- **The surviving accuracy comparison is now stale on one side.** "51.4–54.3% against 75.7%" is a
  70-case sentence. The majority floor on 95 is **69.5%**, six points lower, and the judge's
  accuracy on 95 is *not measured* — 25 of its cases have never been judged. Do not pair the old
  numerator with the new denominator; that is the corpus-mismatch error this file warns about two
  sections up, and it would flatter the judge by six points. **Now measured on one corpus: 49.5–51.6%
  against 69.5%, a 17.9-point deficit** — so the honest same-corpus gap is 3.5 points smaller than the
  70-case sentence, and the mismatch would have flattered the judge by six as predicted.
- **The size of the judge's F1 deficit is now unknown, not merely unreadable.** It is tempting to
  put the best trial's 0.320 next to the new 0.490 and call the gap 0.17, i.e. finally outside the
  0.160 width — and that would be the same corpus mismatch as the bullet above, in the flattering
  direction this time. 0.320 is a 70-case number and 0.490 is a 95-case one. What the floor rising
  does establish is that the bar moved away from the judge, so *if* the re-run reproduces anything
  like the old level, the gap is larger than the one that was unreadable. That is a reason to buy the
  re-run, not a result from having bought it. **Bought: the judge's level rose too, by about as much as
  the floor did, and the gap came out at 0.080 — smaller than the 0.10 it replaced, not larger.** The
  reasoning in this bullet was sound and its expectation was wrong, which is the argument for buying
  measurements rather than deriving them.

#### Where the doubling came from, and it is mostly the mining pool rather than the labeller

12 of 25 against a 24.3% base rate is p = 0.0084, which is too unlikely to leave unexplained. Two
candidates were ruled out first. **Not the repo mix:** every repo in the batch came in above its own
prior rate — `pydantic` 5/12 against 25%, `flask` 3/5 against 23%, `httpx` 3/4 against 50%,
`fastapi` 1/4 against 0% — so the `pydantic`-heavy draw is not carrying it. **Not the mining basis:**
`doc_and_code_both_modified_sharing_identifier` on both sides, the identical string.

What it mostly is: **the old 70 are not all from the pool this batch was drawn from.** 14 of those 70
shape-A cases do not exist in `data/labels-v11.jsonl` at all, and those 14 contain **zero** `drift`
— itself unlikely at p = 0.0063, so they are genuinely drift-poor rather than a small sample. They
were dragging the "old" rate down. Splitting the comparison so both sides come from the same pool:

| | n | `drift` | rate |
|---|---|---|---|
| old shape-A cases present in v11 | 56 | 17 | 30.4% |
| old shape-A cases absent from v11 | 14 | 0 | **0.0%** |
| batch 04, drawn from v11 | 25 | 12 | 48.0% |

**Fisher exact on the like-for-like pair, 17/56 against 12/25: p = 0.14.** So the residual gap is
not distinguishable from chance, and the headline doubling is largely an artefact of comparing a pool
that still contains no-longer-minable cases against one drawn entirely from the current pool. The
rule this repo already had — score per `label_basis`, never blended — did not catch it, because the
basis string is identical on both sides. Nor does `frozen_from`, which cuts across the split rather
than along it; the reproducibility section works through why. **The blending that matters here is not
by basis and not by mining version, but by whether the current miner still reaches the case**, and
that is a new failure mode for the never-blend rule.

**What cannot be ruled out from the labels alone: anchoring.** These 25 verdicts were written in a
session whose stated reason for drawing them was that the positive class was too small. A labeller
who knows that is under pressure toward `drift`, and no amount of arithmetic on the resulting labels
can detect it — the labels are the only ground truth there is. The composition finding above makes
it a smaller worry than the raw p = 0.0084 suggested, and it does not dissolve it. **The only clean
test is a fresh blind re-label of a mixed sample of old and new cases**, and no label here has been
revised, because revising a label after seeing a score turns the measurement into a mirror.

#### What prediction 5 costs, which is less than the first run did

The 95-case null run is a purchase, so it is priced rather than made. Each trial directory under
`.cache/nr-paid/trial-NN` holds exactly 70 replies, the cache is keyed on the rendered prompt, and
adding cases does not change any existing case's prompt. So a re-run at `--trials 3` on the enlarged
arm bills **25 new replies per trial, 75 in total** — about a third of the original 210 — and the
other 210 are cache hits. That is the designed behaviour of the per-trial cache dirs rather than a
trick, and it is the cheapest paid result this project has left to buy.

**A call-count ratio under-prices a resumed run, and by six points here.** 75 of 210 calls is 36%,
but the 25 new cases are `pydantic`-heavy and their prompts run longer than the arm's average, so the
input-token price is ~1,106,361 against the original ~2,686,347 — **41%.** The figure was obtained
by building all 95 contexts and hashing the exact keys the run would look up against
`.cache/nr-paid/trial-00`: 70 hit, 25 missed. `judge-null-run --dry-run` says ~3,792,708, which is a
true upper bound and 3.4× the real price, because it assumes an empty cache. Price a resumed run on
tokens, not on calls.

#### Prediction 5 held: the gap the batch was drawn to expose is still inside the noise

`--arm seeded --judges model --trials 3 --retry-max-tokens 12000`, `model:claude-sonnet-5`, **95**
shape-A cases, 29 positive (30.5%). 285 calls, of which **210 were served from the trial directories
and 75 were bought** — exactly the 70-hit, 25-miss split predicted per trial before the money was
spent (`data/scores/judge-null-run-paid-95.json`).

| trial | F1 | precision | recall | accuracy | abstained | cached | truncated |
|---|---|---|---|---|---|---|---|
| 0 | 0.375 | 0.409 | 0.346 | 51.6% | 16.8% | 70 | 0 |
| 1 | **0.279** | 0.333 | 0.240 | 49.5% | 17.9% | 70 | 0 |
| 2 | **0.410** | 0.500 | 0.348 | 51.6% | 24.2% | 70 | 1 |

Widths, each a lower bound over three draws: F1 **0.131**, precision 0.167, recall 0.108, accuracy
0.021. Medians 0.375 / 0.409 / 0.346 / 0.516.

**Prediction 5 said the width would still be larger than the judge's gap to the best free floor, and
it is.** Best free floor on the same 95 cases is `lexical-absence(>=6)` at 0.490. Against the best
trial, 0.410, the gap is **0.080**; against the median, 0.375, it is **0.115**. Both are inside 0.131.
So the enlarged corpus did not make *"the judge lost to grep"* readable on F1 — the batch raised the
floor by 0.07 and the judge's level by about the same amount, and the two cancelled.

**The width did not narrow, whatever the two numbers look like.** 0.160 then and 0.131 now are two
lower bounds from three draws each, on two different corpora, with no error bar on either. There is
no width-of-the-width here, and reading a 0.03 change between two three-sample min-maxes as the noise
falling is the same mistake as reading any other sub-noise difference. Both figures say the same
thing: the resolution of this instrument is somewhere above a tenth of a point of F1.

**What is new is that the surviving comparison is finally on one corpus.** Accuracy is 49.5 / 51.6 /
51.6% against `always-not-false` at **69.5% on the same 95 cases** — a **17.9-point** deficit against
a 2.1-point width, 8.5× the noise. The 70-case sentence put it at 21.4 points, so the honest figure
is 3.5 points smaller than the one this file has been quoting, and it is the first version of the
sentence whose numerator and denominator were measured on the same cases. **The judge is worse than a
stuck switch. That is what survives, and it is now saying so about 95 cases rather than 70.**

**One clause of the 70-case version is falsified, and not in the judge's favour.** *"Every trial lands
below the bottom of the chance accuracy range"* was true at 70 (0.557 .. 0.714) and is false at 95:
the chance range is 0.495 .. 0.653 and all three trials are inside it, with trial 1 at 0.4947 against
a p5 of 0.4947 — equal to four decimal places. The judge did not improve; **the chance range came down
to meet it**, because a more even class balance lowers what proportional guessing scores. What now
clears chance is the constant, not the model: 69.5% is above the chance p95 of 65.3%, and no judge
trial is. On F1 the chance range (0.182 .. 0.429, width 0.247) remains 1.9× wider than the run-to-run
width and therefore still the binding floor, so nothing quoted against *it* needs revisiting.

**Prediction 4's falsification replicated on a larger arm.** Instability is 41.4% on the 29 positives
against 39.4% on the 66 negatives — a ratio of 1.05, where the original prediction wanted 2 and the
70-case measurement gave 1.09. 57 of 95 cases answer the same way every time (60.0%); of the 38 that
do not, 28 flip only between an answer and an abstention and 10 answer both ways, which is the
2.8-to-1 version of a pattern that was 2.4-to-1 before. By verdict: `drift` 12 of 29 unstable, `new`
12 of 22, `cosmetic` 14 of 37, `unrelated` 0 of 7 (n < 10, not readable).

**The harness refused its own result, correctly, and the refusal was cleared for free rather than for
141%.** One reply of 285 hit the 12,000-token ceiling, so `judge-null-run` printed `NOT A RESULT: …
raise --retry-max-tokens and re-run before reading any width below`. That gate is right to fire in
general — truncation follows how hard a case is, so it lands on exactly the cases a width depends on.
It is also expensive to satisfy: **`max_tokens` is inside the cache key**, so raising the retry
ceiling re-keys every case in every trial. Measured, not assumed: 285 new calls and ~3,792,707 input
tokens, **141% of the original run** — which is also where the `--dry-run` upper bound comes from.

So the affected reply was bounded instead. It is case `8ceee7907a82cb40` in `pydantic`, hand-labelled
`new`, which makes it a **negative** — resolving it can only add a false positive or a true negative,
and cannot touch `tp` or recall. Re-scoring trial 2 with the real `score()` under both answers gives
F1 0.400 or 0.410, so the width lands between 0.121 and 0.131 and the gap to the floor between 0.080
and 0.090. **Prediction 5 holds under every resolution, on both the best-trial and the median
reading.** Paying 141% could not have changed the grade. The reproduction was checked first: all three
trials rebuild to the file's F1, accuracy and full confusion matrix to nine decimal places, because a
sensitivity analysis run on a scorer that does not reproduce the thing it is perturbing is worth
nothing. A first attempt at this bound was wrong for exactly that reason — it counted abstentions as
false negatives, reproduced 0.356 against a recorded 0.410, and every conclusion drawn from it was
discarded.

**Provenance, since it is not a clean single purchase.** Within each trial directory, 70 replies were
bought during the 70-case run and 25 during this one. They are still one internally consistent set of
answers — a content-keyed hit is the reply the model gave for that exact prompt, and no existing
case's prompt changed when the corpus grew — but the arm was not judged in one sitting, and a reader
comparing dates on the cache directories should know that before concluding anything about drift over
time in the model itself.

### The same gap, found independently on unrelated data

[llm-eval-validity](https://github.com/julie-elkins/llm-eval-validity) audits a different
harness — 216 graded agent turns from a customer-service agent, nothing to do with documentation
drift — and arrives at this stage from the opposite end. It had two judges read the same 192
replies **five times each**, and the result is the argument for this whole section: read pass one
alone and one judge leads the other; read all five and the two judges' ranges overlap. **The
difference between the models was no larger than the difference between one model and itself.**
A single pass would have reported a winner that does not exist, and the survey of comparable
published judge comparisons in that repository found none that ran more than one.

So the two repositories are the same claim approached from either side. That one measured the
spread and found it swallowed a reported result. This one had been quoting a **0.015** margin
between a judge and a constant for six days with no spread measured at all — which is why the
paid half above is a gap to be closed rather than a nicety, and why the free half was built to
fail loudly first. **The spread has now been measured here too, and it swallowed the margin by a
factor of eleven.** Two harnesses, two corpora, no shared method, and the same finding both times:
the single-pass number was reporting a difference smaller than the thing it was measured with.

They do not share a method, and that is deliberate. The other study reaches for the
reliability-and-agreement toolkit its data supports, because it has a human reference standard
and repeated readings of the same turns. Nothing in this repository imports that toolkit:
stage 3 reports accuracy against an explicit constant floor and F1 on the positive class,
because with one label per case and no second rater, an agreement statistic here would be a
borrowed number rather than a measured one. Convergent conclusions from non-shared instruments
are worth more than either result alone; identical instruments would only have proved the
instrument is consistent.

## Roadmap

| stage | state |
|---|---|
| 1 · Ground-truth miner + eval harness | **built, measured** |
| 2 · Retrieval — free baselines against a shuffled floor | **built, measured** |
| 2b · Retrieval — embeddings, chunked and cached | **built, measured, lost 5/5** |
| 2c · Hand-labelled docs, candidates = the whole tree — the ground truth 2b needs | **built, 18 docs labelled, split verdict** |
| 2d · Term frequency in `Lexical`, one lever, nested | **built, measured, readable on 1 repo of 5** |
| 2d · Cross-encoder reranker over `lexical`'s top 20 | **DONE — 32.5M passes, 55 h. No readable gain on the ablated row of any of the 5 repos; the one non-ablated gain traces to the label rule** |
| 3 · The judge — does a document make a false claim, at one commit | **built, measured, lost to every free floor — and stage 4 then showed the F1 losses are inside the run-to-run width. The loss that survives is accuracy: 17.9 points behind a constant, with both sides measured on the same 95 cases** |
| 4 · Null-run harness — same input twice, to establish the noise floor | **built and measured both halves. Control: exactly 0.000 on five free judges, 130/130 stable. Paid: F1 width 0.160 over 3 trials of the seeded arm, which is wider than every margin in this file. 4 of 5 pre-registered predictions held; the one that named a mechanism failed** |
| 4b · The label batch the width argued for — 25 shape-A cases | **labelled. 1 of 4 gradeable predictions held, and the three misses are about the corpus rather than the model. Every free floor rose: best free judge 0.42 → 0.490 on the seeded arm, so the bar moved away from the judge** |
| 4c · Re-run the paid null run on the enlarged 95-case arm | **bought and graded. 75 new replies exactly as priced, 41% of the original in tokens against the 36% the call count suggested. Prediction 5 HELD: width 0.131 still exceeds the 0.080 gap to the best free floor, so *"the judge lost to grep"* is still not readable on F1. The accuracy loss is now same-corpus at 17.9 points, and one 70-case clause — every trial below the chance floor — is falsified** |
| 4d · `driftwood bench` — the corpus as a bar somebody else can be measured against | **built. Reads the tracked floors and the tracked width rather than recomputing them, so it needs no key and no clones. Three bars: beat the best free floor by more than the run-to-run width, beat the constant on accuracy, clear the chance range. Refuses on a corpus-size mismatch and on an abstaining submission, because neither is a like-for-like comparison. 21 tests, nearly all of them failure directions, plus one that must never be deleted — a perfect detector IS admissible, because a gate that cannot be passed is as useless as one that cannot be failed** |
| 5 · GitHub App + CI eval gate | **designed, and deliberately NOT built — a decision, not a gap.** A CI gate that blocks a merge needs a judge whose error rate is known and better than a constant. This one's is known and is not, so the gate would either block correct docs or pass silently, and deploying it would convert a measured loss into an unmeasured one |

Stage 3 is not architecture on faith. Version-support claims turned out to be a class that
identifier overlap provably cannot handle: `docs/index.rst` asserting "supports Python 3.7"
against `setup.py`'s `python_requires` needs a matcher that compares version numbers to
packaging metadata, not one that looks for shared symbols. The `ver:` tokens above are a
workaround that makes such claims *visible* to a generic matcher rather than matching them
correctly. A measurement demanded that stage; it was not drawn on a diagram first.

## Usage

```
uv sync
uv run driftwood mine --repos psf/requests pallets/flask --limit 4000 --out data/mine.jsonl
uv run driftwood stats --labels data/mine.jsonl
uv run driftwood sample --labels data/mine.jsonl --shape A -n 25 --out review/shape-A-batch-99.md
uv run driftwood score review/shape-A-batch-99.md --labels data/mine.jsonl
uv run driftwood retrieve-eval data/mine.jsonl --out data/scores/retrieval.json
uv run driftwood bench --predictions /tmp/my-detector.jsonl --name my-detector
uv run pytest
```

`bench` is the only command here aimed at somebody else's work, and the only one that needs
neither a key nor the clones — it reads the tracked floors and the tracked width rather than
recomputing them, which is also why it refuses when those files were measured on a different
corpus size. See "Score your own detector against this corpus" at the top.

Note the explicit `--out`, and the deliberately silly `-99` on the sheet name. `mine` refuses
to overwrite an existing file without `--force`, because the flag's default points at
`data/labels.jsonl` — the one label set here that predates manifests and cannot be
regenerated. An earlier version of the example above omitted `--out`, and duly destroyed it.
Recovered from git; the guard is the actual fix.

`sample` now refuses on the same terms, and that hole was found by looking for the same
class rather than by hitting it again. It is the worse of the two: `mine` writes derived
data, whereas a filled review sheet is hand labels and nothing regenerates a judgement.
The example above used to name `review/batch.md` — a **real filled sheet**, since renamed
`review/shape-A-batch-03.md` — so following the README as printed destroyed 25 verdicts,
and at the time that file was untracked, so there would have been no git copy to recover
from. A test now asserts that
no usage example in this file names any sheet that actually exists under `review/`, because
the guard makes the command safe and an example pointing at live data still invites a
`--force`.

`sample` writes a review sheet a human fills in; `score` reads the verdicts back and reports
precision per shape and per basis with intervals. `retention` checks how a rebuilt label set
treats already-judged cases, which is valid for subtractive rule changes only.

`retrieve-eval` needs the clones `mine` left in `.cache/clones`, since it scores each query on
the tree that query's judgement was made at. It prints the dataset — pool sizes, per-repo
query concentration, lost positives — before any metric, on the grounds that a recall figure
without its pool size is not checkable by the person reading it.

The term-frequency arm is likewise off unless asked for, so a run without it prints a table
byte-identical to the committed ones:

```
uv run driftwood retrieve-eval data/mine.jsonl --tf-k1 --out data/scores/retrieval-tf.json
uv run driftwood doc-eval review/2c/SHEET.md --tf-k1 --out data/scores/doclabel-tf.json
```

`--tf-k1` bare means 1.2, BM25's conventional value; passing a number sweeps it. `--tf-k1 0`
reproduces `lexical` exactly, which is the check that the added row differs from the baseline by
one term and not by a rewrite.

The dense arm is off unless a model is named, so everything above runs with no inference stack
installed:

```
uv sync --extra embed
uv run driftwood retrieve-eval data/mine.jsonl --embed-model --out data/scores/dense.json
uv run python scripts/complementarity.py data/mine.jsonl
```

`--embed-model` bare means `BAAI/bge-small-en-v1.5`; naming a model instead swaps it, and
`BAAI/bge-m3` is a one-flag upgrade at roughly 17x the compute — an overnight run rather than a
different design. Add `--embed-device mps` on Apple silicon.

The reranker is the same shape of flag and the same extra, off unless a model is named:

```
uv run driftwood doc-eval review/2c/SHEET.md --rerank-model --out data/scores/doclabel-rerank-top20.json
uv run driftwood retrieve-eval data/mine.jsonl --rerank-model --rerank-device mps --rerank-batch 64
```

`--rerank-model` bare means `cross-encoder/ms-marco-MiniLM-L6-v2`; `--rerank-top-n` sets the cutoff
and is in the row name, so two cutoffs are two rows rather than one overwritten one. **The second
command is the 49.7-hour priced run on the mined corpus, which took 55 hours** — the per-repo
prices are in the table above, and `--repos` narrows it, which is how pydantic was run on its own.
Pair scores cache under `.cache/rerank`, keyed on the text of both sides plus the model and the
chunking, and the file is written both after every repo **and on a 15-minute clock**, so an
interrupted run resumes where it stopped rather than restarting. The clock matters more than the
per-repo save: pydantic is 76% of the bill inside one split, so a between-repos checkpoint lands
immediately before the only place it was needed, and a run that died 40 hours into that split had
banked the four cheap repos and not one pydantic pair. `--rerank-batch` defaults to 128; 64 measured
faster than 256 on mps, which is the opposite of the usual direction.

Two copies of that command must not run at once. Both load the same cache and each writes the whole
store back over the other's, so whichever saves last silently discards the other's interval — the
atomic rename means there is no corrupt file and therefore no symptom, only a pair count growing
more slowly than the GPU time says it should. `scripts/run-pydantic-rerank.sh` refuses to be the
second copy.

Stage 3 likewise runs free by default. `judge-cases` prints the class balance and the floors and
touches neither a clone nor a model; `judge-eval` with no flags runs the three judges that need no
key, which is the half of the result that makes the other half readable:

```
uv run driftwood judge-cases
uv run driftwood judge-eval --arms oracle retrieved --out data/scores/judge-floors.json
uv run driftwood judge-eval --dump-prompt
```

`judge-cases` warns if any case resolves only from a gitignored label version, which means the
tracked join table is stale and a clean checkout would silently score a smaller corpus. Rewrite it
from a machine that still holds the mined versions:

```
uv run driftwood judge-freeze
```

`--dump-prompt` prints one rendered prompt so a person can check by eye that no diff, no commit
subject and no mining evidence reached it. The model arm is an extra and needs a key:

```
uv sync --extra judge
uv run driftwood judge-eval --judges floors model --out data/scores/judge-model.json
```

`floors` is a group value standing for the three free judges, so the interesting command —
floors and the model arm together, which is the only form in which either is readable — is short
enough to paste. It was not: the four judges spelled out ran to 150 characters, wrapped in a
terminal, and executed as `--out` with no argument followed by a stray path. A flag long enough to
wrap is a flag that silently runs something else.

Replies are cached under `.cache/judgements`, keyed by content rather than by case id, so
re-running is free and editing the prompt is not. The client is built on the first cache miss
rather than at startup, so re-scoring an arm that is fully cached needs no key at all.

Four flags exist because of what that key contains. `--max-tokens` is inside it, so raising the
ceiling to rescue a handful of truncated replies would re-pay for every complete one alongside
them — about $3 to repair $0.25 on this arm. **`--retry-max-tokens` re-asks only the replies that
died at the ceiling**, which is sound rather than a fudge because a ceiling is not a behavioural
setting: a reply that stopped on `end_turn` at 1,800 tokens is byte-identical whether the limit it
never approached was 6,000 or 12,000. Both `--doc-budget` and `--code-budget` are in the key too,
but only *through the rendered context*, which cuts the other way and is worth exploiting —
raising the document budget leaves a page shorter than the old budget byte-identical, so it re-uses
that reply for free and cannot change its answer. Every one of them is recorded in the score
file's provenance block, because a flag that changes the cache key changed the result.

`--only-cases` takes ids or `@file`, and prints a warning that its F1 is not a result: a set
chosen because those cases previously failed is selected on the outcome being measured.

Stage 4 is the same corpus judged more than once. The free form is a control on this harness and
costs nothing; the paid form is priced first and sends nothing until it is asked twice:

```
uv run driftwood judge-null-run --trials 3 --out data/scores/judge-null-run-free-retrieved.json
uv run driftwood judge-null-run --arm seeded --judges model --trials 3 --dry-run
```

It takes one `--arm`, not several: a second arm multiplies the bill by a factor that buys a
different question rather than a better answer to this one. `--trials 1` is refused rather than
clamped, because a single pass has no width and printing 0.000 from one would be the most
convincing wrong answer this harness could produce. Every flag that sits inside the cache key is
shared with `judge-eval` and comes from the same definition, so a null run cannot quietly measure a
harness that produced none of the results its width is quoted against.

**Caching is the default and opting out is the flag**, which is the way round that matters here.
The corpus is 8148 unique code blobs behind 629 trees, so a forgotten cache produces an identical
table an hour later — a mistake with no symptom except the wait. The path is *derived* from the
model and the chunking rather than fixed, so switching either one writes a second file instead of
colliding with the first. The stamp check would catch a collision and refuse, which is safe but
would make every switch an error cleared by deleting the cache and re-encoding everything; two
files is the version where the safe path is also the cheap one.

Stage 2c is a separate ground truth with its own two commands:

```
uv run driftwood doc-sample
uv run driftwood doc-eval review/2c/SHEET.md --out data/scores/doclabel.json
```

`doc-sample` writes `review/2c/SHEET.md` plus every sampled document and every candidate code
file under `review/2c/text/`, because the clones are bare and a reviewer needs to read the code
to answer. The sheet is handed over with nothing ticked — a judgement suggested by a ranker
cannot then be used to grade that ranker, and a suggestion from anything else is still an
anchor. `doc-eval` reads the filled sheet back and scores the same rankers with the same
shuffled floor, so the only difference between its table and `retrieve-eval`'s is where the
ground truth came from. Add `--embed-model` to include the dense arm.

## Licence

MIT.
