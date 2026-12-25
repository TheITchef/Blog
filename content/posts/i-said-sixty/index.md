---
title: "I Said Sixty"
date: 2026-12-25
draft: false
tags: ["homelab", "governance", "networking", "documentation"]
summary: "Last Friday I put a number on the front page and said it would move to sixty per cent or stay at forty. It says a hundred. Phase 1 closed on Christmas Eve, and then I kept going."
---

![Phase 1 at one hundred per cent, with a dashed marker at sixty labelled "I said sixty", and all five conditions ticked](phase1-closed.png)

Last Friday I put a number on the front page of my project and said it would either move to sixty per cent, or sit there saying forty, in public, a week older.

It says a hundred.

Phase 1 closed on Christmas Eve, at four in the morning.

## What actually happened

The fix went first. Monday.

One line. I found it on the eighteenth of September. It went in on the twenty-second of December — three months and four days later — and took about as long as writing this sentence.

Then the rest, in order. A test machine, built to sit on the network and be tested against. A privileged workstation, built as a virtual machine. A change to open the ports the tests needed. Then the tests.

Thirty of them. Twenty-six ran on Tuesday night. The other four needed the internet cable connected, and I ran out of evening.

I went back the same night and ran them. All four passed. So did the other twenty-six.

Then the documents. The design papers had described a lab that did not exist since roughly September. They now describe this one. Some older files carried certificate names that should not have been published, and those are cleaned.

Five of five. Closed.

## A small thing about status lines

When I wrote "26 of 30 tests passed" on the board, somebody read it and assumed four had failed.

Nothing failed. Four had not been run yet.

Those are very different sentences, and my board said neither of them clearly. The whole point of last week's post was that a status should be hard to misread — and in the same week I wrote one that needed a paragraph of explanation.

Noted. The board now says which tests have not been run, instead of implying something about the ones that have.

## And then Christmas Day

Phase 1 was closed. The sensible move was to stop.

Instead, three more changes today. One server reset to a known baseline, which is the first of four. The cabling corrected on another — a mistake found during the survey a week ago, where a management cable sat in the wrong socket and the right socket was empty. And a repair to two machines, one of which was the hardware problem I had listed as open the day before.

Most organisations run a change freeze over Christmas. There is a sound reason for it: if you break something today, nobody is available to help you fix it.

I am the only person available either way, so the risk profile here is unusual.

## Before anyone else checks

I asked people to come and look at the repository last week, so I will say this before somebody else does.

Most of my commits this week still only move cards on a board. The ratio is not far off the one I complained about a fortnight ago.

What is different is that the card movements now travel alongside merged work instead of replacing it. Ten real pieces of work went in since Monday. A fortnight ago the number was zero.

But the measure I used to beat myself with would still look bad if you counted it the same way. It was never a good measure. It was just a true one at the time.

## Closed is not finished

Phase 1 being closed does not mean the lab is tidy.

Yesterday the front page listed two open problems. Tonight it lists one: there is still no break-glass workstation — nothing to get in with if the normal route fails.

The other one is gone because it was fixed, not because I stopped mentioning it. That is the part I want the list to do. It is uncomfortable to publish and it is the only reason it is worth publishing.

And one test, number eighteen, was retired in September because it could not be run as written. So the plan has thirty-one numbers in it and thirty tests. That is the sort of thing that looks like a mistake and is only history.

## A word about the coyote

For twelve weeks I was Wile E. Coyote.

Not the falling. The part before the falling. The blueprints. The careful labelling. The ordering of equipment from a reputable supplier. The diagram with an arrow showing exactly where the anvil goes.

The coyote is not lazy and he is not stupid. His plans are detailed. His documentation is excellent. He has a change procedure.

What he does not have is a test environment.

Every scheme goes straight to production, at full speed, over a canyon, with himself as the only test subject. No dry run. No backout plan. Nobody to approve it.

And the roadrunner, who plans nothing whatsoever, simply runs. Beep beep.

The lesson is not to become the roadrunner. Running with no plan is the other way to reach the bottom of a canyon. It just takes longer and looks more productive on the way down.

The lesson is to be a coyote who tests the rig before standing on it.

I ran thirty tests this week. One of them twice, because the first time it passed without proving anything.

## Why it moved

Not more process. There was no new procedure this week. Nothing was reorganised.

What changed is that the number was in public, with a date beside it, and I had said out loud what it ought to do next.

That turned out to be worth more than twelve weeks of writing rules for myself.

## Coming next week

The other three servers reset to a known baseline, so that Phase 2 can start.

One of the four is done. If the front page says four of four next Friday, I kept it. If it says two, you will be able to see that as well.

---

*I'm Ioannis — an IT operations, systems, and networking engineer based near Stockholm. The Itchef Hybrid Project (IHPC) is a real hybrid infrastructure lab, built and documented in public. Repo: [github.com/TheITchef/IHPC](https://github.com/TheITchef/IHPC) · [LinkedIn](https://www.linkedin.com/in/ioannis-mintzivyris-a1b77873/)*
