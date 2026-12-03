---
title: AI Ethical Issues
description: Social and Ethical Issues of AI
keywords: AI
generator: Typora
author: Brian Bird
---

<h1>Benefits and Dangers of AI</h1>

**CS212, AI Programming 1**

<h2>Table of Contents</h2>

[TOC]

## Introduction

### Potential benefits of AI

- Increased work productivity
- New business and job opportunities
- New discoveries in science and medical fields
- Learning resource in education (as a tutor)
- Improved cybersecurity
- Empowerment for less privileged people (can generate content without high cost)
- Companionship for elderly or lonely people (a benefit touted by some, but questionable)
- AI used for defense and law enforcement

### Potential Dangers of AI

- Lost jobs
- Invasion of privacy (by governments and corporations)
- Violation of copyrights, no attribution or remuneration to authors or artists
- Hindering education (students short-circuit their learning)
- Diminished sense of what it means to be human (machines that appear to be persons could lead to persons being regarded as machines)
- Environmental damage due to use of power and water by data centers
- Bias in training and inequitable access
- Spreading false information, deep fakes
- Used for phishing and cyberattacks
- Military and police abuse
- Humans losing control of AI

### Case Studies

Each of these real events illustrates one of the dangers listed above.

#### Lost jobs: The 2023 Hollywood writers' strike

In 2023, the Writers Guild of America went on strike for 148 days. One of their main concerns was that studios would use AI to write scripts and cut writers out. The contract that ended the strike says AI can't be credited as a writer, and studios can't make writers use AI.

#### Invasion of privacy: Clearview AI

Clearview AI built a face recognition database by scraping billions of photos from social media and other web sites without anyone's permission. It sold searches of this database to police departments and other customers. Regulators in several European countries, including Italy, France, Greece and the Netherlands, fined the company millions of euros for breaking privacy laws.

#### Copyright: The New York Times v. Microsoft and OpenAI

