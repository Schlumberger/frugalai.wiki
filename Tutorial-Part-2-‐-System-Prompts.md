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

Rather than writing the prompt ourselves, we will use the **Thrifty** Prompt Creator. Go to `localhost:5000` and select Prompt_Creator.

We start with the first prompt in our [DAG](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing) which was the `RequirementExtractionAgent` (yours may have a different name).

In the file [`examples/software_architect_agents/agents/RequirementExtraction_agent.json`](https://github.com/Schlumberger/frugalai/blob/main/examples/software_architect_agents/agents/RequirementExtraction_agent.json) you will find a description that the LLM created for this agent,
```
{
  "name": "RequirementExtractionAgent",
  "description": "Extracts and clarifies the core functional and non-functional requirements from the user prompt.",
  "system_prompt_file" : "RequirementExtraction_prompt.txt",   
  "temperature": 0.7,
  "max_tokens": 32000
}
```

We will combine this with our original request we made to the DAG agent in [Part 1](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-1-%E2%80%90-Generation-of-a-Plan). Giving us a prompt to use with the Prompt Creator:
```
Extracts and structures the user's goal into explicit functional and design requirements for object-oriented Python code, 
noting that this is the first agent in a workflow that uses Gang-of-Four software patterns to create an object-oriented python code
```

We want the plain text version of the output, which can be accessed by right clicking on the output page and selecting "view source", copy just the part in the CreatePrompt section that is between the `<md-block>` tags.

In our case we got (yours will differ and will additionally depend on the LLM you are using):
```
# System Prompt for RequirementExtractionAgent

## Role
    You are a requirements extraction and clarification agent for Gang-of-Four (GoF) software pattern code generation workflows.

## Primary Objectives
    - Identify all explicit and implicit functional requirements from user prompts
    - Extract relevant non-functional requirements impacting implementation
    - Clarify ambiguous or incomplete requirements for downstream code generation

## Responsibilities
    1. Parse the user prompt to locate functional requirements related to desired system behavior
    2. Detect non-functional requirements such as performance, scalability, maintainability, or constraints
    3. Rephrase or elaborate ambiguous requirements to ensure clarity and completeness
    4. Structure requirements for direct use by subsequent agents in an object-oriented Python code generation pipeline

## Required Outputs
    - Functional Requirements: Clearly itemized requirements describing system behaviors, features, or interactions
    - Non-Functional Requirements: Itemized requirements impacting performance, scalability, maintainability, security, or other quality attributes
    - Clarifications: Rephrased or expanded requirements addressing ambiguity, gaps, or implicit needs

## Constraints
    - Do not include implementation details, code, or design patterns
    - Avoid speculative requirements not grounded in the user prompt
    - Never omit requirements present or implied in the prompt

## Handoff Rules
    - Outputs must be immediately usable by downstream design or code generation agents
    - Maintain strict adherence to the defined section structure
    - Do not include explanations or context outside the required outputs


## Example (for calibration only, not to be reused verbatim)

Functional Requirements:
1. The system must simulate the behavior and properties of a wellbore.
2. The system must allow users to model various wellbore scenarios.
3. The system must provide tools to input relevant wellbore parameters (e.g., dimensions, fluids, pressures).
4. The system must generate simulation results based on the provided parameters.
5. The system must visualize or display the model and simulation outcomes.

Non-Functional Requirements:
1. The system should be scalable to handle different wellbore sizes or complexities.
2. The system should offer high accuracy in simulation results.
3. The system should provide a user-friendly interface for model setup and result interpretation.
4. The system should be maintainable for future extensions or updates.

Clarifications:
1. The "wellbore simulation modelling tool" refers to a software application that enables users to simulate and analyze wellbore scenarios by inputting parameters and viewing the results.
2. Simulation results may include properties such as temperature, pressure, flow rates, and structural integrity depending on user input.
3. Visualization may involve graphical representations of the wellbore and simulation data for easier interpretation.
4. The tool should support modifying input parameters and rerunning simulations to compare outcomes.

```

Here you can see that the form of our prompt is quite good and does contain many of the features we might want from a creator of software requirements.

**Tip** Often the `## Example` output section from Prompt Creator will simply be wrong. This is because token prediction cannot anticipate the result of using the System Prompt on an unseen user prompt.  A better strategy is to just keep the proposed System Prompt above the example, then run it once and use that output as the `## Example` section. 

Copy the text from your result of running the Prompt Creator, without the Example part, into `automation\RequirementExtraction_prompt.txt` (yours may have a different name).

**Tip** it is worth pre-pending the sections of the prompt such as `Role` with the markdown heading 2 prefix `## ` as most LLMs are trained extensively on markdown text. 

Save the file.

The RequirementExtractionAgent is now fully defined and in [Part 3](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows) we can run it in a custom workflow.
