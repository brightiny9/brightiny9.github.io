---
layout: post
title: "Does Google allow you to train a model on Gemini's output?"
lang: en
ref: does-google-allow-training-on-gemini-output
date: 2026-12-27
permalink: /en/does-google-allow-training-on-gemini-output/
---

Not a model that competes with Gemini. The Gemini API terms say "You may not use the Services to develop models that compete with the Services (e.g., Gemini API or Google AI Studio)" ([Gemini API terms](https://aistudio.google.com/docs/terms)), and the same terms say Google won't claim ownership of the generated content. Training a narrow tool that does not compete is not addressed in the page we opened. This is information, not legal advice. Pages were opened on 2026-12-25.

## The short answer, by document

| Document | What it says | Source |
|---|---|---|
| Gemini API Additional Terms of Service (effective 2026-03-23) | "You may not use the Services to develop models that compete with the Services (e.g., Gemini API or Google AI Studio)." | [Gemini API terms](https://aistudio.google.com/docs/terms) |
| Gemini API terms, ownership | "Google won't claim ownership over that content. You acknowledge that Google may generate the same or similar content for others and that we reserve all rights to do so." | [Gemini API terms](https://aistudio.google.com/docs/terms) |
| Generative AI Additional Terms of Service (last modified 2023-08-09) | "You may not use the Services to develop machine learning models or related technology." The page says these terms no longer apply as of 2024-05-22, except for existing business partner agreements that reference them | [Generative AI terms](https://policies.google.com/terms/generative-ai) |
| Generative AI Prohibited Use Policy (last modified 2024-12-17) | Lists four groups of banned uses. We found nothing in it about training or distillation. The page says an update is coming on 2027-01-05 | [Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy) |

## Two wordings, two widths

The current Gemini API terms ban models that "compete with the Services." The older Generative AI terms ban developing "machine learning models or related technology" with no mention of competition, which is wider. Google's page says the older terms stopped applying on 2024-05-22 for most users. We did not find a page that tells a developer which of the two applies to a given account, so check which terms your product uses.

The ban is also not on the output itself. It is on using the Services to develop competing models. The terms do not, in the passages we read, define "compete" or say whether a small classifier or a fine-tuned open model counts.

## Free tier or paid: a different question

People often mix up two questions. One is whether you may train on Gemini's output. The other is whether Google trains on your prompts. The second depends on the plan. The terms say that for Unpaid Services, "Google uses the content you submit to the Services and any generated responses to provide, improve, and develop Google products and services and machine learning technologies" ([Gemini API terms](https://aistudio.google.com/docs/terms)). For Paid Services, "Google doesn't use your prompts...or responses to improve our products" and processes them under the Data Processing Addendum. If you are in the European Economic Area, Switzerland, or the United Kingdom, the terms say the Paid Services data terms "apply to all Services, including Google AI Studio and unpaid quota in the Gemini API, even though they are offered free of charge" ([Gemini API terms](https://aistudio.google.com/docs/terms)). This changes what Google does with your data. It does not change the ban on competing models.

## Grounded results have their own rule

If you use Grounding with Google Search, the terms add a separate limit. You cannot "cache, frame, syndicate, resell, analyze, train on, or otherwise learn from Grounded Results or Search Suggestions" ([Gemini API terms](https://aistudio.google.com/docs/terms)). The page lets you copy and store the text of Grounded Results for up to two years, and only for three listed purposes: to evaluate and optimize the display, to keep the end user's chat history, and to resubmit the text temporarily in a later prompt ([Gemini API terms](https://aistudio.google.com/docs/terms)). The same terms page has a similar rule for Grounding with Google Maps, which says you may not "train on any Google Maps Data" ([Gemini API terms](https://aistudio.google.com/docs/terms)). So in the terms we read, the grounded parts of an answer are where training is named directly.

## Owning the answer is not the same as free use

Google says it won't claim ownership of generated content, and also that it may generate the same or similar content for others. So you are not given exclusive rights. The ban on competing models is a use limit on top of that. OpenAI and Anthropic documents have the same shape: you may own the Output, but training use has limits. See [our OpenAI answer](https://brightiny9.github.io/en/does-openai-allow-training-on-its-output/) and [our Anthropic answer](https://brightiny9.github.io/en/does-anthropic-allow-training-on-claude-output/). The wording differs in each: Anthropic's help article lists narrow tools you may build, while the Gemini terms we read give no list.

## Why people ask

Distillation means training a smaller model on the answers of a bigger one, so the question comes up for anyone who wants a cheaper model. A web search on 2026-12-25 returned Google's own [Gemini API terms](https://ai.google.dev/gemini-api/terms) (which redirect to the AI Studio page above), an [archived 2025-10-07 version of the terms](https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25), a [terms.law page on Gemini output rights](https://www.terms.law/ai-output-rights/gemini/), and a [link-blog post from 2024-10-17](https://simonwillison.net/2024/Oct/17/gemini-terms-of-service). We only read the titles in the search results for the last three, so we do not rely on them for any claim. We could not check Google autocomplete for this question.

## What to check before you build

- Which terms your account uses: the Gemini API, AI Studio, or a Google Cloud product. We read only the Gemini API terms and two Google generative AI pages.
- Whether your model competes with Gemini. Our reading (an opinion, not a finding): a general text generator would likely be read as competing, while for a narrow classifier the terms alone cannot answer it. If it is a narrow tool, the page does not say.
- Whether you use Grounding with Google Search or Google Maps, since each has its own rule.
- The date: the Gemini API terms we read were effective 2026-03-23.

## What we could not check

- Google Cloud and Vertex AI terms. They are separate documents and we did not open them.
- Google's main Terms of Service, which the Generative AI page says now cover AI topics.
- Any contract you signed with Google.
- The meaning of "compete." The pages we read do not define it.
- We did not test anything with the API.
- Terms change. The pages showed 2023-08-09, 2024-12-17 and 2026-03-23 as modified or effective dates, and a Prohibited Use Policy update is listed for 2027-01-05.

For another data-collection question, see our [guide to lawful web data collection](https://brightiny9.github.io/en/lawful-web-data-collection-2026/).

## FAQ

**Can I use Gemini's answers in my product?**
The terms we read say Google won't claim ownership of generated content. They do not, in the passages we read, ban showing answers to your users. The ban is on developing competing models.

**Can I train a small classifier on Gemini's output?**
The page we read does not say. It bans models that compete with Gemini and does not list allowed examples.

**Does Google train on my prompts?**
On Unpaid Services, the terms say Google uses submitted content and generated responses to improve its products. On Paid Services, they say it does not use prompts or responses to improve its products.

## Information, not legal advice. Checked 2026-12-25.

Sources opened 2026-12-25:

- [Gemini API Additional Terms of Service](https://aistudio.google.com/docs/terms) (effective 2026-03-23; ai.google.dev/gemini-api/terms redirects here)
- [Generative AI Additional Terms of Service](https://policies.google.com/terms/generative-ai) (last modified 2023-08-09)
- [Generative AI Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy) (last modified 2024-12-17)

Seen in search results, not opened by the reviewer:

- [Archived Gemini API terms, 2025-10-07 version](https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25) (search result only, not read)
- [terms.law on Gemini output rights](https://www.terms.law/ai-output-rights/gemini/) (search result only, not read)
- [Link-blog post, 2024-10-17](https://simonwillison.net/2024/Oct/17/gemini-terms-of-service) (search result only, not read)
- Search evidence: web search 2026-12-25 for "can I use Gemini output to train my own model terms of service".
