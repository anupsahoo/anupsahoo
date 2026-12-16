# Anup Sahoo

I build agents and then try to break them.

I write **The Trust Layer**, a weekly newsletter on evals and agent reliability. Every edition ships with one script you can run on your laptop. Standard library only, no API keys, and every number in the article comes out of that script.

## What the code found

| Edition | The check | What came out |
| --- | --- | --- |
| [16. One Paragraph. That Is All It Took to Hack My Agent.](https://anupsahoo.github.io/trust-layer/16) | One paragraph hidden in a tool result | Hijacked 5 of 5 runs. 0 of 5 after a guard that sits outside the model. |
| [17. I Trusted My Agent Judge. It Was Guessing the Whole Time.](https://anupsahoo.github.io/trust-layer/17) | An agent judge against 40 hand labels | Tone judge: 80% agreement, kappa 0.00. Rubric judge: 98%, kappa 0.93. |
| [18. My Agent Did Nothing and Scored 100%.](https://anupsahoo.github.io/trust-layer/18) | Grade what changed, not what was said | 12 of 12 on the replies. 3 of 12 in the database. |
| [19. Passed Once. Failed Forever.](https://anupsahoo.github.io/trust-layer/19) | 200 tasks, 20 runs each | pass@1 80%. pass^5 39%. |

## Check your own agent

```
git clone https://github.com/anupsahoo/trust-layer
cd trust-layer
python3 check.py passk samples/runs.csv
```

All edition code, and a `check.py` that runs the same checks on your own agent logs: [anupsahoo/trust-layer](https://github.com/anupsahoo/trust-layer)

## Where to find me

- Blog, every edition runs live in the browser: [anupsahoo.github.io](https://anupsahoo.github.io)
- Newsletter: [The Trust Layer on LinkedIn](https://www.linkedin.com/newsletters/the-trust-layer-7470785250013388800/)
- LinkedIn: [in/sahooanup](https://www.linkedin.com/in/sahooanup/)

Found a number that does not reproduce on your machine? Open an issue. I read every one.
