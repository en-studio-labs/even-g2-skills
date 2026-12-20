---
name: glasses-user-sim
description: Simulated-user test for an Even G2 smart-glasses plugin. Plays concrete wearers (busy manager, sceptical developer, first-time older user) through a real day with the plugin, drives the Even simulator and the phone page, thinks aloud as each person, and reports what would make them quit, ask for a refund or leave a bad review, with every finding marked observed, inferred or hardware-only. Use this whenever someone building a G2 plugin asks whether real people would find it confusing or annoying, wants it tried "as a real user", wants a usability check without testers or without owning the glasses, or is about to submit or has just changed the UX, even if they don't name this skill.
---

# Simulated G2 user test

Act out real Even G2 wearers using the developer's plugin during an ordinary day, and find where they get stuck, get annoyed or give up.

An expert review (a design critique, Even's design guidelines) asks "does this follow the rules?". This test asks "what does this person actually do in this situation?". Neither replaces the other. On the plugin this skill was first written for, two expert reviews had been done and their findings fixed, and this test still found four more problems that would have made people quit. See `references/example-eye-rest-timer.md` for what a run looks like.

## Start by accepting the limits

A user played by an AI is **too clever and too patient**. It reads every word, already knows the code and remembers the docs. Left alone, that hides exactly the problems you are looking for. So hold to these:

- **Drop what you know.** The persona has not seen the code, the store listing or the docs. They know only what is on the screen. If the reason for a judgment is "the code shows that...", it is not the persona's thought.
- **Don't read everything.** Lens text is glanced at while doing something else. Assume the persona reads **the first line and whatever stands out**, nothing more. If acting on the first line alone goes wrong, that is a finding. On the phone page they read the top two or three lines and then look for a button.
- **Be busy and impatient.** The persona was in the middle of something. When stuck they give up within about 30 seconds or press something at random. Record what they pressed.
- **Keep the device's real conditions.** The glasses have no speaker and no vibration. The phone is in a pocket, locked. The glasses come off at lunch. Opening another plugin closes this one.
- **Label the source of every judgment.**
  - **[observed]** You saw it and pressed it in the simulator or a browser. Attach the screenshot path.
  - **[inferred]** You saw the screen, but how a person takes it is your guess.
  - **[hardware-only]** The simulator cannot tell you. Examples: behavior while the phone is locked, real brightness, wear detection, reading while walking, real tap-then-long-press.

  Writing a hardware-only item as [observed] is the worst mistake this test can make: the developer will believe it was checked and ship.

## Guard against the simulator-to-hardware gap first

The simulator sends no wear-detection signal and has no Bluetooth delay. A build of ours passed the simulator and every review we ran, then froze on real glasses because the glasses reported "not worn" while being worn. Before running scenes:

1. **List the device signals the code trusts.** Search the plugin for `onDeviceStatusChanged`, `isWearing`, `batteryLevel`, connection state, foreground/background events, background-state hooks (`setBackgroundState`, `onBackgroundRestore`), and the results of `createStartUpPageContainer` / `rebuildPageContainer` / `getLocalStorage` / `setLocalStorage`. A name with no hits is "not used"; write that and move on. Reading code is allowed here because this step is you as the tester, not the persona.
2. **For each signal, ask three questions:** what happens when it never arrives, when it is wrong, and when it flips quickly? Write one table row per signal (signal | never arrives | wrong | flips quickly), each cell "tested (file)", "untested" or "n/a". If the plugin has tests that drive its real entry file against a fake bridge, read their titles first; run them when they finish in about a minute, otherwise fill the table from the titles. If it has no such tests, say so and name the untested signals.
3. **Draft the release blockers now and copy them to the top of the report later.** Anything the core promise depends on and only hardware can confirm is a blocker, not a "to be confirmed". For a reminder plugin that is "does the reminder arrive while the phone is locked"; for a reader it is "can the text be read in daylight".

## Prepare

1. **Learn what the plugin promises, from the outside.** Read the store listing or README and, once the simulator is up, look at the first screen. Write one sentence: who it is for and what it does for them.
2. **Pick three personas** from `references/personas.md`, as different from each other as possible, and fill in why each one installed this plugin. If the developer names their own users, build those instead.
3. **Build the scene list** with `references/scenes.md`. It gives the moments every plugin has (first open, core use, interruption, coming back, money, failure). Turn each into a concrete scene for this plugin, mark the ones that must run even if time is short, and put the list in front of the developer before you start. If you can't ask (you are a subagent, or nobody is answering), don't wait: carry on and put the list at the top of what you return.
4. **Bring up the tools.** `references/simulator-notes.md` has the commands and the traps; read it before the first run.
   - Dev server: if it already answers, don't start another. Stop only what you started.
   - Simulator: start it with an automation port so you can send input and take screenshots.
   - Phone page: a normal browser at phone size. This browser tab and the phone page inside the simulator are **not connected**, so "does a change on the phone reach the glasses?" is [hardware-only] unless you can see it in the simulator's own web view.
   - Fast-forward switches: long waits make the test impractical. Look in the README and the entry file for developer-only switches (short intervals, a forced account state) and use them. If there are none, note in the report that adding some behind a build-time development flag, so they cannot work in a release build, would make this test much cheaper; don't add them yourself. A dev mode that saves nothing will show first-run screens every time; don't report that as a product problem.
5. **Make a results folder**, for example `docs/reviews/<date>-user-sim/`, with `shots/` inside. Name screenshots `<persona>-<scene>-<number>.png`.
6. **Plan the time.** A scene takes one to two minutes of real waiting when timers are involved. Three personas and eight scenes take about an hour.

## Safety

- No real sign-ins or payments. Change account state only through developer switches or test accounts the developer gives you. Never type a real email address or card number. Open a checkout page only to read it.
- Don't change the code. This skill only finds things; the developer decides what to fix.

## Run: persona × scene

For each scene:

1. **One line of situation.** "10:30 am. Minji is halfway through a spreadsheet when the lens starts to blink."
2. **Goal.** What the persona wants right now: "finish this fast and get back to work", "it's a meeting, make it go away".
3. **Act and think.** Really operate the plugin one step at a time and take a screenshot at each step. Write three lines per step:
   - Saw: the first line, or whatever stood out
   - Thought: in the persona's own voice, short
   - Did: the input you actually sent
4. **Time and effort.** How long it took to understand the lens text (flag anything over two seconds), how many presses, and whether the phone had to come out.
5. **Outcome.** Done / done but annoyed / gave up.

Don't stop the persona from doing the wrong thing. Real people do. What happens after a wrong action is the most valuable material in the whole test.

## Report

Write `report.md` in the results folder, in the developer's language and in plain words:

```markdown
# Simulated user test: <plugin> <version> (<date>)

## One-line verdict
<ship as is or not, and the single biggest problem>

## Quit risks (fix before release)
| # | Who, which scene | What happened | Why it matters (quit / refund / bad review) | Evidence | Direction for a fix |

## Friction (fix soon after release)
(same table)

## Minor
(short list)

## What went well
(places the personas got through without trouble; don't invent any)

## Only real hardware can confirm
(a list a tester can follow: what to do and what to look for, one line each)

## Day log per persona
(per scene: saw, thought, did, outcome)
```

In the Evidence column write [observed] with a screenshot path, [inferred] or [hardware-only]. Split it when one label doesn't fit: "screen is [observed] shots/…, real behavior is [hardware-only]".

Rank by **"would this person quit or ask for their money back?"**, not by which rule was broken. When several personas hit the same problem, say so and move it up.

Finish by telling the developer the verdict, the quit risks and the hardware-only list in a few lines, and ask which ones they want fixed.

## If you run as a subagent

Writing the report file may be blocked. In that case return the whole report as a markdown code block in your final message so the main session can save it. Saving screenshots is usually not blocked.
