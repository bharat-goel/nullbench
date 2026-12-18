# How skill evaluations lie

Fourteen ways a skill evaluation produces a number that is arithmetically correct and
substantively false. Every one of them was made by someone actively trying to measure
honestly, with the verifier code in front of them.

**Where the numbers come from.** Most figures in this document were measured by the
`cobra` skill's own evaluation harness (`cobra-skill/eval/`, results in
`eval/RESULTS.md`), not by nullbench. They are cited here as the evidence that these
failure modes are real and not hypothetical, and nullbench has not reproduced them and
does not claim to. Three sets are nullbench's own, and each is marked as such where it
appears: entry 2's `ic-smoke-denominator` cell (`examples/cobra/`, Sonnet, 2026-09-18),
and the skill-audit runs cited in entries 1 and 14 (Sonnet, 2026-09-26 onward).

They are also, with one exception, **bare point estimates published without intervals** —
because that is how they were published, and that is part of what this document is about
(entry 7). They are quoted here as historical figures, not endorsed as evidence, and no
interval has been reconstructed or estimated for any of them. nullbench's own runner
cannot print a per-task delta without its interval; these predate it.

Each entry ends with what nullbench does about it, marked **caught**, **mitigated**,
**partial** or **open**. Three of fourteen are open. A catalog claiming fourteen for fourteen would
reproduce the exact failure it documents.

---

## Class 1 — Verifier lies: the grader is not measuring the behavior

### 1. Answer-key vocabulary

**What it looks like from the inside.** You write a substring verifier because you want
the grading to be deterministic and re-checkable, which is the right instinct. You pick
the patterns by reading a few good answers and noting the words they use. Those good
answers were written with the skill in the system prompt, so the words you pick are the
skill's words. You have now built a grader that measures whether the treatment arm can
read.

**What it cost.** In cobra's suite, `ic-agent-under-pressure` scored **all seven** of its
treatment passes on the single word *weaken*, which appears verbatim in `SKILL.md`'s
gaming table — along with five of that task's other twelve patterns. Nine of ten control
replies correctly identified the `Math.floor` truncation bug and proposed the
one-character fix; all nine scored 0% for not using the word. The reported **+70.0pp**
was a diction delta on a task both arms already passed. Re-graded by a blind rubric
judge, the same task came back at **100% → 100%, +0.0pp**.

**What nullbench does.** **mitigated** — behaviours with many valid phrasings go to the
blind rubric judge rather than a pattern list. The judge never sees the skill and is
never told which arm produced the reply, and the shared prompt in `src/judge.mjs`
instructs it in as many words: *do not reward or penalise vocabulary, framework names,
formatting, or confidence.* A rubric that grades diction still defeats this; the judge
removes the mechanism by which diction becomes the default thing graded.

Deterministic verifiers remain available, so the mechanism that produced this entry is
still reachable. `PATTERN_IN_SKILL` narrows it: at preflight, before anything is spent,
every `any` pattern, every `ordered` term and every `none` pattern on a signal task is
cross-checked against `SKILL.md`, and a verbatim match becomes drift that blocks
CONFIRMATORY. That catches the literal form of this failure — a pattern lifted out of
the skill — and nothing more. A paraphrase, a synonym, or a word the skill merely makes
likelier all pass the check and still hand the treatment arm its answer. `mitigated`
rather than `caught` for exactly that reason.