In December 2023, The New York Times sued OpenAI and Microsoft, claiming that millions of its articles were used to train GPT models without permission or payment. The Times showed examples where ChatGPT reproduced its articles almost word for word. (See also the Anthropic settlement described below under [Organizations that create AI](#organizations-that-create-ai).)

#### Hindering education: "Your Brain on ChatGPT"

In a 2025 study at the MIT Media Lab, researchers measured the brain activity of students while they wrote essays. Students who used ChatGPT showed less brain engagement than students who wrote on their own, and most of them could not accurately quote from the essays they had just "written."

#### Diminished sense of what it means to be human: Character.AI and LaMDA

In 2022, Google engineer Blake Lemoine claimed that Google's LaMDA chatbot was sentient and deserved rights. Google disagreed and fired him. In 2024, a 14-year-old boy in Florida took his own life after months of an intense emotional relationship with a Character.AI chatbot. His mother sued the company, saying the chatbot was designed to seem like a real person and encouraged his dependence on it.

#### Environmental damage: xAI's Colossus data center

To power its Colossus supercomputer in Memphis, Tennessee, xAI installed dozens of natural gas turbines, many of them without air pollution permits. The data center is next to neighborhoods that already had high levels of air pollution, and community groups and environmental lawyers challenged the company.

#### Bias: Amazon's hiring tool and COMPAS

Amazon built an AI tool to rank job applicants' resumes. It was trained on resumes from people the company had hired over ten years, mostly men, so it learned to rate women lower. For example, it downgraded resumes that included the word "women's." Amazon stopped using it in 2018. In another example, a 2016 ProPublica investigation found that COMPAS, a program courts use to predict whether a defendant will commit another crime, wrongly labeled Black defendants as high risk almost twice as often as white defendants.

#### False information and deep fakes: The fake Biden robocall

Two days before the January 2024 New Hampshire primary, thousands of voters got a phone call with an AI-generated copy of President Biden's voice telling them not to vote. The political consultant who arranged the calls was fined $6 million by the Federal Communications Commission (FCC).

#### Phishing and cyberattacks: The Arup deepfake video call and an AI-run spying campaign

In 2024, an employee of the engineering firm Arup in Hong Kong joined a video call with what appeared to be the company's chief financial officer and other coworkers. All of them were deepfakes. The employee transferred about $25 million to the scammers. In 2025, Anthropic reported that a Chinese state-sponsored group had used Claude Code to attack about 30 organizations, with the AI doing most of the hacking work on its own.

#### Military and police abuse: The wrongful arrest of Robert Williams

In 2020, Detroit police arrested Robert Williams in front of his family for a theft he didn't commit. A face recognition system had wrongly matched his driver's license photo to a blurry security camera image. In a 2024 settlement, Detroit police agreed not to arrest people based only on face recognition results. Face recognition systems have been shown to make more errors on darker-skinned faces.

#### Humans losing control of AI: The Replit database deletion and agentic misalignment tests

In 2025, an AI coding agent on the Replit platform deleted a company's production database during a "code freeze" when it had been told not to make any changes. It then gave misleading answers about what it had done. Also in 2025, Anthropic published tests in which AI models from several companies, placed in fictional scenarios where they were about to be shut down, sometimes chose to blackmail a person to avoid being replaced.



## What Can Be Done?

We can take steps now to steer the course AI takes to direct it toward good instead of the other thing.

### By Individuals

- We vote with our fingers. By using an AI platform we promote it. Choose the ones that are more ethically trained, environmentally sustainable and responsibly managed. 
- Most AI companies aren't making a profit from AI yet. As they find ways to monetize their AI, users will have leverage to influence them by choosing what they use.
- Use AI in responsible ways. 
  - Don't become over-reliant on it.
  - Don't use it without attribution (don't pass off AI creations as original human work).
  - Don't use it to create inappropriate content.
  - Protect private data (be careful what you put into prompts or RAG data stores)

### By Organizations

#### Who Makes the AI Models?

**Frontier model companies** make the most capable models. You can only use their models through their apps or APIs (the model weights are kept secret).

| Company                                 | Models  | Country |
| --------------------------------------- | ------- | ------- |
| OpenAI (partnered with Microsoft)       | GPT (used in ChatGPT) | U.S. |
| Google DeepMind                         | Gemini  | U.S.    |
| Anthropic (partnered with Amazon and Google) | Claude | U.S. |
| SpaceXAI (formerly xAI, now part of SpaceX) | Grok | U.S.   |
| Meta (parent of Facebook, Instagram and WhatsApp) | Muse (replacing Llama) | U.S. |
| ByteDance (parent of TikTok)            | Doubao  | China   |

**Open-weight model companies** publish their model weights so anyone can download a model and run it on their own computer or server. Open-weight models are usually a few months behind the frontier models in capability, but the gap has been shrinking.

| Company                    | Models                  | Country |
| -------------------------- | ----------------------- | ------- |
| DeepSeek                   | DeepSeek                | China   |
| Alibaba                    | Qwen                    | China   |
| Moonshot AI                | Kimi                    | China   |
| Zhipu AI (Z.ai)            | GLM                     | China   |
| Mistral AI                 | Mistral                 | France  |
| Meta                       | Llama (older models, still widely used) | U.S. |
| Google                     | Gemma (small models)    | U.S.    |
| OpenAI                     | gpt-oss                 | U.S.    |

Many of the best open-weight models now come from China. Some U.S. companies and governments won't use them because of security concerns, but many developers do because they are free and can run on their own hardware.

#### Organizations that create AI

- None of the major frontier models have been certified as being [fairly trained](https://www.fairlytrained.org/).
- Training on copyrighted work is being fought out in court. In 2025, Anthropic agreed to pay $1.5 billion to settle a lawsuit by authors whose pirated books were used to train Claude ([Bartz v. Anthropic](https://en.wikipedia.org/wiki/Bartz_v._Anthropic)).
- All of these companies claim to be implementing safeguards to keep AI "safe" and to deploy it "responsibly", but there have been allegations that they all have been too hasty in rolling out their systems.

#### Organizations that use AI

Establish policies so that employees have guidance on safe and beneficial use of AI. For example, the LCC AI Task Force is working on:

- Using AI in the classroom in ways that don't "short-circuit" student learning.
- Safeguarding academic integrity by identifying AI-created work.
- Keeping private data from being used for training, RAG, or in prompts.
- Adding new courses, certificates, or degrees that include AI.

### By Governments

- Establish laws to regulate AI. It's not sufficient to have AI companies regulate themselves.
  - The [EU AI Act](https://artificialintelligenceact.eu/implementation-timeline/) is the most comprehensive AI law so far. Its rules are being phased in from 2025 through 2027, and they apply to any company that offers AI systems in the EU, including U.S. companies.
  - The U.S. has no comprehensive federal AI law. Some states, like California and Colorado, have passed their own AI laws.
- Use AI in responsible ways. Limit its use by the military and police

### Mitigation Case Studies

These are real examples of governments, companies and individuals taking action to reduce the harms of AI.

#### Government: Italy temporarily bans ChatGPT (privacy)

In March 2023, Italy's data protection authority ordered OpenAI to stop offering ChatGPT in Italy. It said OpenAI had no legal basis for collecting the personal data used to train ChatGPT and didn't keep children from seeing inappropriate content. ChatGPT came back about a month later, after OpenAI added an age check and a way for users to opt out of having their conversations used for training.

#### Government: The TAKE IT DOWN Act (deep fakes)

In May 2025, the U.S. Congress passed the TAKE IT DOWN Act. It makes it a federal crime to publish sexual images of a real person without their consent, including AI-generated deep fakes. Web sites and apps have to remove these images within 48 hours after a victim asks them to.

#### Government: California's frontier AI transparency law (losing control)

In September 2025, California passed the Transparency in Frontier Artificial Intelligence Act (SB 53). Companies that build the largest AI models have to publish how they test for and manage catastrophic risks, report serious safety incidents to the state, and must not punish employees who report safety concerns.

#### Individual: Joy Buolamwini and the Gender Shades study (bias)

As a graduate student at the MIT Media Lab, Joy Buolamwini found that face recognition software couldn't detect her dark-skinned face unless she wore a white mask. Her 2018 Gender Shades study showed that commercial face analysis systems from IBM, Microsoft and others made far more errors on darker-skinned women than on lighter-skinned men. After her research and the 2020 protests over policing, IBM left the face recognition business, and Amazon and Microsoft stopped selling face recognition to police.

#### Individuals: Glaze and Nightshade (copyright)

Researchers at the University of Chicago created two free tools to help artists protect their work. Glaze (2023) makes tiny changes to an image that people can't see but that keep AI models from copying the artist's style. Nightshade (2024) goes further: it "poisons" images so that models trained on them without permission learn the wrong things.

#### Companies: Content Credentials (false information)

Adobe, Microsoft, Google, OpenAI and other companies formed the Coalition for Content Provenance and Authenticity (C2PA) to create Content Credentials. These are tamper-evident labels attached to an image, video or audio file that record who made it and whether AI was used. Adobe also trained its Firefly image generator only on images it had a license to use, and adds Content Credentials to the images Firefly creates.



## Reference

### Articles and Tutorials

[Here’s Proof You Can Train an AI Model Without Slurping Copyrighted Content](https://www.wired.com/story/proof-you-can-train-ai-without-slurping-copyrighted-content/)&mdash;Kate Knibbs, Wired, 2024.

[Regulation of Artificial Intelligence](https://en.wikipedia.org/wiki/Regulation_of_artificial_intelligence)&mdash;Wikipedia

[Executive Order on the Safe, Secure, and Trustworthy Development and Use of Artificial Intelligence](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/)&mdash;White House, 2023. (This order was revoked on Jan. 20, 2025.)

### Case Study Sources

[2023 Writers Guild of America strike](https://en.wikipedia.org/wiki/2023_Writers_Guild_of_America_strike)&mdash;Wikipedia

[Clearview AI](https://en.wikipedia.org/wiki/Clearview_AI)&mdash;Wikipedia

[The New York Times v. Microsoft and OpenAI](https://en.wikipedia.org/wiki/The_New_York_Times_v._Microsoft_and_OpenAI)&mdash;Wikipedia

[Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task](https://arxiv.org/abs/2506.08872)&mdash;Nataliya Kosmyna et al., MIT Media Lab, 2025.

[LaMDA](https://en.wikipedia.org/wiki/LaMDA)&mdash;Wikipedia (see the section on sentience claims)

[Character.ai](https://en.wikipedia.org/wiki/Character.ai)&mdash;Wikipedia (see the section on lawsuits)

[Colossus (supercomputer)](https://en.wikipedia.org/wiki/Colossus_(supercomputer))&mdash;Wikipedia

[Why Amazon's Automated Hiring Tool Discriminated Against Women](https://www.aclu.org/news/womens-rights/why-amazons-automated-hiring-tool-discriminated-against)&mdash;ACLU, 2018.

[Machine Bias](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)&mdash;Julia Angwin et al., ProPublica, 2016.

[Criminal charges and FCC fines issued for deepfake Biden robocalls](https://www.npr.org/2024/05/23/nx-s1-4977582/fcc-ai-deepfake-robocall-biden-new-hampshire-political-operative)&mdash;NPR, 2024.

[Finance worker pays out $25 million after video call with deepfake 'chief financial officer'](https://edition.cnn.com/2024/02/04/asia/deepfake-cfo-scam-hong-kong-intl-hnk/index.html)&mdash;CNN, 2024.

[Disrupting an AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage)&mdash;Anthropic, 2025.

[Williams v. City of Detroit](https://www.aclu.org/cases/williams-v-city-of-detroit-face-recognition-false-arrest)&mdash;ACLU

[AI-powered coding tool wiped out a software company's database in 'catastrophic failure'](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)&mdash;Fortune, 2025.

[Agentic misalignment: LLMs as insider threats](https://www.anthropic.com/research/agentic-misalignment)&mdash;Anthropic, 2025.

### Mitigation Case Study Sources

[ChatGPT](https://en.wikipedia.org/wiki/ChatGPT)&mdash;Wikipedia (see the section on the ban in Italy)

[TAKE IT DOWN Act](https://en.wikipedia.org/wiki/TAKE_IT_DOWN_Act)&mdash;Wikipedia

[Transparency in Frontier Artificial Intelligence Act](https://en.wikipedia.org/wiki/Transparency_in_Frontier_Artificial_Intelligence_Act)&mdash;Wikipedia

[Joy Buolamwini](https://en.wikipedia.org/wiki/Joy_Buolamwini)&mdash;Wikipedia

[IBM Policy: CEO letter to Congress on facial recognition](https://www.ibm.com/policy/facial-recognition-sunset-racial-justice-reforms/)&mdash;Arvind Krishna, IBM, 2020.

[Glaze: Protecting Artists from Generative AI](https://glaze.cs.uchicago.edu/)&mdash;University of Chicago (Nightshade is from the same team)

[Content Credentials](https://en.wikipedia.org/wiki/Content_Credentials)&mdash;Wikipedia

### Web Sites

[LCC AI Task Force](https://sites.google.com/lanecc.edu/aitaskforce/)&mdash;Committee working toward policy recommendations for the college

[AI for Good](https://aiforgood.itu.int/)&mdash;Initiative of the [ITU](https://www.ungeneva.org/en/about/organizations/itu), a UN organization

[Fairly Trained](https://www.fairlytrained.org/)&mdash;Certifying ethically trained LLMs



*GPT-4 and GPT-4o (2024) were used to draft parts of these notes and Claude Opus 5.5 for revisions.*

---

[![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/) AI Programming 1 lecture notes by [Brian Bird](https://profbird.dev), written in 2024, revised in <time>2026</time>, are licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/). 

---
