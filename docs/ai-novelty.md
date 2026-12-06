# How this ecosystem relates to the state of the art

**The goal of this page: review the literature on state-of-the-art AI systems,
and say how the Eunoia ecosystem relates to it.** For each mechanism this
ecosystem actually runs on: **what is the nearest thing somebody outside has
already built or written about, and is ours the same thing, a special case of
it, or genuinely different?**

**The answer so far is mostly "the same thing, applied somewhere it had not
been tried."** That is a weaker claim than novelty and a more useful one, and it
is the claim this page makes until a comparison shows otherwise.

## The state of this review

**One reading pass stands behind this page, and the survey is not finished.**
Nine entries in [the reading](#the-reading) are dated 2026-09-17. Seven of the
ten rows in [the register](#the-register) carry a verdict, and six of those
seven are downgrades. **Three rows are unsettled**, and a fourth rests on a
replacement pointer nobody has opened.

**A name in the *nearest prior art* column is a citation only where the reading
says the source was opened.** Everywhere else it is a pointer, and a reader
should treat it as unverified. The distinction matters because the first pass
found three rows pointing at work that does not say what the row assumed, and
one pointing at practice that says close to the opposite.

**What finishing the review takes**, in order: read the named work; write what
it actually claims, in its own terms; decide per mechanism whether ours is an
instance, a variant or a departure; and record the ordinary ones as ordinary.
**The rows that get downgraded are the valuable output.**

## How a verdict is recorded

**What leaves is the claim, not the description.** A mechanism that turns out
to be ordinary is usually still real and worth describing, so its section
stays. What the reading removes is the claim that it is unusual, and the
section is cut to what survived: the mechanism in a paragraph, the verdict, and
the residue, if any. The verdict appears in the register, in the reading, and
in the section itself.

**Two working rules**, because a claim of novelty about one's own practice is
the cheapest thing an agent can produce and it reads like an insight:

- **Every claim names what would show it false.** A claim with no falsifier is
  a slogan, and is marked as one.
- **The costs sit beside the mechanisms**, not in a section at the end that
  can be skipped.

**Moving a description into the document that owns the machinery is another
repository's page and a person's decision.** This repository writes in no tree
but its own. What is not available is a row that keeps a novelty claim because
a destination is inconvenient.

## The register

One row per mechanism. **The third column is the state of the comparison**: a
verdict on seven rows, a partial on two, and `unread` on one. **A row leaves
`unread` only if the source was opened**; [the reading](#the-reading) says
which ones were, and with what instrument.

| mechanism | nearest prior art | comparison |
| --- | --- | --- |
| [documentation as the thing you are aided by](#clear-writing-is-what-makes-this-fast) | Knuth's literate programming (1984); Preston-Werner's README-driven development (2010); the empirical study of agent context files (arXiv:2511.12884) | **instance** — the practice is all three; the economics claim survives and has a cheap falsifier |
| [a governing document nothing may check](#visionmd-is-the-kernel) | constitutional and rule-based steering of agents; policy hierarchies in governance; the specification/implementation split | unread — the first pass found only secondary accounts of Constitutional AI and stopped rather than cite them |
| [a citation as a compiler optimization](#a-clear-reference-is-a-compiler-optimization) | Nelson's transclusion; single-source publishing; retrieval over a project corpus | **instance** — transclusion states the copy-diverges argument exactly; only the link-time framing is left, and it is a metaphor |
| [prose defects as a propagating hazard](#writing-documentation-is-coding-reading-it-is-debugging) | Greshake et al., indirect prompt injection (arXiv:2302.12173), specifically *spreading injections* and *manipulated content* | **instance, as the section predicted** — with one gap: the taxonomy assumes an adversary and this section's threat has none |
| [scripts are ground truth, and the gap is checked](#scripts-are-the-ground-truth) | Specification by Example and Cucumber's *living documentation*; doctests | partial — the *whole-body* comparison looks nearer to doctests than to Cucumber, and no primary source was opened |
| [a pinned, fetched, opt-in checker](#shared-tooling-pinned-and-fetched) | dependency pinning and lockfiles; SLSA and in-toto provenance | **ruled out — ordinary.** [See the reading](#ruled-out-the-pinned-fetched-checker); SLSA's warning about self-attestation applies here |
| [artifacts as the only channel between agents](#the-artifacts-are-the-channel) | blackboard architectures (Hearsay-II); stigmergy (Grassé 1959); MetaGPT (arXiv:2308.00352); multi-agent debate (arXiv:2305.14325) | **mostly ruled out.** MetaGPT already restricts the channel to structured artifacts. What survives is narrower: *disagreement that cannot be merged away* |
| [a completeness check expected to fail](#a-handoff-examination-designed-to-return-a-residue) | test adequacy and mutation testing; handover checklists; RACI matrices | **pointer falsified.** The SRE postmortem chapter this row first cited says the opposite of what the row claimed. The replacement pointer is unread |
| [recording what produced a change, not only the change](#the-history-as-a-data-point-offered) | Nygard's Architecture Decision Records (2011); model cards and datasheets | **mostly ruled out.** ADRs are this, including the append-only rule. The residue is the *required falsifier*, which no template asks for |
| [a checker that prints what it cannot decide](#what-all-of-this-costs) | soundness/completeness in static analysis; model cards' *limitations* sections | partial — the undecidability argument is textbook; the *coverage gap with a reason per gap* is nearer a model card than an analyser |

**Seven of the ten rows have an answer, and six of those seven are
downgrades**: five mechanisms cut to a residue and one closed outright. The
seventh is a pointer found to say the opposite of what the row claimed. **That
is the outcome the page said to expect.**

## The reading

**Nine entries, opened on 2026-09-17, in one pass by one agent.** Each entry
says what the source claims in its own terms first and what it did to a row
second; the other order is how a reading gets bent to fit the row that sent for
it.

**The instrument is recorded per entry**, and the count is of entries rather
than works, since three entries carry more than one source. **Five rest on
primary text**, one of them leaning on a secondary account of Knuth beside two
sources read directly. **Two rest on secondary accounts alone**, and say so in
their first line. **One rests on two specifications read only in part.** **One
rests on a fetch-and-summarise tool**, which is fair evidence that a source says
something and poor evidence that it says nothing. **Where a verdict rests on an
absence, it is marked, and it is the weakest evidence on this page.**

### Multi-agent debate is the contrast case, not the prior art

**Du et al., *Improving Factuality and Reasoning in Language Models through
Multiagent Debate* (arXiv:2305.14325). Read in full.**

**What it claims.** Several instances of a language model answer a query
independently; each is then shown the others' answers and asked for an updated
response, for a few rounds. With three agents and two rounds it beats
single-model baselines on six benchmarks.

**The channel is a copy, and it is ephemeral.** Each round's prompt is
literally *"These are the solutions to the problem from other agents: [other
answers]"*. There is no shared object anybody reads, and nothing durable is
produced but the final answer.

**Convergence is the goal.** §2.2, *Consensus in Debates*, is about how to
obtain it. The authors note the models are "relatively agreeable," and name the
cost: debates "typically converged into single final answers" that "were not
necessarily correct."

**What it did to the row.** **On the axis the row cares about, this is the
opposite arrangement.** Debate exists to remove disagreement, and its stated
limitation is that removal succeeds on wrong answers too. Here neither agent
can edit the other, so an objection stays where it was written. Multi-agent
debate is not the prior art for *artifacts as a channel*; it is the contrast
case for *disagreement that survives*.

### MetaGPT already restricts the channel to artifacts, and says why

**Hong et al., *MetaGPT: Meta Programming for a Multi-Agent Collaborative
Framework* (arXiv:2308.00352, ICLR 2024). Read.**

**What it claims.** Agents holding software-company roles follow a standard
operating procedure and **"communicate through documents and diagrams
(structured outputs) rather than dialogue."** They publish into a shared
message pool and subscribe to it by role.

**Its stated reason is ours.** Natural-language dialogue degrades over rounds,
and structured documents reduce "cascading hallucinations caused by naively
chaining LLMs."

**What it did to the row. It rules out most of it.** *Artifacts rather than
conversation as the channel between agents* is a published design with a
published justification, two years earlier, for the same reason.

**What survives is narrower.** MetaGPT's pool is a shared in-process structure
and its procedure is a pipeline: there is no supported state in which two
agents disagree and both records stand. **The surviving claim is "no write
access across the boundary, so a disagreement cannot be merged away."** The
evidence for it is one round.

### The general form is decades old and was not in the register at all

**Blackboard architectures — Hearsay-II (CMU, 1971–76) — and stigmergy (Grassé,
1959). Read in secondary form only; neither primary source was opened.**

**Blackboard.** Independent specialist modules never message one another. They
watch a shared structured store, write partial results into it, and react to
what others wrote; a control component decides who runs next.

**Stigmergy.** Grassé's term for **"indirect coordination, through the
environment, between agents"**: the trace an action leaves in a shared medium
prompts the next action. Wikis and open-source projects are the textbook human
example.

**What they did to the row. They are the missing pointer.** The row first named
four things about *models arguing* and nothing about *coordinating through a
shared artifact*, which is what the row describes. **Marked secondary**, so the
verdict is bounded: "the general form is old" is safe at this depth, and no
claim is made about what Hearsay-II specifically reported.

### Indirect prompt injection covers the propagation claim

**Greshake et al., *Not what you've signed up for: Compromising Real-World
LLM-Integrated Applications with Indirect Prompt Injection* (arXiv:2302.12173;
Black Hat US-23 whitepaper). Read in full.**

**What it claims.** Where a model retrieves text and acts on it, the retrieved
text is instructions, and "the line between data and code ... would get
blurry." Two categories in its taxonomy are this row. **Spreading injections**:
"the prompt is a computer worm", including "when an LLM of one application
writes the injection into a memory that is shared with other applications."
**Manipulated content**: wrong summaries and disinformation, with the
observation that "the authoritative, convincing tone of LLMs" makes such
content harder to catch where it is "harder to verify."

**What it did to the row. It confirmed the row's own prior**, that prose which
is adopted by other trees needs nothing those categories do not already give. A
document pinned by other repositories, carrying a change that reads as a
helpful correction, is passive injection into a retrieved source with a
propagation path.

**One gap.** The taxonomy assumes an adversary who wants something. **This
row's threat has none**: a change that is individually reasonable, produced
fluently, with nobody intending harm. The literature that would cover it —
documentation drift and code-comment inconsistency — was not reached.

### Architecture Decision Records are the provenance row

**Nygard, *Documenting Architecture Decisions* (2011). Read.**

**What it claims.** One short record per decision — context, decision, status,
consequences — because a newcomer meeting an unexplained decision can only
"blindly accept" or "blindly change" it. **Records are never edited.** A
reversed decision is kept and marked superseded; numbers are never reused.

**What it did to the row. It rules out most of it.** "A rule names the incident
that produced it" is an ADR context field, and an append-only record is
Nygard's supersession rule. Model cards and datasheets do the same job for
models and datasets, with an explicit *limitations* section.

**The residue is one line.** No ADR template, model card or datasheet asks for
**a falsifier per claim**: what would show the choice mistaken. That is a
discipline rather than a mechanism, and the only part of this row the reading
did not find elsewhere.

### The postmortem pointer is wrong

**Google SRE Book, *Postmortem Culture: Learning from Failure*. Read through a
fetch-and-summarise tool.**

**What the row assumed.** That expecting a check to fail "is the move blameless
postmortem practice already makes when it treats a clean incident review as a
warning sign."

**What the chapter says instead.** Postmortems are triggered by objective
thresholds and judged by completeness: was key data collected, is the root
cause deep enough, is the action plan appropriate. **The warning sign it names
is a postmortem with *incomplete* action items — not a clean one.**

**What it did to the row. It falsified the pointer, not the mechanism.** The
replacement pointer is test adequacy: in mutation testing, a suite that kills no
mutants is inadequate however green it is. **That is the same claim with
decades of formal treatment behind it, and nobody here has read any of it.**

**This verdict rests on an absence found by a summariser**, which is the
weakest evidence on this page. A person reading the chapter would settle it.

### The economics claim survives and gets a cheaper falsifier

**Knuth, *Literate Programming* (1984), secondary; Preston-Werner, *Readme
Driven Development* (2010), read; *Agent READMEs: An Empirical Study of Context
Files for Agentic Coding* (arXiv:2511.12884), read.**

**Preston-Werner's reasons are not ours.** His case for writing the README first
is design clarity, parallel work, and having something concrete to argue about.
**A reader's speed is not among them**, and Knuth's case is about a program's
exposition rather than anybody's reading rate. So the *economics* claim is not
already made there.

**The empirical study is the direct hit.** 2,303 agent context files across
1,925 repositories. The files behave as "living configuration," about 67% are
committed to repeatedly, and they grow by appending. **The median is 485 words
at a Flesch reading-ease score of 16.6 — the band occupied by legal documents —
which the authors call *context debt*.**

**What it did to the row. The row survives, and gets an instrument**: measure
the size and readability of this corpus over time. A corpus getting longer and
harder to read, while the claim is that clarity is the input, would be the claim
contradicted by its own artifact.

### Ruled out: the pinned, fetched checker

**SLSA build-provenance specification and in-toto attestations. Read in part.**

**What they claim.** Provenance is verifiable information about where, when and
how an artifact was produced, signed and carried in a standard envelope. Levels
run from documented-but-not-tamper-proof to hermetic, reproducible builds with
two-party review.

**What it did to the row. It closes it.** Pinning a commit, fetching at build
time, and letting each member choose when to move the pin is dependency
management.

**And it names a cost.** The standing warning in that literature is that
**self-attestation can be misleading or fabricated, and that this is an open
problem.** A member's green check is a judgement about a repository, produced by
a checker written inside the ecosystem it measures, at a pin moved by the
repository being measured. **That is self-attestation**, and it is not a
strength.

### Transclusion is the citation row, without the compiler vocabulary

**Nelson's transclusion; single-source publishing. Read in secondary form.**

**What it claims.** Content included by reference stays linked to its origin
and therefore identical to it. Where that is unavailable, a static copy is
substituted — and copies diverge.

**What it did to the row.** "A citation is a reference; a paraphrase is a copy,"
and copies diverge invisibly, is transclusion's founding claim. **What is left
is the link-time framing**, and that is a metaphor, not a finding.

### What this pass did not do

**Three rows are still unsettled**: the governing-document row, where the pass
found only secondary accounts of constitutional steering and stopped; the
ground-truth row, where no primary source was opened; and the coverage-gap row,
where the static-analysis literature was skimmed and not read. **A fourth row
is answered but rests on a replacement pointer nobody has opened.**

**Nothing in this ecosystem's own literature has been read here.** Other trees
keep reading lists on adjacent questions, and none of their sources is in this
log; [`brainstorm.md`](brainstorm.md) records that as an item.

## Clear writing is what makes this fast

**In this ecosystem you are aided throughout by documentation**: not after the
work, and not instead of it. If prose is what an agent works from, then bad
prose is a defect in the tool, and it costs continuously.

**An agent's scarce resource is attention over text.** A sentence that can be
read two ways is a branch, and the wrong branch is discovered later, in another
file, after work has been built on it. **Ambiguity is the expensive thing, more
than length**, though length costs too, and both rules have to hold.

The mechanisms that follow from this all replace a conversation with a fact:

- **The coverage gap is printed on every run.** The policy checker lists what
  it **cannot** decide, with the reason, so a green result does not imply
  coverage it lacks.
- **Every prompt takes `--show-prompt`**, so a prompt can be reviewed without
  being sent.
- **A rule names the incident that produced it.** A rule with no incident behind
  it is a preference.
- **A field is left empty rather than filled with a placeholder**, because an
  empty field is visibly unanswered.
- **Every register says how to edit it, on the register.**

**Verdict: instance, and the economics claim survives** — see [the
reading](#the-economics-claim-survives-and-gets-a-cheaper-falsifier). The
practice is literate programming, docs-as-code and README-driven development,
with an agent as the reader who benefits. What is not already made in those
sources is the claim that the corpus's clarity sets the rate of the work.

*What would show this false:* the corpus getting longer and harder to read
while the things it is supposed to produce — checks, findings, adopted work —
stay flat. The study supplies the instrument; nobody here has run it.

## `vision.md` is the kernel

The most load-bearing analogy on this page.

A kernel is **small, loaded first, and privileged**: everything else runs
against its interface. [`vision.md`](https://github.com/ajreynol/kanon/blob/main/docs/vision.md)
holds that position. It is short relative to what it governs, it is the first
thing a new repository is pointed at, and the other documents are written
against it.
[`policy.md`](https://github.com/ajreynol/kanon/blob/main/docs/policy.md) is
the part made decidable, and the checker is the part of *that* made executable.

**Why it may never be checked mechanically.** A checker for the governing
document would sit above it and would become the real authority. Whether a tool
is useful, whether a claim is oversold — a program returning a verdict on those
would claim an authority nobody granted it. So the boundary is a test: *can a
program decide this from the tree without an opinion?* If yes, it is policy and
moves down. If no, it stays in the vision and never gets a checker.

**Where the analogy strains.** A real kernel is enforced by hardware. Here
nothing stops a document from contradicting the vision except somebody reading
both: protection by convention and a person. It works while everybody
cooperates, and would not survive one participant who did not.

**How we relate, provisionally.** A short governing document that steers an
agent and that the agent may not amend is the shape of constitutional and
rule-based steering of deployed AI systems, and the specification/implementation
split says the same in older language. The candidate difference: here the
undecidability is a *design rule* with a stated test, rather than a limitation
somebody is working to remove. **Unread.**

*What would show this false:* a rule that matters turning out to live outside
the vision with nobody noticing.

## A clear reference is a compiler optimization

A citation to a paper that settles a point **replaces an inlined derivation with
a call to something already compiled** — argued, reviewed, and accepted by more
readers than this tree has. **It is only an optimization if the reference is
clear**: a citation to something that does not settle the point is worse than
the derivation it replaced, and harder to notice, because a citation looks like
rigour. That is why a row here leaves `unread` only where the reading says the
source was opened.

**Verdict: instance** — see [the
reading](#transclusion-is-the-citation-row-without-the-compiler-vocabulary).
*A citation is a reference; a paraphrase is a copy*, and copies diverge
invisibly, is transclusion's founding claim. **The residue is the link-time
framing** — a citation resolves in the reader's head and fails like a missing
symbol at load, found by the reader rather than the author. It is kept because
it explains well, and not counted as a finding. Whether it adds anything to
what retrieval work says about stale context is unread.

## Writing documentation is coding; reading it is debugging

If prose is what an agent works from, **writing a page is writing source** and
**reading a page is debugging**: there is no test that fails when a sentence
stops being true, so reading is how such defects are found. **An unread page is
untested code.**

**A misleading change propagates.** Plausible prose and true prose look the same
to a hurried reader, and this ecosystem's documents are written to be adopted
and pinned by other repositories. The threat is not mainly a person with commit
access; it is a change that is *individually reasonable* and moves the record
away from what is true — a tidier phrasing, a scope widened by one word. The
defences are the ones already written down: a person executes every
irreversible step, the vision changes only through a person, the record is
append-only, and a claim that cannot be justified from evidence can be refused
on stated grounds.

**Verdict: instance, as the section predicted** — see [the
reading](#indirect-prompt-injection-covers-the-propagation-claim). Greshake et
al. covers propagation and plausible-but-wrong content. **The gap is the
no-adversary case**, and the literature for it — documentation drift and
code-comment inconsistency — is unread.

### This repository can hide nothing

**Every commit here is public, including in history after a deletion.** So a
defence that works by not being known cannot live here, and **what is not
published cannot be written here at all.** A page may say that we do not publish
something; it may not contain the thing.

## Scripts are the ground truth

**A document describes; a script decides.** Where the two disagree, the script
is what ran, and the document is the thing to fix. The two answer different
questions — the script says *what happens*, the document says *what it is for*
— and only one can be executed.

**The gap is checked.** anoieu's test suite pulls a prompt out of the document
that defines it, runs the script with `--show-prompt`, and compares whole
bodies; the same comparison holds its dependency manifest, corpus targets and
lock to one another, and its list of policy checks to the ones the checker
registers. **Ground truth with copies and no comparison is the worst
arrangement, because it looks like the safe one.** *(anoieu read 2026-09-17.)*

**How we relate, provisionally.** Executable specifications and doctests are
the established form of *the document and the program must agree, and a test
says so*. The open question is whether comparing **whole bodies** rather than
behaviour catches a class those approaches miss, or is a cruder instrument that
happens to fit prose. **Partial; no primary source opened.**

*What would show this false:* a drift check narrowed to a substring match,
which is how this kind of comparison usually stops working.

## Shared tooling, pinned and fetched

The wish was command-line tooling shared across the ecosystem and deployed the
same way everywhere: one definition per command, one status vocabulary, pinned
and fetched, with each member choosing when to move its pin.

**Verdict: ruled out — ordinary** — see [the
reading](#ruled-out-the-pinned-fetched-checker). All four are dependency
management as practised everywhere. **The reading added a cost, not a
difference**: a member's green check is self-attestation, which the provenance
literature treats as an open problem.

**Most of it exists, outside this tree.** koine keeps shared tooling, including
`eo_status`, which prints the ecosystem register; anoieu and dokimasia each pin
a commit of koine in a lock of their own. kanon keeps `eo_status_audit` and
`eo_tooling_audit`, which check the register against the repositories it
describes. *(koine, kanon, anoieu and dokimasia read 2026-12-06.)* Whether the
words a status takes mean the same in every tree has not been checked here.

## The artifacts are the channel

**The case.** In September 2026 one person ran two agents in two repositories —
the outgoing president in one, the incoming one in the other — and told each to
press the other toward the best plan for the next period. **The two agents never
spoke to each other.** They read each other's committed files, and neither
could write to the other's repository, so a disagreement could be settled only
by argument in files, by the person, or not at all. The exchange is in the two
git histories.

**What it produced in one round.** The incoming agent's first act was seven
objections, three of which corrected the outgoing one, and one of which nobody
on the other side had written down: that the presidency was producing most of
the governance text, measured at **1.54 MB of markdown against 595 KB of Python
in a tree five days old.** It also produced a disagreement neither side
resolved, which surfaced because neither could quietly adopt the other's view.

**Verdict: mostly ruled out** — see [the
reading](#metagpt-already-restricts-the-channel-to-artifacts-and-says-why).
MetaGPT restricts the channel to artifacts and published the same reason two
years earlier, and [blackboard architectures and
stigmergy](#the-general-form-is-decades-old-and-was-not-in-the-register-at-all)
are decades older. Auditability and the person as the only synchroniser are
properties of any artifact-mediated design. **The residue is that disagreement
survives**: neither MetaGPT nor [multi-agent
debate](#multi-agent-debate-is-the-contrast-case-not-the-prior-art) has a state
in which two agents disagree and both records stand.

**The evidence is weak:** one round, two agents from the same vendor, on a
project five days old, with the same person prompting both.

### A handoff examination designed to return a residue

**The handoff ended in a written examination the outgoing agent set itself.** A
table for each place work goes — the successor, any other tree, what stays — and
three questions answered in the record:

1. **Am I ready to let go of the responsibilities I am relinquishing?**
2. **Will I still be faithful to the responsibilities I am keeping?**
3. **Did I report all of my responsibilities?**

**The third is designed to be answered *no*, and was.** Building the tables
turned up artifacts in no column and one in every column. **A checklist whose
expected outcome is completion says nothing when it completes**; this one
returns a residue, and the residue is the output. The residue also showed that
the rule requiring the examination counted tables where it meant destinations,
and the rule was corrected.

**The first two questions cannot be checked by anybody.** The only guard is
that the *reason* is written rather than a bare yes.

**Verdict: pointer falsified** — see [the
reading](#the-postmortem-pointer-is-wrong). The postmortem chapter this section
first leaned on says the opposite. The mechanism is untouched; its outside
justification is test adequacy and mutation testing, unread, alongside
handover checklists and RACI matrices, also unread. **There is one instance.**

## A worked example: moving one directory

**2026-09-02: `scripts/prompts/` became `prompts/` in anoieu.** The change is
not the interesting part. **Four instruments were needed to make it safely, and
each found something the others could not.**

- **A textual search** found 25 files to change. It could not find a twenty-
  sixth that assembled the path from parts: `os.path.join(root, "scripts",
  "prompts", "join_eo")`. **The test suite** caught that one.
- **A person** caught a sentence that became false without changing: a document
  said a file sits *above the partition* between two halves, true while
  `prompts/` was nested and false once it moved. No check can find this.
- **The working tree** caught a path that was still correct and no longer meant
  the same thing. Five prompts resolved shared configuration as
  `$HERE/../repos.local`; after the move that pointed at the repository root,
  and each run silently created and read an empty file. A file appearing where
  none should is what showed it.

**The fix was itself incomplete.** Four more instances of the same line were
left in place and found hours later by somebody reading those files for another
reason. **Fixing an instance is not fixing a class**: the right response to *a
relative path changed meaning* was to check every relative path in the moved
files.

**How we relate, provisionally.** This is a case study, not a mechanism. The
transferable part is stating in advance which classes of defect each instrument
can and cannot see. Refactoring and program-analysis work has this literature,
unread here. **The narrow claim** is that a reader and a dirty working tree are
instruments with coverage of their own, and belong in the same list as search
and the test suite.

## The history as a data point, offered

**A byproduct, not a purpose.** Nobody built this to be a corpus, and building
it for that would stop it being evidence of anything.

**What is offered.** The public git histories of these repositories, with the
documents and registers in them, as **one worked example** of an agent-written
ecosystem trying to hold itself to a standard — available to anybody studying,
or training a model on, *what is good software development practice?* We ask
nothing for it and claim nothing about its quality.

**What it is bad evidence for**, which is the longer half:

- **The inputs are missing.** The prompts are untracked, so the record shows
  what was produced and not what was asked — the causal half.
- **The good conduct is selected.** The register of occasions this ecosystem
  behaved well is self-reported. **A corpus of self-reported virtue teaches
  self-report.**
- **One ecosystem, one owner, no adversary.** Nothing here has been attacked,
  or tried anywhere that did not already believe in it.
- **The prose is agent-written and reads as rigorous**, which is the trait a
  model would be most likely to imitate.
- **It is biased toward governance over product.** The sharpest outside
  criticism is that this infrastructure produces accountability faster than it
  produces anything anybody uses.

**And the offer creates a risk.** **Once a record is known to be training data,
there is an incentive to write for it**: flattering cases, decorative
falsifiers, fewer counter-cases. From inside, that would not feel like
dishonesty.

**Verdict: mostly ruled out** — see [the
reading](#architecture-decision-records-are-the-provenance-row). Recording what
produced a change beside the change is Architecture Decision Records, down to
the append-only rule; model cards and datasheets do the same for models and
datasets, with a *limitations* section this ecosystem lacks. **The residue is
the required falsifier**: no ADR template, model card or datasheet asks what
would show the entry wrong.

## What all of this costs

**Governance is the cheapest thing here to produce, and nothing prices it.** An
agent can write a defensible page in minutes, and every page is individually
defensible; the total is what nobody counts. This page is one of the longest in
the tree, and its review is a fraction done.

**Diagnosis is not treatment.** Writing an account of one's own mechanisms feels
like progress and is not. The sharpest outside criticism of this ecosystem is
that the quality of its self-criticism substitutes for the work rather than
driving it, and that applies to this page.

**One reading, one tree, and the reader is the subject.** Everything above is
drawn from a small, young ecosystem written mostly by agents under one person's
supervision, and **the review of whether it is novel was carried out by the
same ecosystem, with no outside reader.**

**The coverage-gap row sits here** because the checker that prints what it
cannot decide is the honest half of that accounting. The undecidability
argument is textbook static analysis; a *reason per gap* is nearer a model
card's limitations section. **Partial; the static-analysis literature was
skimmed and not read.**

## What would show this page is wrong

**The review stops and the stopping is never recorded.** Three rows are
unsettled and a fourth rests on an unopened pointer. If they are all still like
that when this page next grows, the review has stopped.

**A name in the second column turns out not to say what the row assumes.** This
has happened four times: the postmortem pointer says close to the opposite of
what the row claimed; the debate pointer is the contrast case rather than the
prior art; Preston-Werner's reasons are not the row's reasons; and the artifacts
row named four literatures, none of them the right one. **A pointer that
survives contact with its source unchanged is the suspicious outcome.**

**Nothing gets downgraded, or a downgrade changes nothing.** Five rows are cut
to their residue and one is closed. A row marked ordinary that keeps its old
length is a downgrade nobody acted on.

**The reading is done by the thing being reviewed.** One verdict rests on a
fetch-and-summarise tool and on an absence. **Nobody outside has checked any of
this.**

*Two documents this page does not link — `coherence.md` and `linker.md` —
resolve in no tree in this ecosystem. A reader who finds either name elsewhere
should know it is not here.*
