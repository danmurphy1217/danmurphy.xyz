---
layout: post
title:  "What an AI Coach Should Remember and What It Should Look Up"
date:   2026-12-21 10:00:00 -0500
category: technology
permalink: /posts/2026-12-21-what-an-ai-coach-should-remember
excerpt: Keep what's current handy, and leave a way back to the conversation for the questions you didn't see coming.
---

I’ve bonked on long runs before, so I started testing a simple rule: fuel every 45 minutes, on the dot. If I check in with a coach a month later, I want them to remember more than the interval. Why did I try it? How did the last attempt go? An AI coach might remember what I eat and still lose the thread of the experiment.

As the chat history grows, that doesn’t mean every reply needs more context. The hard part is knowing what to keep ready and what to look up once you know the question.

## What changed my mind

While building [Effortline](https://github.com/danmurphy1217/effortline), a local-first AI endurance coach, I started with Mem0 because memory seemed important enough to outsource. After a few weeks we built our own version—I’d underestimated how straightforward it would be to build something we could tune ourselves. Then an early eval convinced me that write-time extraction itself was the wrong foundation.

Our in-house version had two jobs. An extraction pass pulled out facts that might matter later. A consolidation pass removed duplicates, reconciled contradictions, and left out records that already lived somewhere else. A workout log belongs in the workouts table; a change to someone’s training routine might belong in memory.

In an early test, a synthetic athlete gave their race date (October 11) and a 3:30 target in a second conversation. The extractor saved neither. A consolidation pass that only sees the extracted notes can clean up duplicates, but it has no way to recover details that were dropped on the way in. That’s a failure of our own extractor ([measured in Effortline](https://github.com/danmurphy1217/effortline/blob/51c22de/docs/engineering/athlete-memory-experiment-results.md#L45-L59)), not a benchmark of Mem0—but it pointed to a deeper flaw in trying to predict at write time which details will matter later.

[Hatchery’s piece on agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) gave me a different way to think about it: instead of deciding at the end of a conversation what to keep, give the agent a way to go back once it knows the question.

## Three layers

Effortline already kept the full transcript. What changed was that the answering model could look up older turns instead of relying on a rolling summary and recent messages. I think about the design in three layers:

1. **Event log:** Keep the original turns and when they happened. A later change doesn’t erase what someone said before.
2. **Search:** When an athlete asks why they stopped swimming on Mondays, look up the dated exchange about water polo taking over the lanes.
3. **Current view:** Keep a small, source-linked cache for things the coach needs often. If the athlete asks when they swim now, the coach can answer Thursday without digging through old conversations, as long as that view is up to date.

## What changed in the eval

On a fresh set of 15 synthetic cases, [old Effortline passed 8 and the new design passed 14](https://github.com/danmurphy1217/effortline/blob/51c22de/docs/engineering/athlete-memory-experiment-results.md#L195-L215). Both used the same local 4B model. Historical recall went from 0/4 to 4/4 and current-state answers went from 1/4 to 3/4, while routine answers (3/3), abstentions (2/2), and matched privacy checks (2/2) held steady. That compares the full designs; it doesn’t tell us how much of the gain came from any one layer.

## When the agent had the right fact and still got it wrong

The one miss is the part I find most interesting. The cache correctly said strength training had moved to Wednesday. The agent still searched with a limit of one hit, BM25 ranked the shorter, older Tuesday message above the newer correction, and the model answered Tuesday. It had the right fact available and used the wrong one anyway.

We removed the model’s ability to cap search to a single hit, showed the returned hits newest first, and told the model how to weigh dates. [The rerun passed 15/15](https://github.com/danmurphy1217/effortline/blob/51c22de/docs/engineering/athlete-memory-experiment-results.md#L230-L242), though we fixed the system with that case in hand—so that’s a regression check, not a second fresh holdout. On that rerun, median response time went from 7.07 to 7.37 seconds and the new design used about 40% more tokens during replies. These are synthetic cases with one run per case on one local model, not evidence of better coaching in production.

---

A month from now, I want my coach to know whether I’m still fueling every 45 minutes. But if I ask why I started or how the first try went, it should be able to find what I actually said, even if neither detail made it into a summary. That’s how I think about agent memory now: keep what’s current handy, and leave a way back to the conversation for the questions you didn’t see coming.
