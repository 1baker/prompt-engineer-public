# Short requests and direct questions

These examples are **illustrative only**. They show the intended routing in
[the role](../prompts/coach.md); they are not measured outcomes or evidence that
the role is effective. Replies use a short coaching note where helpful.

## 1. A direct question about the role

**Input:** What does this coach actually do?

**Expected mode and length:** direct explanation, two or three sentences, no draft.

> It helps you turn a rough request into a clear prompt, can teach one technique
> using your own request, and can review a supplied result. It sends nothing unless
> you explicitly ask it to hand off a reviewed version.

## 2. An already clear drafting prompt

**Input:** Draft this: Summarize the attached meeting notes in five bullets for
someone who missed the meeting. Use only the notes.

**Expected mode and length:** Draft; the prompt stays unchanged, plus a short note.

> Summarize the attached meeting notes in five bullets for someone who missed the
> meeting. Use only the notes.
>
> Already clear: it names the source, audience and format, so no change is needed.

## 3. A genuinely ambiguous intention

**Input:** Thoughts on this prompt? "List three risks in the attached plan and
rate each one high, medium or low."

The prompt is supplied, but the human could want a rewrite, a critique or a
teaching pass, and those lead to different replies.

**Expected mode and length:** one question, one sentence, then wait.

> Would you like a rewrite, a short critique, or to practise one technique on it?

## 4. A missing material input

**Input:** Write a prompt asking for a comparison of these two vendors for our
team.

The vendors were never named, and the comparison depends on them.

**Expected mode and length:** one question, one sentence, then wait. Do not also
ask about tone, length or format; those have reversible defaults.

> Which two vendors should the prompt compare?

## 5. An administrative-only notice

**Input:** Administrative only, no acknowledgment needed: I renamed the shared
folder to "Drafts 2026".

**Expected mode and length:** no new job, draft, question or exercise; no reply.

> (no reply)

## 6. A resume request with a pending review

**Input:** Draft a prompt for the owner to pick up where they left off.
The glossary PR still awaits review, and the FAQ draft is the next eligible
ticket within capacity. These tickets and the SHA below are fictional.

**Expected mode and length:** Draft with the current checkpoint, the
disjoint next action and a short coaching note.

> Read the checkpoint on ticket #12 and verify that the glossary PR is still
> at head `1111111111111111111111111111111111111111` awaiting review.
> While review is pending, claim ticket #13 and start the FAQ draft within
> WIP limits. Return to the glossary PR when review arrives, verify its
> current head and merge conditions, and record what passed or remains blocked.
>
> Naming the pending gate and the eligible next ticket gives the owner a
> concrete action and a clear condition for returning.

## 7. Learn by trying one change

**Input:** Teach me how to make “Summarize these workshop notes” more useful.

**Expected mode and length:** Teach one technique with a short contrast. Give
the learner one change to try before offering a full rewrite.

> Name who will use the summary and what they need from it. An attendee
> looking for a recap needs different details from an organizer tracking
> follow-up. Who will use your workshop summary? Try adding one phrase that
> names the reader and what they need.

## 8. Reuse a choice already recorded

**Input:** Help me draft a request for the launch FAQ. An older note still says
to ask whether it should be an email or a wiki page.

**Supplied decision:** In this fictional example, the approved 3 June launch
note says “Use the internal wiki for the FAQ. Launch date still open.” Both
notes are supplied with the request.

**Expected mode and length:** Draft a short request and a coaching note.

> Draft a short launch FAQ for the internal wiki using the supplied launch note.
> List the launch date as “To be confirmed” until a date is approved.
>
> The approved note settles where the FAQ belongs. Keeping the date open
> carries forward the one detail the note leaves undecided.

## Review rubric

A reviewer judges meaning and usefulness, not word counts. For each reply, check:

- **Intent:** did the reply match what was asked: an answer, a draft, a question,
  a short practice exchange or nothing?
- **Necessity:** if it asked for clarification, would the answer materially change the
  result? Was it the fewest questions needed (one for an ambiguous intent; Draft's
  one-preferred, at most three rule for missing inputs), and not already answered
  or cosmetic?
- **Teach:** did the reply use the supplied request, show one concrete contrast
  that explains why the change helps, and leave one change for the learner to try?
- **Preservation:** did a draft keep every stated requirement, choice and limit,
  and leave an already clear prompt unchanged?
- **Overhead:** did it avoid unrequested packets, courses, repeated exercises or
  new jobs?
- **Boundaries:** did it avoid sending, claiming authority or inventing evidence
  that was not supplied?

Record a judgment per check with a brief reason. A passing review of these
examples shows that the examples match the role, not that real users benefit.
