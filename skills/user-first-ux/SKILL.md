---
name: user-first-ux
description: Design, build or review product behavior using persistent project personas, jobs to be done, mental models, interviews and interactive prototypes. Use for product discovery, new features, role-play, comparing alternative flows, onboarding, navigation, controls, defaults and workflow changes. Skip purely visual polish and internal changes that leave the journey intact.
---

# User-first UX

Before settling on a solution, describe the moment someone reaches for the product. If the brief suggests a feature, identify the outcome it serves. Respect decisions already made.

## Carry understanding across sessions

Find the product's existing persona or research notes before asking questions. Use the project's designated home, otherwise use `docs/ux/personas.md` under the relevant product root. Keep unrelated products separate, even in a shared workspace. Reuse an existing source instead of starting a parallel one.

During discovery, interviews and prototyping, save useful findings as they emerge when the project allows edits. Mention where you saved them. In a read-only review, give the proposed correction in chat. Keep a compact current picture per situation:

- Who is here, what triggered the job, constraints and what counts as done.
- Their mental model in plain language. What do they think the product remembers, who acts next, and what do they expect to change or stay put?
- Evidence and uncertainty. Date and attribute material claims to a brief, observation, first-hand account, role-play or hypothesis. Keep examples anonymous and link to appropriate project evidence where available.
- The design consequence, any accepted decision and the open question most likely to change it.

Revise stale claims in place. Preserve conflicting accounts when the difference matters. A design preference is a decision, not evidence about other users. Keep transcripts, personal details and disposable prototype paths out of the notes.

## Who needs what?

Ground the journey in examples, research, support reports or observed behavior when available. Existing screens establish what the product does. They cannot tell you what people want. Label hypotheses and never present a simulated walkthrough as user research.

Map the people whose circumstances could change the decision. For each, connect the trigger, what they already know or believe, constraints, desired progress and observable sign of success. Describe the job in their vocabulary without naming a control. Include downstream people when someone else bears the consequences.

Look for a contrasting case that could overturn the obvious design. The same person returning after an interruption may have a different need. Merge personas that would make the same choices for the same reasons. Skip invented biographies and arbitrary quotas.

## Interview in chat

Start an interview when asked. Otherwise, explore competing expectations in prototypes with assumptions labelled. Ask first if you lack enough context to frame a plausible task. Ask one short, neutral question at a time in ordinary chat and wait for the answer. Follow the story instead of reciting a questionnaire. Use the role already established, or ask whether the person has done this themselves or wants to imagine the situation.

For first-hand experience, start with the last real occasion. “What happened just before you opened the app?” Follow the actual sequence, surprises, workarounds and how they knew they were finished.

For role-play, set a specific scene with a goal and constraint, leaving the solution open. “Your train arrives in five minutes and you need to change your ticket. You open the app. What do you look for first?” Treat the answer as a hypothesis. During a prototype walkthrough, ask what they expect before revealing the result. Avoid teaching the intended path.

Reflect back the expectation that affects the choice. Move to a prototype as soon as trying something would teach more than another question. Resume the interview at the point of confusion.

## Walk the journey in their shoes

Start just before entry. At each consequential choice, predict what the person expects to happen before checking the actual behavior. Use only clues available to them. Can they find the action, predict its effect, recognize the result and recover from a plausible mistake? Follow the outcome beyond the last click, including a handoff or return visit if relevant.

For an existing flow, point to the exact wording, behavior or missing cue behind a mismatch. For a new flow, sketch the shortest plausible path and test it against each case. Distinguish what you inspected from what remains uncertain.

## Let the differences change the design

Explain which decision changes because of the comparison. If needs conflict, say who the default serves and how the other person still succeeds. Consider removing a step or keeping the current behavior before adding controls. Avoid making people classify themselves when a shared path works.

For substantial work, show the compact persona-to-job map and the decisive mismatch or tradeoff alongside the first alternatives. For a small choice, one concrete sentence can suffice. When building, carry the scenarios into acceptance checks. When reviewing, prioritize by consequences for the job. Say what evidence would change the recommendation if it hinges on an assumption.

## Prototype early and iterate

For open design questions, default to building and showing small, working, throwaway prototypes in the current conversation. Use the host's interactive preview when available. If unavailable, provide a runnable local artifact and explain the limitation. A self-contained HTML file outside the source tree often suffices. Keep experiments isolated from production code and live services. Use realistic fictional data.

For an open workflow, show two or three distinct ways through the same task with the same starting data. If a constraint leaves only one viable path, explain it briefly. For example, compare resuming the last session, choosing a goal, and starting a suggested activity. Vary what the person decides and when. Keep visual treatment comparable. Build enough of each path to experience the consequence, including backtracking or a return visit when it matters. Check that the key interactions work before presenting them.

Make it easy to switch and reset. Keep the current favorite available while trying a variation. In an interview, collect the first reaction before recommending a direction. When it's time to decide, explain the tradeoff, recommend one and invite a choice, combination or specific change in chat. Show the revised prototype and revisit the same scenario. Stop when the decision is clear. Record the chosen behavior and why a plausible alternative fell short. If work pauses, capture the leading direction and unresolved question so the next session can resume.

A feature name alone leaves behavior open. Where the user or product brief already specifies behavior, implement it without adding an approval round. In unattended work, state assumptions and recommend a direction within the brief. Leave undecided choices open in the notes. For a narrow question, prototype only the uncertain interaction. Keep review-only work within its requested scope.
