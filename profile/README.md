# Multistable

**Agentic engineering is an exercise in controlling complexity.**

Agents can now change a system faster than anyone can keep it in their head. What matters then is how the system keeps its own balance: which parts may lean on which, who is doing what, and what has been promised. These are open-source tools for that, and each works without the other.

| Project | What it does |
|---|---|
| [ordy](https://github.com/multistable/ordy) | Keeps a Python architecture under control. You declare the rules, and it checks every change against them. |
| [munus](https://github.com/multistable/munus) | Carries messages between AI agents, and keeps the record of who owes what. |

Both are alphas.

## The name

In 1948 the psychiatrist W. Ross Ashby built the homeostat, a machine that rewired itself at random whenever it was disturbed, until it was stable again. It had four units. A brain has billions, and if they all had to come right at the same moment, the wait would be "impossibly long".

His answer, in *Design for a Brain* (1952), was the **multistable system**: many small systems, loosely joined, each finding its own balance. Each one adapts to the others "in exactly the same way as animal adapts to environment". The whole settles piece by piece. It can learn something new without losing what it already knew, as long as there is a wall between the two. He built one as well, from a hundred valves connected at random.

We think a codebase full of agents has to work the same way. Nobody, person or agent, holds all of it in mind. It stays whole because the walls stand and the parts keep their word. ordy looks after the walls. munus looks after the word.

---

Maintained by [Raul Ferreira](https://github.com/raufer) and [João Nisa](https://github.com/jnisa).
