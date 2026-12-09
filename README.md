# 6.1040 Team Project

This repo contains the 6.1040 final team project of Julia Kozak, Hunter Liao, and Sophia Min.

## Links to Project Files

- [F2: Problem Framing](./docs/f2.md)
- [F3: Concept Design](./docs/f3.md)
  - [Problem Framing](./docs/f3.md#revised-problem-framing)
  - [Concept Design](./docs/f3.md#concept-design)
  - [User Journey](./docs/f3.md#user-journey)
  - [Visual Design Study](./docs/f3.md#visual-design-study)
  - [Live watch and later review screen study](./docs/imgs/f3-screen-study.svg)
  - [Design Summary](./docs/f3.md#design-summary)
  - [Development Plan](./docs/f3.md#development-plan)
- [F4: Alpha Checkpoint](./docs/f4.md)
  - [Source Code](./docs/f4.md#source-code)
  - [Updated Designs](./docs/f4.md#updated-designs)
  - [Updated Development Plan](./docs/f4.md#updated-development-plan)
  - [Deployed App](https://watchparty.mit-sdg.dev/)
  - [Screen Recording](https://youtu.be/MEwEB7-zmpI)
- [F5: Beta Checkpoint](./docs/f5.md)
  - [Source Code](./docs/f5.md#source-code)
  - [Tests](./docs/f5.md#tests)
  - [Updated Designs](./docs/f5.md#updated-designs)
  - [Updated Development Plan](./docs/f5.md#updated-development-plan)
  - [Deployed App](https://watchparty.mit-sdg.dev/)
  - [Screen Recording](https://youtu.be/Svr9dgzl6kw)
- [F6: User Testing](./docs/f6.md)
  - [Task List](./docs/f6.md#task-list)
  - [Report #1](./docs/f6.md#report-1)
  - [Report #2](./docs/f6.md#report-2)
  - [Summary of Lessons](./docs/f6.md#summary-of-lessons)
- [F7: Final Report](./docs/report.md)

## F7 Verification

- Local checks passed with `bun run check`, `bun run check:design`, and `bun run build`.
- The local suite passed **89 tests**. The [citation regression test](./tests/VideoEnhancement.test.ts) checks that enhancement omits citations at or beyond the player duration and still returns a video overview when the duration is unavailable. The [discussion integration test](./tests/Discussion.integration.test.ts) checks that the enhancement endpoint passes the duration through to the generator.
- On the [deployed app](https://watchparty.mit-sdg.dev/), a host added a first video and started a live watch from the follow-up prompt. A guest joined in a separate browser session, saw playback start when the host pressed Play, and paused it for both viewers. A fresh discussion recap also returned a video overview and a suggested answer. This smoke test ran on the existing deployment. The citation fix was verified locally.

## General Setup Instructions

0. The prerequisite software for running tests is Bun and Podman + Compose, with installation as specified [here](https://61040.github.io/fa26/resources/mongodb-setup/) (steps 1 & 3).
1. Within a cloned copy of this repo, create `.env` with the same contents as `.env.example`: 
```
cp .env.example .env
```
*Note:* if you would like to use live AI features, addtionally fill in the `GEMINI_API_KEY` line in `.env` with your own API key:
```
GEMINI_API_KEY=your_api_key_here
```
2. Install dependencies:
```
bun install
```

## Instructions for Running Tests

0. Follow the setup steps outlined in [General Setup Instructions](#general-setup-instructions).
1. Start the DB instance:
```
bun run db:up
```
2. Once that succeeds, run the testbench:
```
bun run test
```

A [saved F5 test run](./docs/test-results.txt) documents the Beta checkpoint.

3. When finished, you can stop the database:
```
bun run db:down
```
