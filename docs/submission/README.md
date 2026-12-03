# Head-to-Head — proposal and code

**SIC Data-hack Challenge 2026 · finalist version, 3 December 2026**

Head-to-Head turns the two hockey intermissions into a short mobile game about the match fans just watched. Pick which of two players had the higher hidden statistic, lock the answer, then discover the numbers and why that contribution matters on the ice.

## Review links

- [Play the public prototype](https://quentin-gigon.github.io/thinksport-hackathon/#play)
- [Public code repository](https://github.com/Quentin-Gigon/thinksport-hackathon)
- [Full proposal in text](PROPOSAL.md)
- [Reviewer walkthrough](REVIEW_GUIDE.md)
- [Shared-event setup and deployment](../../arena-server/README.md)

## Finalist submission scope

The finalist package has four parts: a presentation (title slide, five content slides and end slide), a captioned demo video under three minutes, the playable prototype and this public repository. The presentation and video are shared through Agorize and are not stored in this repository. [PROPOSAL.md](PROPOSAL.md) is the longer text version of the concept.

The video shows a run on the shared event server with fictional players, fictional statistics and scripted test fans.

New in this version: the result of each call is visible at a glance. A correct call shows a green banner with the points won; a miss shows a red banner and marks the fan's pick, with the right answer in green.

## What judges can verify

The public GitHub Pages app is a **same-browser rehearsal** with fictional players and synthetic period statistics. Separate devices open independent rehearsals. The source includes the shared LAN event server and a deployable Cloudflare backend; a shared public HTTPS event is not yet provisioned.

The learning explanations connect metrics to hockey actions while stating their limits. Confidential supplied match records are not included in the source, screenshots or public demo. A real match requires authorised period data and permission to show selected values.

## Verification on 3 December 2026

- `node --test tests/*.test.js`: 10 Head-to-Head tests passed.
- `node arena-server/lan.integration.mjs`: three independent fan clients completed both breaks, published both leaderboards, resumed after a server restart and verified one final winner's private claim.
- Browser captures at 390 × 844 show the current mobile choice and blocked-shot explanation. These are prototype screenshots, not evidence of an audience trial.

No stadium-capacity test, cross-age user study or measured engagement impact is claimed.
