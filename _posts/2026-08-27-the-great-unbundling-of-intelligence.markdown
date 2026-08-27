---
layout: post
title:  "The Great Unbundling of Intelligence"
date:   2026-08-27 12:00:00 -0400
category: technology
permalink: /posts/2026-08-27-the-great-unbundling-of-intelligence
excerpt: Why specialized agents will beat general-purpose ones, and what actually gets unbundled.
---

*Why specialized agents will beat general-purpose ones, and what actually gets unbundled*

Earlier this month, Harvey released Tenet, its first in-house model, post-trained end-to-end for legal reasoning. The details matter more than the headline. Harvey did not start from scratch: it took Kimi K3, an open-weight base model, and post-trained it with asynchronous reinforcement learning on synthetic data, public legal data, and human expert data. The result beats the frontier general-purpose models it was built to replace inside Harvey's own product on legal benchmarks, at a fraction of the cost. Harvey also plans to let law firms post-train further on their own work, so two firms will end up with different models. More on why that matters below.

Harvey is not the only data point. Days earlier, Wispr Flow announced Canto, its first proprietary speech model, trained on the noisy, accented audio people actually dictate in rather than clean-room recordings. In the hardest conditions, word error rate drops from over 30% to between 5 and 10%. Same pattern, different domain.

I think this is a really important shift in AI, and it has very little to do with AGI.

## Defining the argument

I classify the debate about AI progress into two buckets:

1. The generalist bet: one model, trained on everything, gets good enough at everything that specialization stops mattering.
2. The specialist bet: intelligence fragments into many purpose-built systems, each one excellent at a narrow slice of work.

The generalist bet gets almost all of the attention. The specialist bet is quietly winning most of the real deployments.

The reason is not mysterious. Work is not a reasoning problem in a vacuum. Work is reasoning applied to a specific context, under specific constraints, evaluated against a specific bar. A model that knows everything about the world still knows nothing about how your firm drafts a purchase agreement, which clauses your counterparties push back on, or what "done" looks like for your team. That context is where the value is, and it does not live in the pretraining data of any frontier model.

This pattern is not unique to models. Even among people, the generalists are clustered specializations: the person who is great at product and engineering, or design and engineering, is still specialized in the scheme of things. Nobody hires one person to do every job at the company, because nobody is actually good at everything. Even our generalists are specialists. I have strong conviction that models work the same way: a model focused on a dedicated set of tasks will outperform a general one on those tasks, and I do not think that changes as the frontier moves.

## Why specialization wins

From an engineering perspective, the case for specialized agents comes down to four compounding advantages.

First, focus. Every tool you hand an agent and every line you add to its prompt is another thing that can go wrong. A general-purpose agent needs a bloated prompt and a wide tool surface, and all of that context competes for the model's attention on every call. A specialized agent gets the opposite: a short prompt, a small set of tools, one well-defined task. That constraint is the point. Even an internal agent that just triages support tickets is targeted enough to do a fantastic job, precisely because it is not trying to do anything else.

Second, evaluation. A specialized system can be measured against a narrow, well-defined bar, which means you can build real evals and iterate against them. "Is this a good contract review for an M&A diligence process" is a question you can answer. "Is this a good response" is not. Harvey built its own legal agent benchmark for exactly this reason. Once you can measure a narrow task, you can optimize it, and a specialized system will pull away from a generalist that is optimizing for everything and therefore nothing in particular.

Third, feedback loops. Specialization turns usage into training signal. Every matter a legal agent works through, every chart a medical scribe produces, every incident a support agent resolves is a structured example of the work with an outcome attached. Harvey's post-training run used human expert data from actual legal workflows. A general model provider cannot replicate that loop for your domain, because they do not see your work. Owning the loop matters beyond today: the data you capture now is your reinforcement-learning readiness. Teams that captured outcomes from day one start post-training with an asset; everyone else starts with a schema migration.

Fourth, cost and control. An open-weight model post-trained for one job is cheaper to run than a frontier model doing everything, and it is yours. When your model is a rented API call, your margins and roadmap are downstream of a vendor you do not control. Tenet is Harvey unwinding exactly that dependency.

## The great unbundling

The first era of software unbundled the suite: every department got its own SaaS tool. I think the AI era unbundles something deeper: the model itself.

For the last few years, intelligence has been a bundle: one API, one model, one price, for legal work and poetry alike. What Harvey's release signals is that the bundle is breaking. The unit of value is shifting from general intelligence to specialized intelligence: a base model, post-trained on a domain, wrapped in a workflow, measured and improved against domain-specific evals.

If that is right, the stack fragments in a predictable way. Foundation model labs keep pushing the general frontier, which remains genuinely hard and valuable. But the layer where money is made, where defensibility lives, moves down into the verticals: whoever owns the proprietary data, the evals, the workflow, and the customer relationship in each domain. Two law firms on Harvey end up with different models. Two health companies will end up with different models. Intelligence starts to look less like a utility you rent and more like an asset you build.

This is also why I do not think AGI, whenever it arrives, reverses the trend. Even a perfectly general intelligence still has to be pointed at a specific context, constrained by specific rules, and evaluated against a specific bar. The firms that win will not be the ones with access to the smartest model. They will be the ones that built the tightest loop between their work and their model.

## Fine, but never got better

At Nori, we started by running support tickets through general-purpose coding agents, Codex and Claude Code. It was fine. That is exactly the problem: it was fine on day one, and it was the same kind of fine months later. The session was never specialized for the task, so it carried context bloat it did not need, and it never got better. Ticket five hundred looked exactly like ticket one.

So we built a specialized support agent in-house. It triages automatically on webhooks, lives natively in Slack, debugs tickets the moment they come in, and even auto-responds to users. Every piece of its context serves one job: managing our support queue. And because it only ever learns one job, every ticket makes it better at the next one. Fine, but never got better is what a general model gives you. Specialization is what turns fine into compounding.

One more thing we are exploring at Nori: the specialized agent should not be a wall. There is real value in letting it defer to a frontier model, or vice versa - the narrow model handles the 90% it knows cold and escalates the weird 10%. Specialization with an escape hatch, not a cul-de-sac.

My checklist, as an engineer building with AI:

1. Start with what you are optimizing for. Pick a task narrow enough that you can define "done" precisely.
2. Build the eval before you build the agent. If you cannot measure the task, you cannot own it.
3. Own your feedback loop. Structure your product so that usage produces training signal you can act on.
4. Treat the base model as a dependency, not a moat. Rent the general frontier; build the specialization on top of it.

The generalist bet says intelligence converges into one system that does everything. Everything I have seen building products says the opposite: intelligence, like labor, gets more valuable as it subdivides. The great unbundling is not coming. It already started, in law first, and the firms with the best loops will compound fastest from here.

I am curious where this holds and where it breaks for other people: where has a specialized agent won in your own work, and where is the generalist still the right call? Drop it in the comments.

Thanks for reading🙂 If you have any questions, comments, or concerns, feel free to drop them in the comments or e-mail me at danielmurph8@gmail.com.
