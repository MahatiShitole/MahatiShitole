![Mahati Shitole, AI Product Management. AI x Product | AI/ML.](assets/mahati-shitole.png)

**AI Product Management | AI Evaluation · Product Discovery · 0→1 Delivery · Human-in-the-Loop Design**

I’m **Mahati Shitole**, based in Mumbai and looking for **Product Manager and AI Product Manager roles**. I built [Think It Out Loud](https://speak.mahatishitole.in/) because I could explain an idea on paper and still lose the thread in a meeting.

[Portfolio](https://www.mahatishitole.in/) · [LinkedIn](https://www.linkedin.com/in/mahatishitole/) · [The AI Stack](https://www.linkedin.com/newsletters/the-ai-stack-7375868580665491456) · [Work email](mailto:work@mahatishitole.in)

## Five skills in practice

- **AI evaluation & human review** · [Forge AI](https://github.com/MahatiShitole/forge-ai/blob/main/docs/evaluation.md) scored “I have never used SQL” above a relevant paraphrase (**0.726 vs 0.356**). Reviewers now see the passage beside the score.
- **Product discovery & prioritisation** · [Informal feedback from 12 people](https://github.com/MahatiShitole/think-it-out-loud-product-case-study#what-i-learned-before-adding-more-features) led me to prioritise playback and review. I deferred streaks to see whether practice alone brings people back.
- **Shipping & iteration** · I took [transcript correction](https://github.com/MahatiShitole/think-it-out-loud-product-case-study/blob/main/documentation/01-product-requirements.pdf#page=3) from spec to [live feature](https://speak.mahatishitole.in/). Edits update word count and pace without changing the recording.
- **Product analytics & experimentation** · [My proposed study](https://github.com/MahatiShitole/think-it-out-loud-product-case-study#the-next-product-question) asks how many people finish a recording, retry without prompting and return within seven days. The app doesn’t track these events.
- **Workflow design & reliability** · In the [EHS demo](https://github.com/MahatiShitole/ehs-management-system/blob/main/docs/validation.md), I separated implementation from verification. Exact ID matching keeps costs for `INC-01` separate from `INC-010`.

## Featured products

[![Shortlisted. A résumé emerging from the red postal slot on the live site.](assets/shortlisted.png)](https://shortlisted.shitolemahati.workers.dev/)

**Shortlisted · AI career companion**  
I built Shortlisted around a question: *which line in my résumé actually supports this requirement?* Job seekers can check that evidence, approve edits, explore roles and practise interviews with HIRO. The résumé is parsed in the browser. Cloud AI is optional.

**A decision from Labs:** Adding MiniLM embeddings to the rules left F1 unchanged at **97.3% on 95 comparable synthetic examples**. So similarity can suggest a passage for review, but cannot approve a claim. Labs shows the misses, including why “We skipped UAT” fooled the matcher.

[Try Shortlisted](https://shortlisted.shitolemahati.workers.dev/) · [Explore Labs](https://shortlisted.shitolemahati.workers.dev/labs) · [View the source](https://github.com/MahatiShitole/shortlisted)

[![Think It Out Loud. A speaking playground for students, shown on its real home screen. Open the case study.](assets/think-it-out-loud.png)](https://github.com/MahatiShitole/think-it-out-loud-product-case-study)

**Think It Out Loud · Founder & Product Lead**  
A free, English-first practice tool for college students and job seekers. Pick an unfamiliar prompt, record a short answer, listen back and decide what to try differently.

I compared six alternatives and took the product from idea to launch. The release review covered **nine live prompt flows**, and **31 automated tests passed**. Those checks cover software behaviour, not speech recognition accuracy or learning gains.

[Try the product](https://speak.mahatishitole.in/) · [Read the case study](https://github.com/MahatiShitole/think-it-out-loud-product-case-study) · [Open the five product documents](https://github.com/MahatiShitole/think-it-out-loud-product-case-study/tree/main/documentation)

[![Forge AI: Career intelligence and recruitment. AI product case study.](https://raw.githubusercontent.com/MahatiShitole/forge-ai/main/assets/forge-ai.png)](https://github.com/MahatiShitole/forge-ai)

**Forge AI · Product discovery and development · Four-person academic team**  
I interviewed job seekers and a recruiter, then helped build a tool for comparing résumés with job descriptions. Our project earned **KSCST Best Project of the Year** recognition. A follow-up test compared three fictional excerpts to show where semantic matching fails.

**Tools:** Python · Sentence Transformers · FAISS · Streamlit

[Explore Forge AI](https://github.com/MahatiShitole/forge-ai) · [Read the experiment](https://github.com/MahatiShitole/forge-ai/blob/main/docs/evaluation.md)

[![EHS Management System. From incident report to verified action.](https://raw.githubusercontent.com/MahatiShitole/ehs-management-system/main/assets/ehs-management.png)](https://github.com/MahatiShitole/ehs-management-system)

**EHS Management System · Workflow design and risk analysis**  
Two fictional incidents have the same risk score of 72. One has higher severity, the other higher occurrence. I kept the inputs visible so reviewers can see what the total hides.

**Tools:** Python · Streamlit · pandas · Plotly · Excel

[Explore the project](https://github.com/MahatiShitole/ehs-management-system) · [Read the case study](https://github.com/MahatiShitole/ehs-management-system/blob/main/docs/ehs-case-study.pdf)

## Product management

![Discover: user research. Prioritize: MVP decisions. Deliver: release QA. Evaluate: ASR reliability.](assets/product-skills.png)

While working on training data for autonomous vehicles, I saw how one ambiguous labelling rule could affect many examples. I now ask what happens when a model gets something wrong.

## AI product management

**Failure handling:** If speech recognition fails, speakers can still play a successful recording. The report shows a dash for missing metrics rather than treating missing text as silence.

**Evaluation design:** I would measure transcription errors against a human reference, time how long text takes to appear, and compare filler precision and recall across devices and accents. These are proposed checks, not measured results.

**Privacy:** The app has no recording server. The browser’s speech provider may process audio remotely. That distinction belongs in the product experience, before someone speaks.

## Technical skills and tools

| Area | Applied work |
| --- | --- |
| AI data quality | Video annotation, labelling standards, QA review and error analysis |
| Engineering | Automation, data validation, Linux, version control and CI/CD |
| Product delivery | GitHub, Cloudflare Pages, browser APIs, release testing and technical documentation |
| Decision support | Risk scoring, fishbone diagrams, dashboards and Google Sheets synchronisation |

## Professional experience

**The AI Stack · Founder and Creator** · Oct 2025 – present  
I write about AI products, the decisions behind them and what changes for the business or user.

**NVIDIA project · Training data and quality work** · Jan – Mar 2026  
I annotated video for autonomous-vehicle training data, identified recurring inconsistencies and worked with QA teams to make labelling guidelines clearer.

**Brainwave Labs Pvt Ltd · AI Engineer (internship)** · Feb – May 2025  
I built risk-analysis tools with Risk Priority Number scoring and interactive fishbone diagrams. I also worked on document management, dashboards, Google Sheets integration and cross-team reviews.

**Seventh Sense Talent Solutions · Software Engineer** · Sep – Dec 2024  
I automated internal tasks in Python and worked on Linux build, deployment and troubleshooting workflows.

**SkillBout · Python Developer** · Oct – Dec 2022  
I wrote backend tools for processing and validating data, debugged issues and maintained reusable Python code.

## Frameworks in practice

**Jobs to Be Done and MoSCoW** helped me decide what belonged in the speaking product. **Risk Priority Number and fishbone analysis** helped structure operational risks at Brainwave Labs. For the next product study, I’ve proposed a **North Star metric**: meaningful speaking sessions completed per week. The qualifying threshold still needs testing.

## Education

**Bachelor of Engineering, Artificial Intelligence and Machine Learning**  
Visvesvaraya Technological University · Nov 2021 – Aug 2025

## Recognition

**KSCST · Best Project of the Year, 48th Student Project Programme, 2024–25.** I was one of four students on the *AI-Driven Talent Acquisition Engine and Career Fit Assessment Platform* team at Guru Nanak Dev Engineering College, Bidar. [Official award list, entry 25](https://www.kscst.org.in/spp/48_series/48S_SPP_best_performing_college_and_best_projects_of_the_year_awards.pdf#page=5)

## Writing · The AI Stack

I write [The AI Stack](https://www.linkedin.com/newsletters/the-ai-stack-7375868580665491456) for readers who want to understand why teams build particular features and when a simpler choice might work better.

Two editions of [The AI Stack on LinkedIn](https://www.linkedin.com/newsletters/the-ai-stack-7375868580665491456):

- [Why Did Anthropic Turn a Coding Tool Into an Assistant for People Who've Never Written Code?](https://www.linkedin.com/pulse/why-did-anthropic-turn-coding-tool-assistant-people-whove-shitole-hjdrf) · How a change in interface can open a technical capability to a different audience.
- [how i figured out what to automate first (so you don't have to)](https://www.linkedin.com/pulse/how-i-figured-out-what-automate-first-so-you-dont-have-mahati-shitole-vpbbf) · Choosing a workflow to automate before choosing a tool.

## GitHub activity

![Public snapshot before this portfolio update, 31 December 2026. Seven public repositories, six non-forks and one fork. Primary languages by repository: Python 3, HTML 2, TypeScript 1, unclassified 1.](assets/public-repos.png)

Public repository snapshot before the portfolio launch, 31 December 2026. Language counts use each repository’s primary language, not lines of code or time spent.

[Current public repositories](https://github.com/MahatiShitole?tab=repositories) · [GitHub contribution calendar](https://github.com/MahatiShitole?tab=overview&from=2026-12-01&to=2026-12-31)

## Contact

If you’re building an AI product where a wrong prediction could mislead the user, I’d be glad to discuss how your team handles it. Reach me at [work@mahatishitole.in](mailto:work@mahatishitole.in) or through my [portfolio](https://www.mahatishitole.in/).
