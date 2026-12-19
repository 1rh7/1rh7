<h1 align="center">Ryad Hamzaoui</h1>

<p align="center"><b>Human-AI interaction · small language models · interface design</b></p>

<p align="center">
I study how people and AI models understand each other, mostly by building a small thing and measuring it.<br/>
Information systems graduate (Université Paris Dauphine-PSL), founder of HARI, looking for a research position.
</p>

---

## What I am working on

<table>
<tr>
<td width="200" align="center" valign="middle"><img src="achievements/patrick/image.gif" width="180" alt="Patrick Star looking into a microscope" /><br/><sub>Me, looking at 2 billion parameters.</sub></td>
<td valign="top">

Short, measured studies. Each one has a question, a method, numbers anyone can regenerate, and a section on what it does **not** show.

**[Words or sliders?](https://github.com/1rh7/words-or-sliders)** · [live page](https://1rh7.github.io/words-or-sliders/)<br/>
What is lost when an image setting is *said* with a few words instead of *set* with a slider? On images I generated, colour needed a slider and contours did not. On real museum images the ranking changed: three of my five results did not hold, and the check is in the repository. What held is the rule that the cost of words follows how much a setting changes the image.

**[Context budget](https://github.com/1rh7/context-budget)** · [live page](https://1rh7.github.io/context-budget/)<br/>
When a conversation no longer fits in a small model's memory, what should be kept? Four strategies, each with its own blind spot, and two local models that do not always use the facts they are given. Checked on LongMemEval: the blind spots held, my ranking of the strategies did not.

**[Does it know it forgot?](https://github.com/1rh7/knows-it-forgot)** · [live page](https://1rh7.github.io/knows-it-forgot/)<br/>
When a fact the answer depends on is deleted, does a small model become less sure? The two smallest barely do, and cannot tell that anything is missing. A 4B model can, unless only one fact is missing, which is the usual case. Checked on LongMemEval: one of the two small models did react there, so my conclusion was too general.

**[Evicted or unsaid?](https://github.com/1rh7/evicted-or-unsaid)** · [live page](https://1rh7.github.io/evicted-or-unsaid/) · *in progress*<br/>
When a fact is missing, was it dropped from the context or never said? Small models shown a record of what was dropped barely use it. Letting code decide from the model's yes/no probabilities does much better, on my generated task and on LongMemEval (+23 to +39 points). But on LongMemEval a word-overlap rule with no model gets most of that gain. Answers are not scored yet, only decisions.

</td>
</tr>
</table>

<p align="center">
<a href="https://1rh7.github.io/words-or-sliders/"><img src="https://raw.githubusercontent.com/1rh7/words-or-sliders/main/docs/results.png" width="24%" alt="Words or sliders: error by number of words" /></a>
<a href="https://1rh7.github.io/context-budget/"><img src="https://raw.githubusercontent.com/1rh7/context-budget/main/docs/models.png" width="24%" alt="Context budget: accuracy of two small models per memory strategy" /></a>
<a href="https://1rh7.github.io/knows-it-forgot/"><img src="https://raw.githubusercontent.com/1rh7/knows-it-forgot/main/docs/exit.png" width="24%" alt="Does it know it forgot: how often three small models say they cannot tell" /></a>
<a href="https://1rh7.github.io/evicted-or-unsaid/"><img src="https://raw.githubusercontent.com/1rh7/evicted-or-unsaid/main/docs/decision.png" width="24%" alt="Evicted or unsaid: correct decisions per system for three small models" /></a>
</p>

## Other things I build

| | |
|---|---|
| <img src="logos/hari.png" width="16" alt="" /> **HARI** · founder, since 2023 | A SaaS platform for restaurants, designed and built from first sketch to beta: frontend, backend, APIs, data. Student-entrepreneur at Pépite PSL, incubated at Paris Dauphine-PSL. Zero funding, a lot of imagination. |
| <img src="logos/devoteam.png" width="16" alt="" /> **[Devoteam](https://www.devoteam.com)** · applied AI research assignments | Designed a portal connecting Figma to Gemini, working on how people interact with a model inside an interface. Also automated research reports and integrated APIs. |
| <img src="logos/outer-pact.png" width="16" alt="" /> **[Outer Pact](https://github.com/Outer-Pact)** · game project | A multiplayer space-expedition game for PC, in pre-production on Unreal Engine 5. Four players per ship, ten ships per match, forty minutes, and pacts between crews: alliances, and betrayals. *The universe is yours. Trust is not.* |
| <img src="logos/astra.png" width="14" alt="" /> **ASTRA** · side project | Building a small model focused on astronomy, end to end, to understand what happens below the API. Early, and private until it deserves otherwise. |

## How I work

- I would rather report a null result than a nice story. One of the studies above has one, on purpose.
- I am still strengthening my maths and my Python. The studies are how I do it: small enough to finish, strict enough to be wrong.
- Tools I actually use: TypeScript, React, Python, SQL, Ollama for local models, Figma.

## Contact

<table>
<tr>
<td valign="middle">

**Open to research positions and collaborations in human-AI interaction.**

<a href="https://fr.linkedin.com/in/ryad-hamzaoui-391751235"><img src="logos/linkedin.png" width="20" alt="" /> Connect on LinkedIn</a>

</td>
<td width="280" align="center" valign="middle"><img src="logos/outro.gif" width="250" alt="A monkey listening to music" /><br/><sub>Waiting for the experiment to finish.</sub></td>
</tr>
</table>
