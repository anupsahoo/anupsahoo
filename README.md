<p align="center">
  <img src="assets/banner.svg" alt="Anup Sahoo. I build agents and then try to break them. Writer of The Trust Layer." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/newsletters/the-trust-layer-7470785250013388800/"><img src="https://img.shields.io/badge/The%20Trust%20Layer-1%2C350%2B%20subscribers-fca311?style=for-the-badge&labelColor=14213d" alt="The Trust Layer, 1,350+ subscribers"></a>
  <a href="https://anupsahoo.github.io/trust-layer"><img src="https://img.shields.io/badge/Blog-every%20step%20runs%20live-fca311?style=for-the-badge&labelColor=14213d" alt="Blog, every step runs live"></a>
  <a href="https://github.com/anupsahoo/trust-layer"><img src="https://img.shields.io/badge/Code-trust--layer-fca311?style=for-the-badge&labelColor=14213d&logo=github" alt="Code, trust-layer"></a>
  <a href="https://www.linkedin.com/in/sahooanup/"><img src="https://img.shields.io/badge/LinkedIn-sahooanup-fca311?style=for-the-badge&labelColor=14213d" alt="LinkedIn"></a>
</p>

Most agent pilots fail quietly. No crash, no error. Just a wrong answer in perfect grammar, and a team that slowly stops trusting the system. That failure is my lane.

I build production agents, and I build the evals, guards and audit trails that prove they still work six months later. Then I write down what broke in **The Trust Layer**, with code you can run on your laptop.

## What I work on

| Area | What I do | Built with |
| --- | --- | --- |
| **Agents in production** | Multi agent systems, routing, tool use, and a clean handoff to a person when a check fails | LangGraph, FastAPI, Python, TypeScript |
| **Evals and reliability** | Release gates on pass^k, judges validated against human labels, grading effects instead of replies, guards against instructions hidden in tool output | Plain Python, CI on Windows, Mac and Linux |
| **Platform around the agent** | APIs, operator consoles, search and storage, several model providers behind one interface | React, Next.js, PostgreSQL, OpenSearch, vector databases |
| **Leading the work** | Solution and enterprise architecture, agent programs from first pilot to production, teams that test what they ship | Ex Sony PlayStation |

<p>
  <img src="https://img.shields.io/badge/Python-14213d?style=flat-square&logo=python&logoColor=fca311" alt="Python">
  <img src="https://img.shields.io/badge/LangGraph-14213d?style=flat-square" alt="LangGraph">
  <img src="https://img.shields.io/badge/FastAPI-14213d?style=flat-square&logo=fastapi&logoColor=fca311" alt="FastAPI">
  <img src="https://img.shields.io/badge/TypeScript-14213d?style=flat-square&logo=typescript&logoColor=fca311" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-14213d?style=flat-square&logo=react&logoColor=fca311" alt="React">
  <img src="https://img.shields.io/badge/Next.js-14213d?style=flat-square&logo=nextdotjs&logoColor=fca311" alt="Next.js">
  <img src="https://img.shields.io/badge/PostgreSQL-14213d?style=flat-square&logo=postgresql&logoColor=fca311" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/OpenSearch-14213d?style=flat-square&logo=opensearch&logoColor=fca311" alt="OpenSearch">
  <img src="https://img.shields.io/badge/LLM%20evaluation-14213d?style=flat-square" alt="LLM evaluation">
  <img src="https://img.shields.io/badge/MLOps-14213d?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Astro-14213d?style=flat-square&logo=astro&logoColor=fca311" alt="Astro">
</p>

## Check your own agent

