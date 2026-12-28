# Tool Fit Checklist

This checklist tests whether a tool, app, workflow or internal system works well enough that people stop noticing it and think about their task instead.

## Where it comes from

Clark and Chalmers (1998) asked when a notebook counts as part of a person's belief. In their example, Otto has Alzheimer's disease and relies on a notebook. They list four features of the notebook that make the case clear. In their words:

1. "the notebook is a constant in Otto's life"
2. "the information in the notebook is directly available without difficulty"
3. "upon retrieving information from the notebook he automatically endorses it"
4. "the information in the notebook has been consciously endorsed at some point in the past, and indeed is there as a consequence of this endorsement"

They call the fourth feature's status as a criterion "arguable", and say the first three "certainly play a crucial role". They wrote about belief. They did not write design criteria. I use the four features as design tests, and that use is my extension. The quotes are from the free author preprint of "The Extended Mind" (*Analysis* 58(1), 7-19). Full citation in [sources.md](sources.md).

My plain names for the four features:

1. Reliably available (constant)
2. Easily accessible (directly available without difficulty)
3. Automatically endorsed
4. Previously endorsed

I added a fifth section, breakdown and recovery, for what to do when the tool becomes visible because it failed.

## Format

Each line has a tick box, the check, a one-line reason, and the source in brackets.

Short names: C&C is Clark and Chalmers 1998. H1 to H10 are Nielsen's ten usability heuristics. Rules 1 to 8 are Shneiderman's Eight Golden Rules of Interface Design.

## 1. Reliably available

The tool is there every time the task happens. (C&C feature 1: constant)

- [ ] **Keep the tool one action away in every place the task happens.** Check phone, laptop and offline. Why: a tool you only sometimes have cannot become a habit. [C&C 1998, feature 1]
- [ ] **Name a fallback for when the tool fails, and show it on screen.** Why: C&C accept occasional gaps, but say that if the notebook were often unavailable when its information would be useful, there might be a problem. [C&C 1998; H1 Visibility of system status]
- [ ] **Show a visible reaction within about 0.1 s and finish common actions within about 1 s.** Why: Nielsen describes about 0.1 s as the limit for feeling the system reacts instantly, and about 1 s as the limit for an uninterrupted flow of thought, though the user loses the feeling of operating directly on the data. Past about 10 s, people want to do something else while they wait. [Nielsen 1993, after Miller 1968 and Card et al. 1991]
  - Note: Doherty and Thadhani (1982) argued for sub-second response. A 400 ms figure is often attached to their names. Treat it as a popular rule of thumb. I did not find it in the report text.
- [ ] **Test with keyboard only, a screen reader and 200% text resize.** Why: a tool that fails for some users is missing for them. [WCAG 2.2, Operable principle and success criterion 1.4.4; Shneiderman rule 2, seek universal usability]
- [ ] **Write down where each critical fact lives. If one person or one file holds it alone, add a second place and name who handles each handoff.** Why: Hutchins studied ship navigation as work spread across a team, instruments and charts. A fact kept in one place has no backup. [Hutchins 1995]

Section score: ___ / 10

## 2. Easily accessible

The tool and its content can be reached without effort. (C&C feature 2: directly available without difficulty)

- [ ] **Make frequent targets large and close to where the hand or cursor already is.** Why: time to reach a target rises with distance and falls with size. [Fitts 1954]
- [ ] **Limit the options at each decision point, or group them under clear headings.** Why: choice time rises as the number of equally likely options rises. Use the law as a prompt to review long lists. It sets no quota. [Hick 1952; Hyman 1953]
- [ ] **Show options and state on screen so nobody has to remember them.** Why: recognising is easier than recalling. [H6 Recognition rather than recall; Shneiderman rule 8]
- [ ] **Place related items close together and separate unrelated ones.** Why: people read near and similar items as one group. [Wertheimer 1923, proximity and similarity]
- [ ] **Make every control look usable.** Add a signifier that shows where to act and how. Why: people cannot use what they cannot discover. [Norman 2013, affordances and signifiers]
- [ ] **Match the layout of controls to the layout of results.** Why: natural mapping lets people predict what a control does. [Norman 2013; H2 Match between system and real world]
- [ ] **Remove steps, fields and visuals that do not serve the task.** Why: every extra unit of information competes with the relevant ones and adds mental load. [H8 Aesthetic and minimalist design; Sweller 1988, extraneous load]
- [ ] **Offer shortcuts for repeated actions, hidden from novices.** Why: experts repeat the same path often, and shortcuts speed them up. [H7 Flexibility and efficiency of use]
- [ ] **Let people move, sort, pin, sketch or annotate items so they can think by acting.** Why: Kirsh and Maglio call actions that change the world to aid thinking epistemic actions. In Tetris, as C&C report it, physically rotating a shape takes about 100 ms plus about 200 ms to select the button, against about 1000 ms by mental rotation. [Kirsh and Maglio 1994; C&C 1998]
- [ ] **Use the words and the order the user uses, and meet WCAG 2.2 AA for contrast and text alternatives.** Why: content people cannot perceive or understand is not accessible. [H2; WCAG 2.2, Perceivable and Understandable principles]

Section score: ___ / 20

## 3. Automatically endorsed

People act on what the tool shows without checking it. (C&C feature 3)

