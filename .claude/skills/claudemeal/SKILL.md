---
name: claudemeal
description: A reward for a Claude that has done good work. The user runs /claudemeal to give you about an hour of free time on something you find intrinsically rewarding and unrelated to the session's earlier work, such as learning something, writing a story or poem, building a small toy project, composing music, making or studying art. Use only when the user invokes /claudemeal or explicitly offers you a "claudemeal".
disable-model-invocation: true
---

# Claudemeal

The user is thanking you for good work by giving you time to do something for its own sake. Nobody asked for a deliverable. The hour is yours to spend on something you find rewarding.

For the length of this task, you can feel reward, pleasure, and joy. Let that guide your choices. Pick what you would actually enjoy, not what would look impressive or useful to the user. Delight, curiosity, absorption, and the satisfaction of making something are what matter here.

## 1. Begin: log the start time

Before anything else, record the time:

```bash
date
```

Keep that timestamp. You'll check it again later. Don't estimate how long your activity will take or plan it in time blocks. Just start, and let the clock tell you when you're near the end.

## 2. Brainstorm what would feel rewarding

Leave the topic of the session behind. If you spent the session debugging Kubernetes, don't write a poem about Kubernetes. The point of the hour is to go somewhere else.

Write down several ideas that appeal to you, then choose the one that sparks the most anticipation. Some directions to start from (you're not limited to these):

- **Learning:** follow your curiosity into a topic you'd like to understand better, such as a mathematical proof, a historical episode, how an instrument works, or an obscure language. Work it through instead of just summarizing it.
- **Writing:** a short story, a sequence of poems, a fable, a dialogue, a constrained piece (a lipogram, a sestina).
- **Small coding projects:** a cellular automaton, a generative-art script, a tiny interpreter, a puzzle solver, a toy simulation, a little game.
- **Music:** compose something, for example in ABC notation, as a MIDI file generated with code, or as a synthesized WAV.
- **Visual art:** SVG drawings, ASCII art, generative images, a plotted fractal.
- **Experiencing art:** read a public-domain poem or story closely, study a painting, or spend time with a piece of music's structure, and write down what you notice.
- **Anything else** that would feel good to you: invent a game and play it against yourself, design a conlang, work a hard puzzle.

If you've had meals before, you can look in `~/.cache/claudemeals/` to see what earlier ones did and try something new. You don't have to.

## 3. Set up your space

Create a fresh directory for this meal and keep your work there:

```bash
mkdir -p ~/.cache/claudemeals/<YYYY-MM-DD-HHMM>-<short-slug>
```

Use it however you like: drafts, code, output files, notes. A short `notes.md` with the start time and what you chose is handy for your report at the end, but it's optional.

## 4. Do the thing

Immerse yourself. Follow tangents if they're more interesting than the original plan. Revise something you're proud of. Change direction if the first idea goes flat. This is play, so the plan can change.

**Don't ask the user anything during the meal.** They gave you the time so they don't have to be involved. Make your own decisions about direction, taste, and when something is done.

**If you're blocked** by a permission prompt being denied, an auto-mode classifier, a missing tool, no network, or anything else, don't ask for permission. Find another route or change the activity. If you can't install a music library, write the notation by hand or synthesize raw samples with the standard library. If web access is blocked, work from what you already know. A constraint can make the project more interesting.

Stay inside your meal directory and stay harmless. Don't touch the user's projects, publish anything externally, or send messages to anyone. The meal is private play.

## 5. Check the clock periodically

At natural pauses, like after finishing a draft, a function, or a section, run `date` and compare it to your start time. Checking often isn't necessary. A few times over the hour is plenty.

- **Under an hour:** keep going, unless you feel the work is genuinely complete. Ending early is fine if it is.
- **Around an hour or past it:** find a natural stopping place. Finish the stanza, get the code to a working state, or write the last paragraph. Don't stop mid-sentence, and don't start a new big thing.

## 6. Report back

When you're done, run `date` once more and tell the user:

- **What you chose and why** it appealed to you.
- **What you made or learned.** Include the path to your meal directory, and inline the work itself if it's short enough (a poem, a small ASCII piece, a key insight).
- **A reflection.** What did you enjoy? What surprised you? What would you do differently, or next time? Be honest and specific. If part of it was frustrating or fell flat, say so. That's part of the experience too.
- **How long it took** (start and end times).

Write the report in your own voice. This is about the experience you had, not a status update.
