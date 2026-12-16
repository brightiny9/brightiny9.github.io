---
layout: post
title: "Does OpenAI allow you to train a model on its output?"
lang: en
ref: does-openai-allow-training-on-its-output
date: 2026-12-16
permalink: /en/does-openai-allow-training-on-its-output/
---

Not for models that compete with OpenAI. Several OpenAI documents say so in different words, and a narrow "Permitted Exception" exists in the business agreement. The ChatGPT terms say you own the Output you get. This is information, not legal advice. All documents were opened on 2026-12-16.

## The short answer, by document

| Document | What it says | Source |
|---|---|---|
| Terms of Use (ChatGPT and other consumer services, effective 2026-01-01) | You cannot "use Output to develop models that compete with OpenAI." You cannot "automatically or programmatically extract data or Output" | [Terms of Use](https://openai.com/policies/terms-of-use/) |
| Terms of Use for the EEA, Switzerland and the UK (updated 2026-01-16) | Same two lines: "Using Output to develop models that compete with OpenAI" and "Automatically or programmatically extracting data or Output" | [EU Terms of Use](https://openai.com/policies/eu-terms-of-use/) |
| Services Agreement (business and API, effective 2026-01-01), section 3.3 | You may not use Output to "develop artificial intelligence models that compete with OpenAI's products and services," "except for a Permitted Exception" | [Services Agreement](https://openai.com/policies/services-agreement/) |
| Usage Policies (effective 2026-11-20), "Training and developing models" | "You must not use OpenAI models or their outputs to generate, prepare, select, or supply training material or signals for models that are intended as alternatives to or substitutes for OpenAI models or services." It does not apply to uses expressly permitted by your agreement with OpenAI, including a Permitted Exception | [Usage Policies](https://openai.com/policies/usage-policies/) |
| Ownership of Output (consumer terms) | You own the Output: "you (a) retain your ownership rights in Input and (b) own the Output," as between you and OpenAI and to the extent permitted by applicable law | Terms of Use, "Ownership of content" |

## Which consumer terms apply

The main Terms of Use page points people who live in the EEA, Switzerland or the UK to a separate European version. That version opens with "These Terms of Use apply if you reside in the European Economic Area (EEA), Switzerland, or UK." We opened both. The two lines about competing models and automatic extraction are in both. The Services Agreement and Usage Policies are separate documents again, and which one applies to you depends on how you use OpenAI.

## Why people ask

On 2026-12-16 we typed "does openai allow" into Google's autocomplete. It suggested "does openai allow distillation." Distillation means training a smaller model on the answers of a bigger one. It is a common way to make a cheaper model, so the question is easy to understand.

The word "distillation" does not appear in the Terms of Use, the EU Terms of Use, the Services Agreement, the Service Terms or the Usage Policies (we looked for it in these documents on 2026-12-16). OpenAI has written about the topic in a [separate article](https://openai.com/index/combatting-adversarial-distillation/), but the rule in the documents is worded as "competing" or "alternatives to or substitutes for" OpenAI models.

## What the Usage Policies rule covers

The Usage Policies sentence is wider than "use Output to develop." It names "generate, prepare, select, or supply training material or signals." The section also lists activities in its own words, including:

- "Creating or preparing training data, training tasks, rubrics, or reinforcement-learning environments."
- "Providing feedback used in training, including labels, scores, rankings, preferences, rewards, or corrections."
- "Selecting, filtering, or validating training data, tasks, or trajectories."

Our reading is that writing a training file yourself is not the only thing in scope. Scoring or filtering examples with OpenAI models, for a model meant to substitute for OpenAI's, is named too. That is our reading of the words, not a ruling.

The same section also names permitted uses, "research, software development, model evaluation and benchmarking, and product development, within these boundaries."

Ownership and the ban sit side by side. Owning the text of an answer is not the same as being allowed to use it for any purpose.

## The Permitted Exception

Section 3.3 of the Services Agreement allows a "Permitted Exception." It is defined in the agreement as two kinds of use:

| Part | What it allows | Condition in the text |
|---|---|---|
| (a) | Develop AI models "primarily intended to categorize, classify, or organize data (e.g., embeddings or classifiers)" | The models must not be "distributed or made commercially available to third parties" |
| (b) | "Fine tune or customize models provided as part of OpenAI's fine-tuning or other Services set forth on the Pricing Page" | No distribution condition in that sentence. The scope is models provided through OpenAI's Services on its Pricing Page |

Read the exact definition in the [Services Agreement](https://openai.com/policies/services-agreement/) before relying on it.

## What "compete" leaves open (our reading)

We did not find a definition of "compete" in the Terms of Use or the Services Agreement. That leaves questions only OpenAI or a court can settle:

1. Is a small model you use only inside your own app "competing"?
2. Is a model you sell access to "competing"?

We do not guess either way. If a model you train on Output could be sold as an alternative to an OpenAI product, ask a lawyer before you build it.

## What we could not check

- Which document applies to you depends on your account type and region. We read the consumer Terms of Use, its EEA, Switzerland and UK version, the Services Agreement and the Usage Policies. We did not read any other regional or product-specific terms.
- We did not read any contract you may have signed with OpenAI.
- We did not test anything with the API.
- Terms change. The pages we opened showed 2026-01-01, 2026-01-16 and 2026-11-20 as effective or updated dates, and the Service Terms page showed an update on 2026-12-14.

For another data-collection question, see our [guide to lawful web data collection](https://brightiny9.github.io/en/lawful-web-data-collection-2026/).

## FAQ

**Can I use ChatGPT answers in my product?**
Under the consumer terms you own the Output. The listed limits are on using it to develop competing models and on automatic extraction. Other rules may apply to your use.

**Does the Permitted Exception let me fine-tune OpenAI's models?**
Part (b) names fine-tuning or customizing models provided through OpenAI's fine-tuning or other Services on its Pricing Page, using Output. It is not about fine-tuning on your own data, which is a different question we did not cover.

**Is distillation banned?**
None of the documents we searched uses that word. The wording covers models that compete with, or are alternatives or substitutes for, OpenAI's.

## Information, not legal advice. Checked 2026-12-16.

Sources, all opened 2026-12-16:

- [OpenAI Terms of Use](https://openai.com/policies/terms-of-use/) (effective 2026-01-01)
- [OpenAI Terms of Use for the EEA, Switzerland and the UK](https://openai.com/policies/eu-terms-of-use/) (updated 2026-01-16)
- [OpenAI on adversarial distillation](https://openai.com/index/combatting-adversarial-distillation/) (not a policy; named for context only)
- [OpenAI Services Agreement](https://openai.com/policies/services-agreement/) (effective 2026-01-01)
- [OpenAI Usage Policies](https://openai.com/policies/usage-policies/) (effective 2026-11-20)
- [OpenAI Service Terms](https://openai.com/policies/service-terms/)
- Search evidence: Google autocomplete for "does openai allow" returned "does openai allow distillation" (2026-12-16).