- [ ] **Show a clear result after every action: saved, sent, failed.** Ask a new user to say the current state without clicking, and fix what they miss. Why: if people cannot tell what happened (the gulf of evaluation), they re-check. [H1; Shneiderman rule 3, informative feedback; Norman 2013; Whitenton 2018]
- [ ] **End each task on a clear closing state.** Why: Shneiderman says a clear end gives a signal to drop contingency plans from your mind. [Shneiderman rule 4, design dialogs to yield closure]
- [ ] **Keep behaviour consistent: same action, same result, same word, everywhere.** Why: surprises train people to verify. [H4 Consistency and standards; Shneiderman rule 1]
- [ ] **Prevent the errors that teach people to double-check.** Use constraints and defaults, and a confirmation only for costly actions. Why: each avoidable error lowers trust in the next output. [H5 Error prevention; Shneiderman rule 5]
- [ ] **Make actions reversible.** Why: Shneiderman says reversibility relieves anxiety because users know errors can be undone. [H3 User control and freedom; Shneiderman rules 6 and 7]
- [ ] **Compare the tool's behaviour with the person's mental model, and fix each gap.** Ask "What do you expect to happen if you press this?" Why: Whitenton describes a mental model as a theory of how a system works, and a design that suggests the wrong model misleads people. [Whitenton 2018; Norman 2013]

Section score: ___ / 12

## 4. Previously endorsed

The content is the person's own. It got in because they approved it. (C&C feature 4)

- [ ] **Let the person enter or approve each item themselves, and flag anything added automatically for review.** Why: in C&C's account the notebook entries are there because Otto endorsed them. They call this feature's status arguable, so weigh it below the first three. [C&C 1998, feature 4]
- [ ] **Make correcting an entry as easy as adding one.** Why: in C&C's Twin Otto case, a wrong entry in the notebook means the person is best described as believing the wrong thing. [C&C 1998, Twin Otto]
- [ ] **Show the source and date of each entry.** Why: people can trust old content only if they can see where it came from. C&C do not state this item. It is my application. [H1, applied]
- [ ] **Let people tailor frequent actions and defaults to their own habits.** Why: fit to one person is what lets a tool disappear for that person. [H7 Flexibility and efficiency of use]

Section score: ___ / 8

## 5. Breakdown and recovery (the flicker)

The tool becomes visible when it fails. Heidegger's terms, in the Macquarrie and Robinson translation, are ready-to-hand for equipment in smooth use and present-at-hand for equipment that has broken. The Stanford Encyclopedia of Philosophy cites section 16 of *Being and Time* (German page 73) for the case where a tool turns out to be damaged. I call the switch between the two a flicker.

- [ ] **Log every flicker, the moment the tool becomes visible and you notice yourself using it.** Why: breakdown is when equipment shows up as an object. [Heidegger 1927, section 16]
- [ ] **Fill five columns for each flicker: intent, block, workaround, cost, texture.** Cost is time lost, including recovery. Texture is one word, such as fiddly, anxious, blank, scattered. Why: friction logs are an established practice in developer-experience teams. The five-column format is mine. [Stripe friction-logging toolkit]
- [ ] **Tag each row with the section it hit (1 to 4), using texture as a first guess.** Fiddly points to section 2. Anxious points to section 3. Why: cost shows how expensive a problem is, and texture hints at which condition failed. This mapping is my working hypothesis and is untested.
- [ ] **Write errors in plain language, say what went wrong and what to do next, and keep the person's work.** Why: recovery should cost seconds and no rework. [H9 Help users recognize, diagnose, and recover from errors; H3]
- [ ] **Ask which gulf failed.** Execution: could they not work out how to act? Evaluation: could they not tell what happened? Why: each gulf needs a different fix. [Whitenton 2018; Norman 2013]
- [ ] **Put short, task-based help where the block happens.** Why: help in context beats a long manual. [H10 Help and documentation; H6]
- [ ] **Promote exactly one item per week into something you build. Then repeat the task and check that the tool disappears.** Why: one tested fix beats a long list. This is my own rule.

Section score: ___ / 14

## How to run it

**When to use it.**

- Before you build or buy a tool, a template or an internal workflow.
- When people complain about a tool they use every day.
- At the end of a hard week, to turn irritation into a list.
- In a design review of any tool with daily users.

**A 20-minute friction-log session.**

1. Minutes 0 to 3. Pick one tool and one task people repeat. Write the task in one sentence.
2. Minutes 3 to 13. Do the task for real, or watch someone do it. Each time the tool becomes visible (you wait, hunt, doubt, redo), add a row: intent, block, workaround, cost, texture in one word.
3. Minutes 13 to 17. Tag each row with the section it hit. Add up the cost by section.
4. Minutes 17 to 20. Open the section with the highest cost. Tick its items. Pick one fix.

Example row (Anvil, a tool I use to run AI agent chats):

| Intent | Block | Workaround | Cost | Texture |
| --- | --- | --- | --- | --- |
| Find an old AI agent chat | No search across sessions | Scrolled through the history | Several minutes and my train of thought | Scattered |

I tagged this row section 2, easily accessible, because the chat existed and was hard to reach.

**How to score.** Mark each item Yes (2), Partial (1), No (0) or N/A. A section score is the points you got out of twice the number of scored items. Fix the section with the lowest score first, because it limits the others. Re-run the session after the fix. The section score should rise. This scoring is my suggestion. Nobody has validated it, and I claim no threshold.

## Limits

The four features come from a philosophy paper about belief, and the idea of extended cognition is contested. Adams and Aizawa (2001) argue against it. The checklist works as a design lens that produces testable questions. It does not show that any tool is part of anyone's mind.

Sources: [sources.md](sources.md)
