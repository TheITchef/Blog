---
title: "Come and Check"
date: 2026-12-18
draft: false
tags: ["homelab", "governance", "documentation", "transparency"]
summary: "There is now a table on the front page of my project. It says Phase 1 is forty per cent done. Please go and look at it, and tell me what I have got wrong."
---

![A project status table: Phase 0 at 100 per cent, Phase 1 at 40 per cent, and five conditions of which two are ticked](status-table.png)

There is now a table on the front page of my project. It says Phase 1 is forty per cent done.

Before that, the same page said "Phase 1 — next" for five months. "Next" was true in September. It was true in October. It would have been true in 2031. A word that can never be wrong is not a status.

Forty per cent can be wrong. It can also go down.

## How the number works

Each phase has a short list of things that must be true before it can close. Written before the work starts. Not changed afterwards — the version you write afterwards is called an excuse.

Phase 1 has five. Two are done.

The network is built. Every device configuration is now in the repository.

Three are not done: a fix that has been waiting since September, a test run to prove the thing works, and design documents that describe a lab which does not exist.

## The other new things

Every line of the lab inventory now has a date and a note saying how I know it. Where I do not know, it says "unknown", and why. There are more of those than I expected.

The findings have numbers now. Nineteen of them. None are fixed. Having numbers feels like progress and is not.

The real configurations of all three network devices are published, with the sensitive parts removed. That was quick, because there were no passwords to remove. None of the three devices asks for one.

## Come and check

The repository is [public](https://github.com/TheITchef/IHPC). The table is on the front page, with a date next to it.

Next Friday the fix either lands and the number goes to sixty, or it does not and the table still says forty.

I am not pretending this is a clean project. Please go and look, and tell me what I have got wrong. Somebody reading this knows more about Cisco than I do, and I would rather hear it from them now than find out later.

## What the survey found

Three hours reading configurations off devices, one cable at a time.

Two configuration changes from late September that nobody recorded. Me. I am nobody.

A cable in port 40 of the core switch with a network adapter on the far end. A test cable, from an evening I do not remember. The port is switched off, so it leads nowhere. Lucky, not clever.

The records said the lab has a UPS — a battery that keeps things running through a power cut. It does not have one.

The switch my own documents call "unmanaged" is managed.

The clocks are all wrong. One is twenty minutes fast. One is eighteen minutes slow. One thinks it is 1993.

## Less process, for once

During the survey I pushed the rack back against the wall. No power, nothing unplugged. Furniture.

The process said that needed a full written change record. I said no.

A change alters a connection or a configuration. Moving furniture does not. That is a written rule now, and it is the first time I have made the procedure smaller instead of bigger. I am told this is called growth.

I also broke the plan twice in one day, which is about average. The servers switched themselves on and I left them running instead of shutting them down. Then I turned them off the wrong way.

Both written down. Neither reverted.

## Next week

The fix. Three months late, one line long.

---

*I'm Ioannis — an IT operations, systems, and networking engineer based near Stockholm. The Itchef Hybrid Project (IHPC) is a real hybrid infrastructure lab, built and documented in public. Repo: [github.com/TheITchef/IHPC](https://github.com/TheITchef/IHPC) · [LinkedIn](https://www.linkedin.com/in/ioannis-mintzivyris-a1b77873/)*
