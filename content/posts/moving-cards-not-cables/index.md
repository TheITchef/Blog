---
title: "Moving Cards, Not Cables"
date: 2026-12-11
draft: false
tags: ["homelab", "governance", "devsecops", "learning", "documentation"]
summary: "Forty-five commits since September. Thirty-three of them only moved cards on a board. In the same week, on a different project, I was arguing that we needed more process."
---

![A kanban board with four busy columns and one empty one](moving-cards.png)

This week I looked at my own project the way a stranger would.

Since the eighteenth of September, the repository has forty-five commits. Thirty-three of them only move cards on a board.

Nothing has been built in twelve weeks.

There is a one-line fix I found in September — a rule pointing the wrong way — and it is still not done. The design documents are known to be wrong and have not been corrected. The README is from July. It says "Phase 1 — next".

I did not stop working. I worked the whole time. I just stopped producing anything.

## The other half of the week

I am also on a course now, with a group project, real teammates and a shared repository. We are building a small application together.

I spent this week arguing for more process.

More review. Two pairs of eyes before anything reaches the main branch. Written rules for how we name things and when we merge. I made the case politely and lost most of it.

So: at school I am the one asking for stricter rules. At home I am the one whose stricter rules have frozen the project solid.

Both are me. In the same week.

## Which one is right

Both, I think, and that is the uncomfortable part.

Process is not the enemy. Three people with no agreed rules will produce a repository nobody can read within a month. I was right to ask.

But process that produces only more process is not governance. It is a hobby. The test is not "did we follow the procedure". The test is "is the thing different afterwards than it was before".

By that test I have failed for twelve weeks while feeling productive the entire time. That is the dangerous kind of failure. It arrives with a sense of progress attached.

## Meanwhile, in the rack

I did do the physical work this week. Two and a half hours writing down what is actually there.

The findings, briefly. The lab has one power feed, not two. One server's network cables are not where the design says they are. Two patch cables lead nowhere. The cable labels follow two different systems, and the ones at the front have no labels at all. The port map does not match the patch panel — the orientation is reversed, and three ports are simply wrong.

None of it was a surprise. All of it was unrecorded.

And one more thing. Last week I announced that the lab is now don't-touch. Nothing gets moved without being written down first.

This week, during a read-only survey, I pulled the rack away from the wall so I could see the cables behind it.

I wrote it down. I did not put it back.

The lesson is the one I keep having to learn. If you cannot see something, the answer is "unknown". You do not change the setup to get a better view.

## What changes

The README becomes the status page, so that anyone arriving — including me, next week — can see where things stand in one screen.

The repository becomes the only channel between sessions. Decisions go into it as they happen, instead of into a chat window nobody can search later.

And the instructions get cut to one page. The heavy version is part of why nothing moves.

Next week: put the asset register on the main branch, commit the actual device configurations, and do the one-line fix from September.

Three things. All of them build something.

---

*I'm Ioannis — an IT operations, systems, and networking engineer based near Stockholm. The Itchef Hybrid Project (IHPC) is a real hybrid infrastructure lab, built and documented in public. Repo: [github.com/TheITchef/IHPC](https://github.com/TheITchef/IHPC) · [LinkedIn](https://www.linkedin.com/in/ioannis-mintzivyris-a1b77873/)*
