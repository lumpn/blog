# Automating code quality
`2024-12-10`

TL;DR: code quality can be objectively measured and therefore trained against via reinforcement learning.


## Change of mind

I used to think writing good quality code requires general intelligence. I was wrong. But in order to understand why, we have to define what code quality is and what happens when you measure it objectively.


## Code quality

You'll find [various](https://aws.amazon.com/what-is/code-quality/) different [definitions](https://docs.gitlab.com/ci/testing/code_quality/) across [reputable organizations](https://www.ibm.com/think/topics/code-quality). They all talk about readability and maintainability and avoiding [technical debt](https://en.wikipedia.org/wiki/Technical_debt).

> Technical debt is a _qualitative_ description of the cost to maintain a system

Emphasis mine. The problem, of course, is that qualitative metrics are subjective and descriptive, and therefore rely on experience, taste, and other ill-defined human concepts. We can therefore conclude that AI won't be able to generate good quality code unless it reaches human-like ability. General intelligence. But is that true?


## Actually measuring code quality

Let's skip over [boring metrics](https://en.wikipedia.org/wiki/Software_metric), [Goodhart's Law](https://en.wikipedia.org/wiki/Goodhart%27s_law), and the [many ills](https://www.reddit.com/r/ProgrammerHumor/comments/k5hka0/bug_free_programs_a_dilbert_classic/) that they bring. Can we do better?

I would argue, that readability, maintainability, tech debt, and all things code quality boil down to cost. The cost to find and fix a bug. The cost to implement or adapt a feature. The expense you pay for your programmers to do the work. Let's measure that.

Imagine having an unlimited pool of programmers of various levels of expertise that you could independently throw at the same task `A` in your code base and measure the expense each. You'd get a fairly _objective_ idea of the cost of that particular task.

Now imagine taking all the resulting instances of the code base. They're all basically the same except for the changes just made for the task above. They all have the exact same functionality. Take all those instances and for each of them throw another unlimited pool of programmers independently at another task `B`. Again you'd get a fairly objective idea of the cost of that task. Costs, plural, really. You'd get an idea of the cost for each of the code bases.

Now imagine evaluating the cost of _all_ of the tasks in your backlog on _all_ the instances of the code base you got and account for the original cost of task `A` that produced the instance. Chances are some instances will be _cheaper_ than the other instances. 

You have now measured, fairly objectively, the cost to work with a system in the future. By going there, doing the work, measuring the cost, and then reporting back. You have retroactively measured code quality.


## Business case

You have successfully measured code quality... for the cheap price of paying for an unlimited number of pools of unlimited numbers of programmers implementing all your task independently over and over an unlimited amount of times.

Now throw away everything. No, seriously, throw it away. We were never interested in getting task `A` done, or `B`, or in any of the features or customer value you built along the way. To be honest, we weren't even interested in code quality. All this time we were secretly only interested in _who_ produces it.

You see, as we have measured the costs for each instance of the code base, by extension, we have also measured the quality of the implementations of the original task `A` that produced those instances. And, by another extension, we can therefore judge who of our programmers has done a good job.


## Reinforcement learning

We can now go back to the programmers of the winning implementations and give them their well earned reward. Or punish the programmers of the losing implementations, if you want. That'll teach 'em!

Let's repeat the entire process on many different code bases, many different tasks, across many different domains. Reward the programmers that produce a code base that's _cheaper_ to work with in the future. All we have to do is go into the future, do all the work, measure the cost, throw away everything and report back.

You probably know where this is going. Replace every occurrence of the word "programmer" in this blog post by "AI coding agent", purchase [1.4 trillion dollars worth of data centers](https://x.com/sama/status/1986514377470845007), and then actually do it. For real.

Code quality is a verifiable domain.

You can measure it. Directly. Make the agents do the work, measure the compute. Coding agents are limited by brain size and context length, just like humans. How easy a code base is to work with for agents is proportional to how well small models do on it, how small their context can be, how few tokens they burn. Chances are how easy it is for agents is proportional to how easy it is for humans.

Code quality will fall before AGI.

It's probably happening right now.