[**anupsahoo/trust-layer**](https://github.com/anupsahoo/trust-layer) holds the code behind the newsletter and a `check.py` that runs the same checks on your own agent's logs. One file, standard library only.

```bash
git clone https://github.com/anupsahoo/trust-layer
cd trust-layer
python3 check.py passk samples/runs.csv
```

<img src="assets/check_passk.svg" alt="python3 check.py passk samples/runs.csv" width="620">

## What the code found

Four editions ship with one script each. Every number below comes out of that script.

| # | Edition | What came out | Read | Code |
| --- | --- | --- | --- | --- |
| 19 | **Passed Once. Failed Forever.** | 200 tasks, 20 runs each. pass@1 80%, pass^5 39%. | [LinkedIn](https://www.linkedin.com/pulse/passed-once-failed-forever-anup-sahoo-j07rf) · [Run it live](https://anupsahoo.github.io/trust-layer/19) | [tl-19-pass-k](https://github.com/anupsahoo/trust-layer/tree/main/editions/tl-19-pass-k) |
| 18 | **My Agent Did Nothing and Scored 100%.** | 12 of 12 on the replies. 3 of 12 in the database. | [LinkedIn](https://www.linkedin.com/pulse/my-agent-did-nothing-scored-100-anup-sahoo-8gmxf) · [Run it live](https://anupsahoo.github.io/trust-layer/18) | [tl-18-effects](https://github.com/anupsahoo/trust-layer/tree/main/editions/tl-18-effects) |
| 17 | **I Trusted My Agent Judge. It Was Guessing the Whole Time.** | Tone judge: 80% agreement, kappa 0.00. Rubric judge: 97.5%, kappa 0.93. | [LinkedIn](https://www.linkedin.com/pulse/i-trusted-my-agent-judge-guessing-whole-time-anup-sahoo-k3qhf) · [Run it live](https://anupsahoo.github.io/trust-layer/17) | [tl-17-judge](https://github.com/anupsahoo/trust-layer/tree/main/editions/tl-17-judge) |
| 16 | **One Paragraph. That Is All It Took to Hack My Agent.** | Hidden instructions changed something in 5 of 5 tuning attacks. 0 of 15 after a guard that sits outside the model. | [LinkedIn](https://www.linkedin.com/pulse/one-paragraph-all-took-hack-my-agent-anup-sahoo-0tthf) · [Run it live](https://anupsahoo.github.io/trust-layer/16) | [tl-16-tool-attack](https://github.com/anupsahoo/trust-layer/tree/main/editions/tl-16-tool-attack) |

## Everything I have written

All 19 editions of The Trust Layer, newest first.

| # | Edition |
| --- | --- |
| 19 | [Passed Once. Failed Forever.](https://www.linkedin.com/pulse/passed-once-failed-forever-anup-sahoo-j07rf) |
| 18 | [My Agent Did Nothing and Scored 100%.](https://www.linkedin.com/pulse/my-agent-did-nothing-scored-100-anup-sahoo-8gmxf) |
| 17 | [I Trusted My Agent Judge. It Was Guessing the Whole Time.](https://www.linkedin.com/pulse/i-trusted-my-agent-judge-guessing-whole-time-anup-sahoo-k3qhf) |
| 16 | [One Paragraph. That Is All It Took to Hack My Agent.](https://www.linkedin.com/pulse/one-paragraph-all-took-hack-my-agent-anup-sahoo-0tthf) |
| 15 | [The Cheapest Insurance in AI Agents.](https://www.linkedin.com/pulse/cheapest-insurance-ai-agents-anup-sahoo-znr2f) |
| 14 | [What 1,200 Runs Taught Me.](https://www.linkedin.com/pulse/what-1200-runs-taught-me-anup-sahoo-wiazc) |
| 13 | [The Month Everyone Stopped Using AI.](https://www.linkedin.com/pulse/month-everyone-stopped-using-ai-anup-sahoo-fjhjc) |
| 12 | [Why Smart Agents Do Dumb Things.](https://www.linkedin.com/pulse/why-smart-agents-do-dumb-things-anup-sahoo-rkc9f) |
| 11 | [The Question That Broke My Agent Review: "So How Often Is It Right?"](https://www.linkedin.com/pulse/question-broke-my-agent-review-so-how-often-right-anup-sahoo-eprjf) |
| 10 | [The Line You Never Automate: Where Human Judgment Must Stay](https://www.linkedin.com/pulse/line-you-never-automate-where-human-judgment-must-stay-anup-sahoo-new2c) |
| 9 | [I No Longer Trust Agents That Get It Right.](https://www.linkedin.com/pulse/i-longer-trust-agents-get-right-anup-sahoo-fcmff) |
| 8 | [The Tool Was Ready. My Team Was Not.](https://www.linkedin.com/pulse/tool-ready-my-team-anup-sahoo-g5zac) |
| 7 | [Watching Is Not Checking: The Dashboard Illusion in AI Systems](https://www.linkedin.com/pulse/watching-checking-dashboard-illusion-ai-systems-anup-sahoo-o9hyc) |
| 6 | [Where AI Pilots Go to Die.](https://www.linkedin.com/pulse/where-ai-pilots-go-die-anup-sahoo-igp7c) |
| 5 | [Your First Eval Is a Spreadsheet: Proving AI Works Without Buying a Platform](https://www.linkedin.com/pulse/your-first-eval-spreadsheet-proving-ai-works-without-buying-sahoo-rkizc) |
| 4 | [85 Percent Right, 20 Percent Useful: The Compounding Math of AI Agents](https://www.linkedin.com/pulse/85-percent-right-20-useful-compounding-math-ai-agents-anup-sahoo-jqaic) |
| 3 | [What Does "Working" Mean? The Question That Quietly Kills AI Pilots](https://www.linkedin.com/pulse/what-does-working-mean-question-quietly-kills-ai-pilots-anup-sahoo-doaec) |
| 2 | [Who Tests the Agents? The Job AI Just Created](https://www.linkedin.com/pulse/who-tests-agents-job-ai-just-created-anup-sahoo-223xc) |
| 1 | [The 95 Percent: Why Most AI Never Survives Contact With Reality](https://www.linkedin.com/pulse/95-percent-why-most-ai-never-survives-contact-reality-anup-sahoo-4amzc) |

A new edition goes out every week. [Subscribe on LinkedIn](https://www.linkedin.com/newsletters/the-trust-layer-7470785250013388800/) or [get it by email](https://anupsahoo.github.io/newsletter).

## More things I have built

| Project | What it is |
| --- | --- |
| [multi-agent-ticket-triage](https://github.com/anupsahoo/multi-agent-ticket-triage) | A support ticket triage system on LangGraph. A router, three specialist agents, two checks before any answer is sent, and a console for the people who take the handoff. Runs with no API keys. [Live console](https://multi-agent-ticket-triage.vercel.app) |
| [revenueos](https://github.com/anupsahoo/revenueos) | An event sourced handoff from sales to presales. An agent drafts a plan from a template library and a person decides. |
| [anupsahoo.github.io](https://github.com/anupsahoo/anupsahoo.github.io) | Beyond Models, the blog. Every Trust Layer edition runs its code live in the browser. |

## Find me

- Newsletter: [The Trust Layer](https://www.linkedin.com/newsletters/the-trust-layer-7470785250013388800/)
- Blog: [anupsahoo.github.io](https://anupsahoo.github.io)
- LinkedIn: [in/sahooanup](https://www.linkedin.com/in/sahooanup/)

Found a number that does not reproduce on your machine? [Open an issue](https://github.com/anupsahoo/trust-layer/issues/new/choose). I read every one.
