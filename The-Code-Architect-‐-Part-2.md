# The Code Architect - Part 2 - System Prompts

Now that you have a suggested structure, which you have possibly refined to improve the task breakdown, you are ready to create the task execution "agents".

In the automation directory you have the structure:
```
automation
 |- agents
 |     |- MyThing_agent.json
 |     |- MyThing_prompt.txt
 |- config,json
```

In this tutorial it is the `*_prompt.txt` that we will be investigating.

## What makes a 'good' prompt?

There are many guides on prompt authoring and several textbooks on prompt engineering. For our purposes we are interested in being **frugal** so we will try to minimize unnecessary token use and have visibility over projected costs. Given that input tokens are much cheaper than output tokens, we prefer to be very explicit in our requests with quite a bit of focus on what we don't want. We don't want lots of unnecessary output clutter, we also don't want to burn high performance compute (HPC) on the LLM processing endlessly and creating long wandering traces. It is fine to use the LLM in that mode for project exploration but for production repeatability we prefer atomic tasks with atomic answers. This is how we will get reasonable visibility over project costs.

As a side benefit the atomic-task-with-atomic-answers strategy works when using small models on a local device. Minimizing your calls to HPC can really reduce token costs, using the most recent frontier models only for the tasks they are really needed on. There is more on **hybrid** later.

Our prompts will follow a standard format:
```
## Role
	“you are a…”
## Primary Objectives
	What must be achieved
## Responsibilities
	Numbered list of steps (3-5 only)
## Required Outputs
	Skeleton of output report with section headings
## Constraints
	Mostly what not to do
## Handoff Rules
	Reinforce what is required from the outputs
## Example (for calibration only, not to be reused verbatim)
...
```

Rather than writing the prompt ourselves, we will use the **Thrifty** Prompt Creator. Go to `localhost:5000` and select Prompt

