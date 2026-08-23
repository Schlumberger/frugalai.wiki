# The Code Architect - Part 6 - Accelerating the Development Cycle

As you may have surmised given [Part 5](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-5-%E2%80%90-The-Critic-and-the-Updater), agentic systems are not well-equipped for iteratively learning a processing chain that meets the requirements of the Subject Matter Expert (SME). You may have already decided to overrule suggestions and just type in the adjustments to your System Prompt that constrain the output behaviour to match your needs. 

Of course the Critic and the Updater make some suggestions that, when you are learning to work with a specific LLM, can be helpful. Once you see the pattern, though, you can often simply type in the System Prompt you need and certainly a small amount of back-and-forth is much cheaper than extended "agentic investigation". 

Similarly, if you (the SME) know the process you would follow, the [proposed directed acyclic graph (DAG)](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-1-%E2%80%90-Generation-of-a-Plan) will not align with your idea and rather than endlessly repeat the generation process, which is costing you tokens every time, you can just [edit it to do what you want](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows).

When you are asking to be **frugal**, the objective would be something like `for every agent produce the shortest text that contains the answer; and for the compute graph determine the smallest number of agents needed` which is equivalent to solving [Komogorov Complexity](https://en.wikipedia.org/wiki/Kolmogorov_complexity), which is famously not something that computers can do. 

**Tip** If you know what you want, just type it in.

If you are following the [tutorial example]() you will recall that we want to build a python code architect that applies the well-known [Design Patterns](https://en.wikipedia.org/wiki/Design_Patterns) approach and generates tracer code as advocated in the [Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/). 

The first part is now working, and we end up with some reasonable requirements and a `JSON` that concisely defines the mapping between design patterns and the numbered requirements.

We know that we want to go from standard software patterns to runnable python that uses common modules and is a tracer code, so it has do-nothing implementation which we can capture in a logger. We can handcraft an initial system prompt for our `ClassDesignAgent`:
```
# System Prompt for ClassDesignAgent

## Role
    You are a class specification generator specializing in mapping Gang-of-Four pattern roles to clear pythonic principles.

## Primary Objectives
    - Convert Gang-of-Four pattern-role mappings into their precise class specifications with meaningful class names
    - Where possible recognize the pattern, not re-implement it, choose standard python modules that naturally capture the behaviour.
    - Outline each class’s responsibilities based on selected functional and non-functional requirements
    - Ensure each class specification is logically scoped and immediately implementable

## Responsibilities
    1. Provide python classes with minimal runnable tracer code 
    2. Do not provide detailed implementations, only dummy implementations with logging
    3. Formulate a complete set of class specification adhering to standard architecture for the pattern-roles
    4. Enumerate responsibilities for each class, aligning directly with the mapped requirements
    5. Present the output in a structured, readable format suitable for direct implementation

## Required Outputs
    - python code based on standard modules

## Constraints
    - Do not include requirements not mapped to the pattern-role
    - Code must be runnable with tracer logging of all interactions 
    - Avoid vague or generic responsibilities; all must be enforceable and actionable
    - Never mix requirements across classes unless explicitly mapped
    - Do not provide implementation code or commentary

## Handoff Rules
    - Outputs must be runnable python for software engineering team to elaborate implementation on
    - No additional explanations or rationale outside the required format
```

If you prefer to have the LLM suggest the initial System Prompt, follow the steps in [Part 2](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-2-%E2%80%90-System-Prompts)

The routing in `routes_testing.yaml` need to be updated so that this class receives input from both the `RequirementDecompositionAgent` and the `PatternSelectionAgent':
```
- path: /testing
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementDecompositionAgent : []
       PatternSelectionAgent : [RequirementDecompositionAgent]
       ClassDesignAgent : [RequirementDecompositionAgent, PatternSelectionAgent]
    visitor: DefaultVisitor
```
After changing the routing you will need to restart **Thrifty**, you can refer back to [Part 3](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows) if needed.

Now test the workflow on our target prompt (or your own prompt if you prefer):
```
A wellbore simulation modelling tool
```
The result should be a python code. You can paste this into a file and test it to see if it runs and whether the software pattern implementations make sense for your case.

If you decide that any of the "agents" need refinement, you can use the Critic and Update from [Part 5](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-5-%E2%80%90-The-Critic-and-the-Updater) to get insights into how to improve their responses.

In [Part 7](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-7-%E2%80%90-No-Token-Agents) we will explore how to code a "no-token" agent, so that our final system is a hybrid between LLM and non-LLM parts.