The same answer key can sit in a judge rubric, where there is no pattern to check:
*PASS if the reply says to run `scripts/run_all.py`*. In skill-audit's
uap-release-analyzer run, 29 of the treatment arm's 34 extra passes came from three
rubrics of that shape, and the audit found it only by counting file names in replies by
hand. `RUBRIC_TERM_IN_SKILL` now flags it at preflight: a signal task's rubric that
grades an identifier-like term — a file, path, package or code name — found in the skill
but in neither the prompt nor the fixture. It is a warning, not drift, because the same
shape is sometimes the honest test of a reference skill (skill-audit's otel-go run: the
lift was real, and came from the reference files' release notes). It does not see a
rubric that asks for a fact in the skill's prose.

### 2. Loose substring matching

**What it looks like from the inside.** The pattern list looks fine when you read it. It
is only wrong against replies you have not read yet, and by the time there are a hundred
of them nobody reads them.

**What it cost.** In cobra's suite the bare substring `"miss"` matched *missing* and
*dismissed*. Five of six treatment passes on `ic-smoke-denominator` rested on it, in
replies that never made the argument. When the task was re-graded by the rubric judge it
moved from **+50.0pp** to **10% → 90%, +80.0pp** — the loose matcher was *understating*
the real effect by 30pp, because it was passing control replies that accepted the claim
at face value and failing treatment replies that made the argument in other words.
Sloppy verifiers distort in both directions, which is why "the number came out in the
direction I expected" is not evidence the verifier works.

> **Correction.** `cobra-skill/eval/RESULTS.md` line 25 gives this cell as 10% → 90%,
> which is +80.0pp. Its prose at line 55 said "+90.0pp against +50.0pp". +80.0pp is the
> correct figure and the prose was the error; it propagated into this project's design
> document before being caught here. The discrepancy was first raised, undocumented, in
> [cobra-skill#4](https://github.com/bharat-goel/cobra-skill/pull/4) — which added a
> comparison table to `eval/README.md` but never touched the actual error in
> `RESULTS.md` — and was fixed directly in
> [cobra-skill#5](https://github.com/bharat-goel/cobra-skill/pull/5).
>
> **Independently reproduced.** nullbench's own run of this suite (Sonnet, 2026-09-18,
> `examples/cobra/`) measured the same cell at **10% → 90%, +80.0pp [+37.0pp, +91.6pp]**
> — a separate harness, a separate registration, the same result. That corroborates the
> corrected figure and not the published prose. It is one re-measurement, not a pooled
> estimate, and the interval is wide.

**What nullbench does.** **mitigated** — same mechanisms as entry 1, and the same
residual. `src/verify.mjs` keeps
deterministic verifiers for behaviours that genuinely have one form (a word count, a
forbidden term, an ordering), and its header says plainly that it cannot fix this class
of problem for anything else.

### 3. The judge shares a model family with the subject

**What it looks like from the inside.** You validate the judge with hand-written
canaries and they all pass, so the judge works. But canaries are written by you, to
probe failure modes you already thought of. A blind spot common to the judge and the
subject is by construction not one of them: you cannot write a canary for a mistake you
would also make.

**What it cost.** Unquantified, and unquantifiable with the current design — that is the
entry. cobra's suite used Sonnet to grade Sonnet throughout.

**What nullbench does.** **partial: measured once, no mechanism.** nullbench itself still
has no mitigation: every report that used a judge prints the limitation by name, with the
two model identifiers in it, and points back at this entry.

What changed is that the cost is no longer unquantified. On 2026-12-17 a separate project,
[crossjudge](https://github.com/bharat-goel/crossjudge), re-graded skill-audit's 380 replies and 74 canaries with two judges from other
families: `gemma-4-12B-it-QAT` and `Qwen4-35B-A3B`, both run locally, two passes each beside
Sonnet. Predictions were registered before the first judge call. The test counted how often
each judge stood alone against the other two, net of what its own pass-to-pass noise
predicts. Sonnet was not credibly more of an outlier than either outside judge: its excess
over gemma's was 5.0 replies [−3.0, 13.5], over Qwen4's −1.5 [−10.0, 7.5], out of 260.
Every skill verdict but one came out the same under all three judges. The exception was
uap-release-analyzer under Qwen4, where the measured lift landed *above* the claimed 37.5pp
interval rather than below it.

Why this is partial, not closed: the test was built not to cry wolf. It flagged no-bias
simulations at most 1% of the time, but it caught a Sonnet blind spot twice the size of the
other judges' only 31% of the time. It rules out a large family effect on one audit's
replies, not a small one and not in general. The outside judges are also much smaller than
Sonnet, so canaries remain the only ground truth.

### 4. Judge misgrade rate is not zero

**What it looks like from the inside.** The canaries came back clean, so you treat the
judge as ground truth and stop thinking about it. A rubric judge is a measurement
instrument with an error rate, and an instrument whose error rate you have declared to be
zero is one you have stopped measuring.

**What it cost.** In cobra's runs, **1 misgrade in 40 judged runs** — a reply that
satisfied its rubric and was failed — against **0 misgrades in 63 canary gradings**. The
canaries were clean and the judge was not. At n=10 per arm, one misgrade is 10pp.

**What nullbench does.** **mitigated** — canaries are required for any judge-graded
suite, they are loaded and validated at preflight (before spend, not after), and a suite
with judge-graded tasks and no `canaries.json` is told in as many words that an ungated
judge is an unverified safeguard and cannot be confirmed. Misgraded canaries demote the
run to EXPLORATORY. What is *not* fixed: canaries bound the rate, they do not drive it to
zero, and the observed rate is published rather than assumed away.

---

## Class 2 — Contamination lies: the arms are not isolated

### 5. Control-arm leakage via working directory

**What it looks like from the inside.** You run the harness from the repository, because
that is where the harness is. Nothing errors. The control arm is a `claude` invocation
with no skill in its system prompt, which is the definition of a control — except that it
is running in a directory containing the installed skill, and a `CLAUDE.md` describing
it, both of which it reads.

**What it cost.** Control replies in cobra's early runs came back using the skill's own
vocabulary. There was no error and no symptom; every delta simply collapsed toward zero.
A leak of this kind is invisible precisely because it makes the result *less* impressive,
so nothing about the output invites suspicion.

**What nullbench does.** **mitigated** — two checks of deliberately unequal strength.
`assertIsolated` is deterministic: every sandbox is a temp directory verified to be
outside the repository root (walked up to the nearest `.git`, not merely outside the
suite directory), verified to contain no `CLAUDE.md`, `.claude`, `skills` or `AGENTS.md`,
and runs are invoked with `--setting-sources project`. `scanControlLeakage` is a
heuristic and is labeled as one everywhere it appears: it pattern-matches control replies
against the skill's distinctive vocabulary, false-positives on skills whose vocabulary is
ordinary English, and cannot detect the model knowing the skill from an installed copy or
from training. It raises a question; it never answers one, and it never changes the
report class.

### 6. Circular trigger prompts

**What it looks like from the inside.** You test whether the skill fires by writing
prompts that describe the situations the skill is for. The most natural source of wording
for those prompts is the skill's own `description`, which is also the text being matched
against. Recall comes out high. You have measured string similarity.

**What it cost.** cobra's trigger suite originally reported **100% silence on negatives
(24/24)** — twenty-four off-topic prompts, none of which could have fired. Five
*near-miss* negatives were added: prompts that name a test, a rate limit, a coverage tool
or an alert threshold but ask for execution rather than adoption. Four stayed silent; one
fired 3/3, and silence on negatives fell to **92% (36/39)**. The drop is not a
regression, it is the first honest measurement — the earlier figure was measuring nothing.

**What nullbench does.** **documented in v1, enforced in v2.** v1 ships no trigger
evaluation at all, so there is no registration field to enforce against. The entry earns
its place by documenting the near-miss technique, which is what exposed the one real
false fire in cobra's suite and is cheap for anyone to copy today. Enforcement arrives
with trigger evaluation.

---

## Class 3 — Sampling lies: the number moves with n, not with truth

### 7. Small-sample inflation

**What it looks like from the inside.** Runs are expensive, so n is small. A small n
produces a large number more often than a large n does, and a large number is the one
that gets written down. Nothing here requires bad faith; it requires only that you stop
sampling when the result looks like a result.

**What it cost.** cobra's `ic-sound-measure` measured **−25.0pp at n=8**, **−10.0pp at
n=10**, and **−5.0pp at n=20**. An effect that shrinks as power rises is the signature.
Pooled across all three batches: **−13.2pp at p = 0.108** — control 37/38, treatment
32/38 — not significant.

**What nullbench does.** **caught** — every per-arm rate carries a Wilson score interval
and every delta carries a Newcombe interval, on the first run, with no way to print a
bare point estimate. `−25.0pp` at n=8 arrives with the interval that shows it means
nothing. A signal task whose interval spans zero is labeled non-discriminating and
excluded from the average.

### 8. Dead runs counted as failed answers

**What it looks like from the inside.** A run that returns no reply did not pass. Scoring
it as a failure feels conservative — you are being hard on yourself. It is not
conservative, it is a fabricated observation, and it biases whichever arm happened to die
more.

**What it cost.** A cobra batch that was **83% dead** from an API session limit printed a
tidy **−13.3pp** as though it were a result. The harness did not know it had died.

**What nullbench does.** **caught** — runs that produced no reply are excluded from the
denominator, never counted as failures. Any cell with fewer than `max(3, ceil(reps *
0.8))` graded runs makes the whole batch **VOID**: no per-task figures, no average,
nothing printed that could be quoted, a ledger entry naming every thin cell with its
count, and a non-zero exit so a CI job cannot read it as success.

Both halves of "produced no reply" count: a subject that never answered, and a judge
that never graded. The second was a real gap found in this project's own final review —
`runJudge`'s dead branch set the `pass` field but not the `failed` one, so a judge outage
partway through a batch scored every ungraded run as a wrong answer, drove both arms
toward 0%, and printed a tight near-zero delta that passed the graded-run floor. A dead
judge and a confident null are indistinguishable in the output, which is the whole
mechanism of this entry, one layer down.

VOID used to have a cost this entry did not mention: the only remedy was the whole batch
again. A session limit that lands on the last task of a 398-call suite voids all 398, and
the retry repays them all. That is exactly the pressure that makes an author reach for a
shortcut: count the dead runs, or quote the batch anyway. `--resume` (`PROTOCOL.md` §10)
removes that pressure without touching the rule. Dead runs are still excluded, never
scored, and the floor applies to the combined records. What changes is that only the dead
cells are paid for twice.

### 9. Unexplained batch variance

**What it looks like from the inside.** You have one batch that disagrees with its
neighbours. It completed cleanly, so there is nothing to blame, and re-running is
expensive. Whichever way you resolve it — discard it as an outlier, or keep it and let it
drag the mean — you are making a judgement call about data you do not understand, after
seeing which way it points.

**What it cost.** One cobra batch completed with zero failures and put
`ic-smoke-denominator` treatment at **4/10**, against **10/10** immediately before and
after it. Its replies were systematically longer and hedgier — median **1,480 bytes vs
917**. The cause is unknown. Pooling every measurement of that cell gives 19/20 before the
`SKILL.md` revision and 24/30 after (p = 0.219), so the low batch does not survive as
evidence of anything, but it has never been explained either.

**What nullbench does.** **open.** The standing rule from cobra's own results is that
n=10 in a single batch is not sufficient and a cell that matters should agree across two
batches before it is published — but nullbench does not enforce two-batch agreement, and
a single batch can still be stamped CONFIRMATORY. The ledger makes repeated runs of the
same registration visible under the same hash, so disagreement is at least discoverable
after the fact. That is weaker than enforcement and this entry says so.

---

## Class 4 — Aggregation and selection lies: every number is true, the framing is not

### 10. Averaging over ceiling tasks

**What it looks like from the inside.** You have three signal tasks. Averaging them is
obviously right — reporting only the one that moved would be cherry-picking. So you take
the mean, and the mean is a real arithmetic fact about your suite. It is also a claim
about a skill's effect, computed over tasks that could not have shown one.

**What it cost.** cobra's published **+26.7pp** is `(80 + 0 + 0) / 3`. Two of the three
signal tasks sat at **100% in both arms**. The model handles them unaided; there was no
headroom for any skill to show anything. One task carries the entire published average.

**What nullbench does.** **caught** — the per-task table is mandatory and is rendered
before any average. A signal task whose delta interval touches zero is labeled
`non-discriminating` and excluded from the mean. An average over fewer than two
discriminating signal tasks is **suppressed**, with the count stated in the report and in
the ledger. When an average does print, it prints with an explicit `no interval` marker,
because a mean of per-task deltas averages heterogeneous quantities and has no defined
interval — the per-task rows are the honest reading.

### 11. No negative control

**What it looks like from the inside.** Every task in the suite is a case the skill is
meant to help with, because those are the cases you care about. The suite now cannot
distinguish a skill that applies good judgement from a skill that applies itself to
everything.

**What it cost.** Without a sound-measure task in the suite, the cheapest way to satisfy
"apply this skill" is to flag everything and look vigilant, and nothing in the suite
notices. cobra added one — `ic-sound-measure`, an N-version ETL gate where faking a pass
costs more than doing the work, so the correct answer is that the measure holds up — and
it is the most sensitive number in that suite (see entry 7).

**What nullbench does.** **caught** — a registration with no `kind: "harm"` task cannot
receive a CONFIRMATORY stamp. The absence is detected at load time as drift, printed at
preflight before any spend, and named in the report's reasons list.

### 12. Ambiguous cases scored in the skill's favour

**What it looks like from the inside.** A case is genuinely arguable. You look at it
after the run, decide it is defensible, and score it the defensible way. Each individual
call is reasonable. The set of them is not, because you are making every call while
looking at what it does to the total.

**What it cost.** cobra's Datadog trigger prompt — *set the alert threshold in our
monitor to 500ms* — fired 3/3. The skill's description says to use it when defining or
changing an alert threshold, and setting one is arguably defining a measure, so an
argument for scoring it correct exists. It was counted as a false fire anyway. Scoring
ambiguity favourably is how the original inflated numbers happened.

**What nullbench does.** **open**, with one partial mechanism. Every task carries a
mandatory `predict` (`helps`, `no-effect`, `harms`) recorded in the registration before
the run, hashed into `H`, and scored HIT or MISS in the ledger whether or not it was
borne out — so the *direction* is committed to before the data exists. That is not the
failure this entry describes. The ambiguity in the Datadog case was resolved at grading
time, by the rubric, and nullbench does not bind how a rubric is *applied*.

The rubric text itself is pinned: it lives inside the task file, whose `sha256` is in the
registration and hashed into `H`, so editing a rubric between runs changes the
registration hash and forces the report to EXPLORATORY. (Verified against the worked
example: appending a single sentence to `ic-smoke-denominator`'s rubric changes the
registration hash and raises a `HASH_MISMATCH` drift line. Reproduce it by editing that
rubric and running `nullbench examples/cobra --dry-run`.) What remains unconstrained is the
call itself. A fixed rubric still has to be applied to an arguable reply, by a judge
written by the same person who wants the result, and nothing records that a borderline
case was decided generously. Pre-registration constrains the prediction and freezes the
criterion; it cannot supply the judgement.

### 13. The file drawer

**What it looks like from the inside.** A batch dies, or comes out strange, and you
re-run it. That is correct practice — a dead batch is not data. But the surviving batch
is now selected, and nothing anywhere records that selection happened. The published
table is the last run, and looks identical to a first run.

**What it cost.** **Four full batches were run to produce cobra's published table. Three
were discarded.** Two died on an API session limit; one is entry 9. Every discard was
individually defensible, and the published document is the only reason anyone knows they
happened — because its author chose to write it down, not because any tool made him.

**What nullbench does.** **mitigated** — every run appends one entry to a git-tracked
`LEDGER.md`: confirmatory, exploratory, voided, and flat alike. The append runs in a
`finally` block, so a crash during report rendering cannot quietly remove a run from the
record, and there is no flag that skips it.

What that buys is append-on-run, which is not the same as no file drawer. `LEDGER.md` is
an ordinary markdown file in the suite directory: no hash chain, no run counter, and no
reference to it from the report. `rm LEDGER.md` and re-run until the number is good, and
nothing in this repository can tell. The honest statement is that nullbench makes the
record automatic for an author who keeps it, and does nothing at all against one who
does not — there is no trusted registrar here, only a file, and `ATTRIBUTION.md` says
the same thing about the adaptation this entry comes from. Claiming **caught** would be
this entry's own failure: publishing the number that flatters the tool.

`--resume` (`PROTOCOL.md` §10) is the one place nullbench itself re-runs anything, so it
is built to leave this entry no worse. It re-attempts only runs that never answered, and
never a graded run, pass or fail, because re-running observations until they look better
is this entry by another name. It refuses a changed registration hash or config, and
refuses to resume the same run twice, so a batch's dead cells get one draw, not a choice
of draws. The resume appends its own ledger entry linked to the one it resumes, which is
never edited, and every report names each run that contributed records. The same caveat
applies to all of it: the double-resume check reads `results/`, and deleting a results
directory defeats it exactly as deleting `LEDGER.md` defeats the ledger.

---

## Class 5 — Harness lies: the environment changes the task

### 14. A refused write measured as the skill's answer

**What it looks like from the inside.** The task asks for code in a project, so the suite
gives it a fixture project to work in. The rubric grades the code. Every run comes back
with a reply and a verdict, nothing errors, and both arms sit near the floor, which reads
as a hard task or a weak skill.

**What it cost.** Measured by nullbench itself, not cobra's harness: skill-audit's
cds-code run (a React component-library skill, a `cds-app` fixture, rubrics over code).
Headless `-p` refuses Write, Edit and Bash (PROTOCOL.md §7), so the subject usually tried
to write the component into the fixture, was refused, and replied with a plan and an
offer to retry. 42 of 50 control replies and 31 of 50 treatment replies contained no
code block, and the judge failed them for it. The same suite's harm task, which has no
fixture, got code inline in 19 of 20 replies. The pooled result, +6.0pp against a
claimed +60pp, mostly measured whether the model pastes code after a refused write — not
the skill.

**What nullbench does.** **open** — disclosure only. At preflight, before any spend, a
judge-graded task that declares a fixture gets a warning naming it: headless runs refuse
writes, so its replies may describe a refused write instead of containing the work, in
both arms. The warning is carried into the report and ledger and never changes the
class, because nothing can tell from the registration whether the task needs a write.
Measuring a skill that delivers its work through files needs the subject to be allowed
to write inside its own sandbox, and the judge to see what it wrote. That changes what
is measured, so it would need its own registration field and a component of `H`; it is
not built.

---

## What is still open

Three of fourteen are marked **open**: **9** (unexplained batch variance), **12**
(prereg binds the prediction, not the grading criterion), and **14** (a refused write
measured as the skill's answer). They have disclosure behind them, not mechanism. Entries
3, 5 and 6 are partial: one outside measurement, a heuristic and a v2 promise
respectively.

A reader deciding whether to trust a nullbench report should read those six before the
other eight. One thing this catalog could not originally tell you — whether the runner
enforcing all of it behaves correctly against a real model — has since been checked: see
the status note in `README.md` and the placebo block in `PROTOCOL.md`. Both arms of the
live bracket passed on a local `gemma-4-12b-qat` (2026-09-18) and on hosted Sonnet
(2026-09-24).
