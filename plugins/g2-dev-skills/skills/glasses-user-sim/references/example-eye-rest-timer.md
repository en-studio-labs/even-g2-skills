# Worked example: Eye Rest Timer

This is the first real run of the skill, on our own plugin, on 2026-12-19. Eye Rest Timer is a paid break reminder: every 20 minutes the lens tells the wearer to look far away for 20 seconds. It has a phone page for sign-in and settings, and a subscription with a trial.

Use it to see the level of detail to aim for. Don't copy the scenes; build your own from `scenes.md`.

## Setup
- Build tested: 0.1.1. Simulator 0.9.5 with an automation port. Phone page in a browser at 375×812.
- Developer-only switches, compiled out of release builds: a forced account state (signed out, subscribed, no subscription, server unreachable), a 1-minute reminder interval and a 5-second rest. Without them one scene would take 20 minutes.
- Personas: Minji, Jake, Jeongho, and Aiko for two scenes about English wording.
- A test email address only. The checkout page was not opened. No code was changed.

## Scene list
| # | Scene | Must | Starting state | Look for |
|---|---|---|---|---|
| S1 | Installs it and sees the first lens screen | must | signed out | Do they know what the app does within three seconds? Is the way to sign in and start the trial visible? |
| S2 | Signs in on the phone with an emailed code | must | signed out, browser | Where do they look for the code? What if the email is slow? |
| S3 | Reads the first guide and goes back to work | must | subscribed | Did they take in "keep it open"? How do they close the guide? |
| S4 | Gets the first reminder while working | must | subscribed, short interval | Do they notice the blinking? Does the first line tell them what to do? Press → 20 seconds → eyes closed → done |
| S5 | A reminder arrives during a meeting | must | same | Do they know how to postpone (swipe)? How to pause? Does blinking disturb the meeting? |
| S6 | Does or skips the eyes-closed step | | same | Did they read what to do before closing their eyes? Can they skip it or turn it off? |
| S7 | Takes the glasses off at lunch and puts them back on | | subscribed | Mostly hardware-only; does the screen they return to make sense? |
| S8 | Opens another plugin and comes back; locks the phone | must | subscribed | Hardware-only; is there any cue that reminders have stopped? |
| S9 | Changes settings (interval, active hours, eyes-closed step) | | browser | Found within 30 seconds? Reflected on the lens? |
| S10 | Pauses and forgets | | subscribed | Next day, can they tell why no reminder comes? |
| S11 | Last day of the trial, deciding whether to pay | must | subscribed, browser | Is the amount and the date visible? Can they find how to cancel? |
| S12 | Trial ended or subscription cancelled | must | no subscription | Do they know their state, how to resubscribe, what happens to their data? |
| S13 | Server check fails (offline) | | server unreachable | Are they alarmed? Do they know what to do? |

## What it found
The basic flow (reminder → press → rest → done, postpone, pause) worked without trouble. Two expert reviews had already been done on the plugin and their findings fixed. The run still found four more quit risks:

1. **Nothing tells the wearer that the plugin is closed.** Jake uses other G2 plugins all day. While he does, no reminders come, and neither the lens nor the phone page says so. Screen cues [observed]; the real behavior [hardware-only].
2. **The trial panel showed the plan and the end date, but not the price, the automatic charge or a way to cancel.** On the last night of the trial Jake could not find "how much, when, and where do I turn it off" in 30 seconds. [observed]
3. **A hint reading "Double press: exit" was always on screen.** Jeongho wanted to dismiss the guide, thought "exit will do it" and double pressed. The plugin closed and he did not know. [observed]
4. **Starting the trial took about four app switches.** The first lens screen said only "Sign in on your phone", and the trial address was plain text to copy into another browser. Jeongho has no account and was stuck at "sign in". [observed]

Later builds fixed the first three: the lens now says how long the plugin was closed and that no reminders came, the trial panel states the price, the automatic charge and where to cancel, and the exit hint says that closing stops reminders. The fourth is only partly fixable, because the plugin's web view cannot open links.

It also turned up false alarms that came from the simulator rather than the plugin: screens that looked unresponsive because the screenshot was taken too early, and blinking that a single screenshot could not show. Those are now in `simulator-notes.md`.

## What it could not see
Everything about a locked phone, the wear sensor, real brightness and whether a phone setting reaches the glasses went into the "only real hardware can confirm" list. One of those items turned out to matter a great deal: a later build passed the simulator and every review we ran, then froze on real glasses because the glasses reported "not worn" while being worn. That is why the skill now starts by listing the device signals the code trusts.
