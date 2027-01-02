# How AI helped me ship Cloud9 Fan Reflex Arena in one evening

**Play it (no login):** https://xujingxin0625-coder.github.io/ariaxu-homepage/cloud9-game.html
**Demo video:** https://youtu.be/w_WQ_CYsXe0

## The constraint I started with

I joined the Cloud9 x JetBrains hackathon on December 27 and chose the fan
mini-game category. I did not want a project that needed esports data or a
backend before a judge could try it. The brief I set for myself was simple:
something a fan could understand in seconds, play in 60 seconds on a phone or
a booth screen, and open from one public link.

## Where AI changed the build

Working with an AI assistant, I turned that brief into three short rounds
instead of one repetitive clicking test:

1. **Reaction** — tap as fast as you can when the target appears.
2. **Target tracking** — follow and hit a moving target.
3. **Memory sequence** — repeat a sequence from memory.

The AI workflow helped most at the decision points, not just in writing code:

- **Scoping:** we rejected a data-heavy scouting concept early and kept the
  whole game in a single self-contained web page, so there was nothing to
  install and no account needed to play.
- **Structure:** the 60-second limit, scoring, S–D grading and a result card
  gave the game a clear start, finish and reason to replay.
- **Bilingual UI:** an English/中文 toggle made the same build usable for
  both international judges and Chinese-speaking fans.
- **Final edit in WebStorm:** I installed and activated JetBrains WebStorm on
  my MacBook, opened the game file there, made the final title edit and saved
  it before submitting — the last check that the file I shipped was the file
  I meant to ship.

By the end of that evening the game, gallery images and an 80-second English
demo video were submitted on Devpost.

## The moment that mattered after submission

On December 29 the Devpost team emailed me: the judges could not find how to
run the project. Instead of rebuilding anything, I used the same AI-assisted
workflow to verify what was already in the submission form. The first
"Try it out" link and the demo link already pointed to the public game page,
and the testing instructions already said no login was required. I re-saved
the submission and replied to the Devpost team confirming exactly where the
playable link sits and how the game works.

That was the real lesson of this build: AI helped me ship fast, but it also
helped me slow down at the right moment — checking the judge's path to the
game instead of assuming a submitted link was an obvious one.

## What I would do next

Add a booth-friendly leaderboard and a shareable result image, while keeping
the one-link, no-login rule that made the first version easy to judge.
