# Building the scene list

A scene is one moment in a wearer's day: where they are, what they were doing, what the plugin shows them and what they want. Every plugin has the moments below. Turn each one into a concrete scene for the plugin under test, drop the ones that truly don't apply, and add any that are special to it.

Mark as **must** the scenes that decide whether someone keeps the plugin. Run those even when time is short.

| # | Moment | Must | What to look for |
|---|---|---|---|
| 1 | First open, straight after install | must | Within three seconds, does the lens say what this is and what to do next? |
| 2 | Setup on the phone (sign-in, permissions, first settings) | must if there is any setup | Where do they get stuck? How many times do they switch apps? What if an emailed code is slow? |
| 3 | First guide or onboarding text | must if there is one | Did they take in the one thing they must know? How do they dismiss it, and what happens if they press the wrong thing? |
| 4 | The core moment, first time | must | Reading only the first line, do they know what to do? Follow the whole flow to its end. |
| 5 | The core moment at a bad time (meeting, call, talking to someone) | must | Can they postpone or silence it without the phone? Is the lens distracting to them or visible to others? |
| 6 | An optional or advanced step | | Do they understand it before it starts? Can they skip it? Can they find where to turn it off? |
| 7 | Glasses off for lunch, then back on | | Mostly [hardware-only]. You can still judge whether the screen they return to makes sense. |
| 8 | Another plugin opened, or the phone locked | must | Mostly [hardware-only]. Is there any cue that tells the wearer this plugin has stopped? |
| 9 | Changing a setting | | Do they find it within 30 seconds? Is it clear when the change takes effect? |
| 10 | Pausing or muting, then forgetting about it | | The next day, can they tell why nothing is happening? |
| 11 | Money: the last day of a trial, or the first paywall | must if anything is paid | Can they see how much and when? Can they find how to cancel in 30 seconds? |
| 12 | After the trial ends or the subscription is cancelled | must if anything is paid | Do they know what state they are in, how to come back, and what happened to their data? |
| 13 | Something fails (offline, server down, account check fails) | | Are they alarmed? Do they know what to do, or that they need do nothing? |
| 14 | Leaving the plugin | | Does exit behave the way the hint says? Do they exit by accident? |

## Matching scenes to personas
Give each persona the scenes where they are most likely to break things, plus the must scenes:

- The busy one: core moment at a bad time, money.
- The sceptical developer: other plugins and background, money, after cancelling.
- The first-timer: first open, setup, guide, settings.
- The designer with a second language: wording of the core moment, optional steps, ring input.

## Writing a scene down
One row per scene is enough:

| # | Scene | Must | Starting state | Look for |
|---|---|---|---|---|
| S5 | A reminder arrives in the middle of a meeting | must | signed in, subscribed, short interval | Does she know the postpone gesture? Does the blinking disturb the meeting? |

"Starting state" is whatever you need to set before the scene: signed out, trial active, subscription ended, a short timer. Scenes that need a state you cannot set are still worth listing; mark what you could not see as [hardware-only] or "not run".

`example-eye-rest-timer.md` shows a full list made this way.
