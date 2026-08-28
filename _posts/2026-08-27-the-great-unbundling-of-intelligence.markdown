---
layout: post
title:  "The Great Unbundling of Intelligence"
date:   2026-08-27 12:00:00 -0400
category: technology
permalink: /posts/2026-08-27-the-great-unbundling-of-intelligence
excerpt: General AI agents helped us on day one. The problem was that they were no better by ticket five hundred.
---

*Why I think specialized agents will beat general-purpose ones, and what actually gets unbundled*

At Nori, we first tried to automate support by running tickets through general-purpose coding agents such as Codex and Claude Code. The results were fine.

That was the problem. They were fine on the first day and still fine months later. The agents could inspect a ticket and often find something useful, but they did not become better support agents. They carried context and tools meant for many kinds of engineering work. They treated ticket five hundred much like ticket one.

So we built a support agent for that one job. It starts work when a webhook arrives, debugs the issue, reports in Slack, and can respond to the user. It knows our support queue and the parts of our product that matter to that queue. Every ticket gives us another example we can review and use to improve the next result.

The general agents gave us a useful starting point. The specialized agent gave us a system that could improve.

That experience changed how I think about AI products. The biggest model will often be the best place to begin. I am less convinced that it will be the best system to keep using once the work is understood.

## This is happening elsewhere

Two recent product launches made me think our support experience was part of a larger change.

Harvey released Tenet, a model post-trained for legal reasoning. Harvey did not train it from scratch. It started with Kimi K3, an open-weight model, then trained it with synthetic examples, public legal material, and work from legal experts. On Harvey's legal benchmarks, Tenet beats the general-purpose models it replaces inside the product while costing less to run.

Harvey also plans to let each law firm train the model further on its own work. If that works, two firms using the same product will end up with models that behave differently. Each model will reflect how its firm writes, reviews, and makes decisions.

Around the same time, Wispr Flow announced Canto, a speech model trained for real-world dictation. It focused on the noisy rooms, accents, and interruptions that clean recordings leave out. Wispr says that in the hardest conditions, its word error rate falls from more than 30% to between 5% and 10%.

Legal reasoning and speech recognition are very different problems. The approach is similar: start with what general models can do, then teach a focused system about the work people actually need it to perform.

## The work is more specific than the model

A general model can know an extraordinary amount about contracts. It still does not know how a specific firm drafts a purchase agreement, which clauses its clients care about, or what its partners consider finished work.

This is true outside law. A support team has its own definition of a good response. A medical practice has its own standards for a useful chart. An engineering team has opinions about when to repair a system and when to replace it. Much of this knowledge never appears in public training data. It lives in past decisions, corrections, and conversations between people who do the work.

A focused agent has practical advantages too. It needs fewer tools and less context. There are fewer ways for it to wander into the wrong part of a system. You can also evaluate it against a real standard. “Did this agent find the cause of the ticket and propose the correct response?” is a question we can answer. “Was this generally helpful?” is much harder to improve against.

Once the standard is clear, normal use becomes useful feedback. You can save the result, the correction, and the final outcome. Over time, those records become something the general model provider cannot build for you because it does not see your work.

## What gets unbundled

SaaS split large software suites into separate tools for sales, finance, support, and every other department. I think AI will do something similar to the models inside those tools.

For the last few years, companies have bought intelligence in one bundle: one model and one API for many unrelated tasks. I expect more products to separate that bundle. They will use a strong base model, teach it about one kind of work, place it inside a workflow, and measure it against the people who already do that work well.

Foundation model companies will continue to push the general frontier, and that work remains important. But access to a frontier model will not make one legal product different from another. The difference will come from the legal work each company can learn from, the standards it can measure, and the workflow it builds around the model.

In that sense, the model itself may become less important than what a company can teach it about its work.

## Where the argument breaks

A specialized agent can become a dead end. It can do familiar work very well and then fail when a ticket crosses a boundary nobody expected. A narrow model may also be a poor investment when the task changes often or when there are too few examples to learn from.

That is why our support agent should not be a wall. The narrow system can handle the work it knows and pass unusual cases to a frontier model or a person. The general model remains valuable because it can reason across boundaries. The specialized agent is valuable because it understands the repeated work inside them.

I do not know how far this goes. A future general model may need much less help to learn a company's context. Better long-context systems may remove some of the advantage of smaller prompts. Some work may never repeat enough to justify a dedicated agent.

But I have become convinced of one thing: “general-purpose” describes the starting model, not the finished product.

The useful question is not whether a general model can perform a task. It often can. The question is whether your system will be better after it has performed that task five hundred times.

Thanks for reading🙂 If you have thoughts about where this argument holds or breaks, e-mail me at danielmurph8@gmail.com.
