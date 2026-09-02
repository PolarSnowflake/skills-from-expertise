# Architecture of a set

## The main criterion: a separate skill or part of a neighbour

> **A separate skill is needed if a request exists that should load this one rather than
> a neighbour.** With no such request, it is a section or a separate file of the neighbour,
> not a skill.

The same explains why sets fill up with skills that cannot stand alone: **the boundary was
drawn by the logic of the subject area rather than by the type of request.**

Subject logic says: "diagnosis, strategy, and production are parts of one domain."
The user's task says: "mine isn't working" is one request, "I need to plan the year"
is a completely different one. The second dictates the boundary.

**A badly drawn boundary breaks not the content but the selection:** the wrong skill fires,
and the user gets half the knowledge without suspecting it.

**Criteria for a separate skill, all three required:**

1. **The triggers do not overlap** with existing ones. Verified by comparing descriptions,
   not by eye.
2. **There is enough material for a standalone document.**
3. **The topic cannot be nested** inside an existing skill without distorting its boundaries.

**When adding a new skill, fix the neighbours immediately:** remove from their descriptions
the phrases that now belong to the new one, and add mutual "when this is the wrong place"
references.

## Three architectures for a set

| Architecture | When it works | The cost |
|---|---|---|
| **A flat set of independents** | Tools unrelated to each other | Impossible in a connected domain: the connections will appear anyway and stay unwritten |
| **Core and periphery** | A domain with shared mechanics and specific applications | The periphery does not work without the core and cannot be handed out separately |
| **A strict hierarchy** | Almost never | Fragile: changing one node breaks the whole branch under it |

**Core and periphery is what almost any connected set grows into**, regardless of intent.
A few skills turn out to be foundational: everything refers to them and they refer to almost
nothing. The rest apply the foundational mechanics to specific cases.

**How to tell what you have ended up with:** count the references. Many incoming and few
outgoing means a core. The reverse means periphery, or a router. Few of either means the skill
is isolated and can be handed out on its own.

**A separate note on routers.** A skill that decides nothing itself and only determines where
to go is a legitimate and useful type. Its sign: many outgoing references at small size.

⚠️ **You need as many routers as there are genuinely different entry points, not one per
set.** "One router per set" looks like a tidy rule and gets adopted for exactly that reason,
but entry points differ not by topic but by the nature of the request: someone arriving
with a symptom ("it worked, now it doesn't") is not arriving the same way as someone
arriving with a blank slate ("there's nothing here, where do I start"). One router does not
cover both, because the second kind of request has no fault to diagnose.

**When there genuinely are two routers, they compete** if they catch the same entry point.
Different entry points do not compete, even when they lead into the same set afterward.
Tell them apart by the entry, not by the fact that two skills happen to have many outgoing
references.

## Coverage is a separate check from connectivity

⚠️ **A set can be flawlessly connected inside itself and still fail to catch an entire class
of request.** Connectivity checks what is already in the set and says nothing about what
isn't. The two checks are different, and passing one does not mean passing the other.

**The mechanism behind the gap.** Skills get added one at a time, each closing its own
source or its own topic, and the set stays connected at every step along the way. A whole
class of request can lack a destination not because it was rejected but because nobody ever
phrased it: the source that would have closed it simply hasn't arrived yet.

**The check:** for every source in the set, ask what request it serves, and whether that
request is caught by a single description in the set, including the description of that
skill itself. If not, either a new skill is needed or existing triggers need extending.
Connectivity will not show this gap: the references are all fine, there are no duplicates,
and the request still falls through the set anyway.

*A practical sign: material arrives that isn't a new topic but a different type of request
about a topic already covered, and it turns out nothing in the set catches it, even though
the topic looks closed.*

### A dangling "not for this" is the same missed request in disguise

⚠️ **Every pointer elsewhere has to name a destination that exists.** "That's not for here,
see the skill about X" only works if X is actually in the set. A dangling pointer looks like
tidy routing and so raises no suspicion. It passes every check on the surface, it answers
the request with a refusal, and that is exactly why it goes unnoticed.

**The check:** walk every "not for here" phrasing in the set and find the file it points to,
by meaning, not by name. Pointing at nothing is the same missing request type, just recorded
as a refusal instead of a gap.

**What of this automates and what doesn't.** Orphans, dead ends, and dangling pointers count
mechanically: it's link counting between files, and understanding content isn't required.
Coverage doesn't: deciding whether the set catches a given kind of request means
understanding what that request is, which is judgement, not counting. If you're scripting
this, have the script find orphans and dead ends, and leave coverage as a separate item for
manual review. Trying to automate that one too usually gives a false sense of checking:
the script finds text matches where recognising a new kind of request was actually needed.

### The sign a skill has become connective tissue

A skill that mostly collects requests and routes them onward, rather than deciding anything
itself, quietly turns into an architectural node of the set. At that point it needs more
than one mode block:

- **a routing table** across the whole set: what leads where, and by what sign;
- a **"signs you're at the wrong entry point"** section, so a reader who started in the wrong
  place can tell before working through the content;
