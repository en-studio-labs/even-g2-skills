# even-g2-skills

Claude Code skills for people who build plugins for Even G2 smart glasses.

They come from shipping our own plugin as a solo developer without owning the glasses. Each skill is something we needed and could not find.

| Skill | What it does |
|---|---|
| `glasses-user-sim` | Plays real wearers (a busy manager, a sceptical developer, a first-time older user) through a day with your plugin, drives the Even simulator and your phone page, and reports what would make them quit, ask for a refund or leave a bad review. Every finding is marked **observed**, **inferred** or **hardware-only**, so you know what was really checked. |

## Install

In Claude Code:

```
/plugin marketplace add en-studio-labs/even-g2-skills
/plugin install g2-dev-skills@en-studio-g2
```

Then ask in plain words, in your plugin's folder:

> Try my plugin as real users would and tell me what would make them quit.

## What you need

- Your plugin running on a local dev server.
- The Even Hub simulator.
- Recommended: Even's official [`everything-evenhub`](https://github.com/even-realities/everything-evenhub) plugin, which documents the simulator and its automation API. This repo builds on it and does not replace it.

## Why a simulated user

An expert review checks your plugin against rules. A simulated user checks what a person does when they glance at the lens for one second in the middle of a meeting. On our plugin, two expert reviews had been done and their findings fixed. The first simulated run still found four more problems that would have cost us users, such as a permanent "Double press: exit" hint that a first-time user pressed to dismiss a guide, closing the plugin without knowing it. The full example is in [`references/example-eye-rest-timer.md`](plugins/g2-dev-skills/skills/glasses-user-sim/references/example-eye-rest-timer.md).

It has limits, and the skill is built around them. A simulated user is too clever and too patient, so the skill makes it read only the first line, act in a hurry and forget the code. The simulator cannot show a locked phone, the wear sensor or real brightness, so those findings are labelled hardware-only instead of being guessed. It does not replace a test on real glasses.

## 한국어

Even G2 스마트글래스 플러그인을 만드는 분을 위한 Claude Code 스킬 모음입니다.

`glasses-user-sim`은 가상의 실제 사용자(바쁜 팀장, 구독에 까다로운 개발자, 기계에 서툰 사용자)가 내 플러그인을 하루 동안 쓰는 모습을 흉내 내서, 어디서 막히고 그만둘지 찾아 줍니다. 발견마다 **직접 본 것**, **추정**, **실기기에서만 확인 가능**을 구분해서 적습니다. 보고서는 쓰는 사람의 언어로 나옵니다.

설치는 위의 두 줄이면 됩니다.

## About

Made by [EN Studio](https://en-studio-labs.github.io), a solo developer in Korea and the maker of [Eye Rest Timer](https://en-studio-labs.github.io/eye-rest.html), a break reminder for G2.

Found a trap we missed, or a simulator behavior that changed? Please open an issue.

This is an independent project. It is not affiliated with or endorsed by Even Realities. "Even" and "G2" are names of their respective owner and are used here only to say what the skills are for.

MIT License.
