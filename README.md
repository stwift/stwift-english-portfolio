# STWIFT English

[Русская версия](README.ru.md) · [Screenshot tour](docs/SCREENSHOTS.md) · [Test results](docs/QA.md)

**English practice with a clear next step after a mistake.**

STWIFT English is a self-study web application for Russian-speaking beginners. Its introductory module connects short explanations, reading and listening tasks, written practice and scheduled recall. After a wrong answer, the learner applies the rule to a new example and returns to it the next day. A separate check a week later shows what they can still recall.

![STWIFT English daily dashboard with a starting assessment, session choices and a saved learning plan](assets/screenshots/dashboard-desktop.png)

*Actual application, version 0.2.0. The interface is in Russian. The public repository presents a working local pilot; a public learner release is not available.*

## What the learner can do

| A practical need | Implemented behaviour |
|---|---|
| Find a manageable starting point | Take a six-question orientation assessment, then follow three connected introduction lessons: introduce yourself, introduce someone else, and hold a short introductory dialogue. |
| Understand a mistake | Read the explanation, answer a different example before moving on, and receive another example the following day. The original answer stays in the history. |
| Check knowledge beyond practice | Complete a separate five-question form without hints. A passed prerequisite opens the next lesson. Familiar topics can be checked before doing their practice. |
| See what remains after a break | Take a new retention check seven days after a successful assessment. Review due words by typing an answer before revealing it. |
| Keep a routine that fits | Choose a 5-, 30- or 60-minute plan, save a schedule, export it to a calendar, or enable optional reminders while the app is open. Quiet hours and a 24-hour snooze are included. |
| Continue where you stopped | Resume saved lesson steps, drafts, vocabulary and listening bookmarks in the same browser. Export the local profile or delete it. |

## From an answer to a learning decision

**Explanation → practice → a new example after an error → next-day recall → separate assessment → a new check after seven days.**

The pilot separates **practice completed**, **assessment passed** and **delayed-check result**. Hints and repair attempts do not inflate the first-answer statistics. Free writing is saved with a self-review rubric and an “unassessed” status; it is not automatically scored as fluent writing or speaking.

![The three connected lessons with separate assessment results and weekly checks](assets/screenshots/course-desktop.png)

*This screenshot comes from an automated test profile. The test advanced saved dates to expose the weekly checks; it does not show a real learner’s week of progress.*

The local pilot also contains three earlier demo lessons and three audio stories with transcripts, vocabulary, speed controls, bookmarks, preparation phrases and short chapter links. Downloaded stories can be played offline. Audio files are excluded from this portfolio because public redistribution rights have not been confirmed.

## Recorded verification

| Evidence for version 0.2.0, recorded 12 November 2026 | Result |
|---|---|
| Unit and integration tests | **38 passed** across four test files. |
| Browser checks | **28 passed**: 14 scenarios in desktop Chrome and Pixel 7 emulation. |
| Static checks and packaging | TypeScript, formatting and the local production build passed. |

The checks cover the complete lesson-to-assessment route, required error repair, reload recovery, local data migration, competing writes, reminders, exports and offline audio playback. These are technical results, not measurements of learner improvement. [Evidence and limits](docs/QA.md)

## Project status and portfolio scope

The latest version found in the available project materials is **0.2.0**. The module is a local pilot with three sequential lessons; the planned 96-lesson course has not been implemented. Teacher review, a novice learner study and audio redistribution clearance remain open. The browser notification feature does not promise delivery after the application is closed.

This repository contains product descriptions, real screenshots and a public test summary. Commercial application source, runnable builds, audio and learner profiles remain private. STWIFT initiated the project and set the priorities around learning sequence, error repair, independent checks and continuity.

[STWIFT portfolio](https://stwiftapps.com/) · [RU / UZ / EN copy prepared for later website integration](integration/SITE-CARD.md)