- **mutual references with the other entry points**, if there is more than one, see the note
  on the number of routers above.

## A reference without a name doesn't fire

⚠️ **The typical line that looks like a route and isn't one:** "more on this in the
neighbouring skill about choosing channels."

**Why it doesn't fire.** Skills sit in the project, but their bodies aren't in the
assistant's context — only names and descriptions are. The body loads when a description
matches the request, or when the skill is invoked as a separate action. A mention inside
running text loads nothing. The model reads a line like that as a boundary — "not my
job" — and carries on from memory of the subject instead of from the neighbouring skill.

**Two things are missing:**

| What's missing | What that causes |
|---|---|
| **An address** | "the skill about channels" isn't a name, it can't be invoked — it takes a guess |
| **A reason to stop** | a descriptive phrase reads as a footnote, not as an instruction |

**How to write it.** The skill's name in backticks plus the neighbour's content:

> deciding where to promote — the skill `choosing-promotion-channels` on matching
> a channel to the type of demand: covers what each channel is for and hot versus cold

The name gives the address, the description gives the reason to go there. An address
alone isn't enough — without content it's unclear why to stop. This also settles the
older concern about handing a set out in parts: a user without the neighbouring skill
still gets the substance from this same line, not just a direction.

⚠️ **The imperative is set once per skill, not once per reference.** In "How to use
this," add the line:

> **A reference to a neighbouring skill is an instruction to load it, not a footnote.**
> A name in backticks is an address in the set: reach a reference like that, load the
> named skill, and continue from there.

There is no need to rewrite hundreds of phrases into the imperative — the rule covers
the whole file.

⚠️ **Placement matters as much as wording.** In a "wrong place for this" block, ahead of
the work itself, a reference lands at the decision point and fires. In the middle of the
text it reads as a footnote even with an address. Put forks where work genuinely hands
off at the front.

**Names don't belong in `description`.** The 1024-character limit is spent on triggers
and word-level routing; addresses live in the body.

**Negative rules:**
- Don't write "the neighbouring skill," "see the neighbouring skill," "covered nearby"
  without a name
- Don't give only a name without the neighbour's content
- Don't reference a skill that isn't in the set
- Don't reference yourself

**How to check it — mechanically:**
1. Every occurrence of "the skill on/about/for" carries a name in backticks
2. Every name exists as a folder in the set
3. No self-references
4. No backticked names inside `description`
5. A connectivity script matches links by name, not by a synonym dictionary — the
   dictionary lies: capitalization, wrapped lines, and inflected forms all produce
   false orphans

## How to hand them out

| Method | Requirement | When to choose it |
|---|---|---|
| **One at a time** | Every skill is self-sufficient, references name content | A set of loosely connected tools |
| **As a bundle** | Internal coherence, a shared entry point | A connected domain where the periphery is meaningless without the core |
| **Core separately, add-ons separately** | The core is self-sufficient, the add-ons declare their dependency | A large set where everyone uses the core and only some use the periphery |

**What to account for when handing out a bundle:** the metadata of every skill loads at start.
Thirty descriptions occupy context regardless of whether they are needed today. That is
the price of coherence and it is real: a set of thirty skills should not consist of thirty
two-hundred-line skills if half of them can be merged.

**Different layers are handed out separately.** Skills about a subject area and skills about
how to work with skills themselves are different packs: they have different audiences and zero
shared references.

## Fewer skills, more structure inside

**Choosing between "add a neighbouring skill" and "add a section", default to the section.**

The reasons:
- **fewer references**, and every reference is a place where the connection can break;
- **more context**, since the model sees adjacent material at once rather than through
  a pointer;
- **the skill stays complete**, so it can be used without wondering what else to install;
- **cheaper metadata**, one description instead of two.

**Add a separate skill only when the main criterion above is clearly met.** Doubt resolves
in favour of the section.

---

# Updating an existing method

A separate operation, matching neither creation nor simple addition. It comes up when a skill
on the topic already exists and new material has arrived.

**The first question: does the new material add, refine, or refute?**

| What happened | What to do |
|---|---|
| **Adds**: a new case, a new tool, one more branch | Write it in. Check that it does not break the existing order |
| **Refines**: the old rule turned out to be a special case | Rewrite the rule more broadly, keeping the old one as a special case with its condition |
| **Refutes**: the new contradicts what is written | **Don't overwrite.** Handle it as a contradiction: both versions, the frames, the rule for choosing |
| **Duplicates**: the same thing in different words | Do nothing. Check that what is already recorded is the fuller version |

**The most common error in updating is silently replacing the old with the new.** A month
later nobody, including you, will remember that a different claim was there and why it was
dropped. The next time the same source is worked through it will come back, and the work will
repeat.

**Check for a duplicate before writing.** Search by meaning rather than by string: the same
method may be recorded under a different name. A match in topic without a match in wording
is entirely normal.

**If new material showed the method was wrong**, don't delete it, mark it: what was believed
before, what turned out to be the case, and what the new version rests on. The history
of an error is more useful than its absence, because it prevents a repeat round.

---
