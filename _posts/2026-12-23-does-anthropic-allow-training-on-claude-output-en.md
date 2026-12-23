---
layout: post
title: "Does Anthropic allow you to train a model on Claude's output?"
lang: en
ref: does-anthropic-allow-training-on-claude-output
date: 2026-12-23
permalink: /en/does-anthropic-allow-training-on-claude-output/
---

Not for models that compete with Anthropic, and the wording is wider than that. The help article says you can train narrow, non-competing tools such as classifiers, but it opens with "We prohibit customers from using our services to train or develop AI models without our written permission." The Usage Policy, in the Korean page we opened, also asks for Anthropic's prior approval. You own the Outputs. This is information, not legal advice. Documents were opened on 2026-12-23.

## The short answer, by document

| Document | What it says | Source |
|---|---|---|
| Commercial Terms of Service (effective 2025-06-17), section D.4 | The customer "may not and must not attempt to (a) access the Services to build a competing product or service, including to train competing AI models or resell the Services except as expressly approved by Anthropic" | [Commercial Terms](https://www.anthropic.com/legal/commercial-terms) |
| Commercial Terms, ownership | "Customer (a) retains all rights to its Inputs, and (b) owns its Outputs," as between the parties and to the extent permitted by law | [Commercial Terms](https://www.anthropic.com/legal/commercial-terms) |
| Consumer Terms (effective 2025-10-08), section 3 | Lists developing a product or service that competes with Anthropic's, including developing or training AI or machine-learning models, as a prohibited use. The page opened in Korean for us, so this is our reading of a translation, not a quote | [Consumer Terms](https://www.anthropic.com/legal/consumer-terms) |
| Usage Policy (page shows effective 2026-12-08) | Names using outputs to train an AI model, for example model scraping or model distillation, without Anthropic's prior approval. Again opened in Korean, so we paraphrase | [Usage Policy](https://www.anthropic.com/legal/aup) |
| Help article "Can I use my Outputs to train an AI model?" (dated 2026-03-16) | "We prohibit customers from using our services to train or develop AI models without our written permission." Training models that don't compete is allowed | [Help article](https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model) |

## What the help article allows and bans

The help article is the plainest of the four documents. It gives a reason: Anthropic says that when Outputs train new models without oversight, safety controls may be lost, and that training competing models uses its infrastructure to build direct competitors. It says you can use Outputs to train models that don't compete with Anthropic's own, and gives six examples:

- Sentiment analysis tools
- Content categorization systems
- Summarization tools
- Information extraction tools
- Semantic search tools
- Anomaly detection tools

Its list of prohibited uses is: "General purpose chatbots," "Models designed for open-ended text generation," using Outputs as training targets for models, and reverse engineering training methods. Section D.4 of the Commercial Terms also bars supporting a third party's attempt at the restricted conduct.

Our reading: the allowed list is about narrow tools, and the banned list is about general text generators. A small classifier fits the first list. A model that writes open-ended text fits the second. Where your idea sits between them is not answered in the pages we opened.

## A gap between two documents

The help article says "We prohibit customers from using our services to train or develop AI models without our written permission," then allows non-competing models. Section D.4 of the Commercial Terms bans training "competing AI models" except as approved. The two are worded differently, and we did not find a page that says which wording wins. If your plan sits near the line, that is a question for Anthropic or a lawyer.

## Why people ask

Distillation means training a smaller model on the answers of a bigger one, so the question comes up for anyone who wants a cheaper model. A web search on 2026-12-23 returned Anthropic's own [help article](https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model) with this question as its title, a [Hacker News thread](https://hn.svelte.dev/item/49283563) (a mirror, opened 2026-12-23, 93 points), and coverage of Anthropic's [post on detecting and preventing distillation attacks](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) (2026-02-23). Anthropic's post is about enforcement, not a rule; it is named for context only. We could not check Google autocomplete for this question.

## What to check before you build

Check which kind of account you use: claude.ai, a Team or Enterprise plan, or the API. Then check whether you need written permission. We did not find a published procedure for asking Anthropic for it, so we cannot say how it works.

## Owning the Output is not the same as free use

Both the Commercial Terms and the help article say you own the Outputs. In the Commercial Terms, the assignment of Outputs to the customer is written as subject to the customer's compliance with the terms. The same help article then limits training uses. Owning the text of an answer is not the same as being allowed to use it for any purpose. OpenAI's documents follow the same shape: [our OpenAI answer](https://brightiny9.github.io/en/does-openai-allow-training-on-its-output/) covers it.

## What we could not check

- The Consumer Terms and Usage Policy opened in Korean. We did not find an English quote we could verify, so we do not quote them.
- Which document applies to you depends on whether you use Claude through an app, the API, or a cloud provider. We read the Commercial Terms, Consumer Terms, Usage Policy and one help article.
- We did not read any contract you signed with Anthropic.
- We did not test anything with the API.
- Terms change. Pages showed 2025-06-17, 2025-10-08, 2026-03-16 and 2026-12-08 as effective or updated dates.

For another data-collection question, see our [guide to lawful web data collection](https://brightiny9.github.io/en/lawful-web-data-collection-2026/).

## FAQ

**Can I use Claude's answers in my product?**
The Commercial Terms and the help article say you own Outputs. The help article adds that Outputs can be integrated into your applications to power features and content. Training use is the part with limits.

**Can I train a classifier on Claude's output?**
The help article lists classifiers and similar narrow tools among examples you can build, if they don't compete with Anthropic's models.

**Is distillation banned?**
The Usage Policy, in our reading of the Korean page, names it as needing Anthropic's prior approval. The Commercial Terms ban training competing models.

## Information, not legal advice. Checked 2026-12-23.

Sources, all opened 2026-12-23:

- [Anthropic Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) (effective 2025-06-17)
- [Anthropic Consumer Terms](https://www.anthropic.com/legal/consumer-terms) (effective 2025-10-08, opened in Korean)
- [Anthropic Usage Policy](https://www.anthropic.com/legal/aup) (effective 2026-12-08, opened in Korean)
- [Can I use my Outputs to train an AI model?](https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model) (2026-03-16)
- [Hacker News thread, mirror](https://hn.svelte.dev/item/49283563) (opened 2026-12-23; search evidence only)
- [Anthropic: detecting and preventing distillation attacks](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) (2026-02-23; context only, not a policy)
- Search evidence: web search 2026-12-23 for "does anthropic allow training on claude output distillation terms".
