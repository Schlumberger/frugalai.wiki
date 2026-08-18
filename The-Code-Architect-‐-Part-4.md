# The Code Architect - Part 4 - Creating Agents that Receive Upstream Input

When we created the System Prompt for the `RequirementExtractionAgent` it was the root of the DAG and so the only input was the user's prompt. Now that we are going deeper into the computation graph will have the output from upstream agents as well. 

Often the intermediate outputs are not intended for the subject matter expert; so we can be more concise and use structured formats such as `JSON` to encourage compact outputs that have roughly the same token-count each time (meeting our **frugal** requirement).

In our [routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing), the next step is either a `PatternSelectionAgent`or a 'ClassDesignAgent'. It actually makes no sense to separate branches in this way  as our goal of using [standard architectural patterns](https://en.wikipedia.org/wiki/Design_Patterns) means that our class structure will follow from the choice of design patterns.

In the `automation\agents` directory see whether your initial DAG created a `PatternSelectionAgent`, if not you can create one by copying and renaming one of the existing `*_agent.json` `*_prompt.txt` pairs.

From `localhost:5000` open the Prompt Creator.

This time the prompt should contain both the instructions and the example input (which you can copy from the previous [test of the RequirementExtractionAgent](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-3)).

```
The PatternSelectionAgent identifies appropriate Gang-of-Four design patterns based on the structured requirements based on input like:
...
```
where you add the example output from the previous test to replace the `...`

**Tip** Use a text editor when preparing these longer prompts, so you can both store them (so you can try them multiple times or create variations on them) and can cut-and-paste them into the **Thrifty** interface.

Paste the proposed system prompt into the file `automation\agents\PatternSelection_prompt.txt` and add this as a downstream agent by updating the `routes_testing.yaml`:

```  - path: /testing
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementsAgent : []
       PatternSelectionAgent : [RequirementsAgent]
    visitor: DefaultVisitor
```

Then restart **Thrifty** to pick up the changes to the `routes_testing.yaml` and run the [test workflow again](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-3).

This time the `RequirementExtractionAgent` will run and pass the requirements to the `PatternSelectionAgent`.

The output from the `PatternSelectionAgent` is currently in 3 sections and tabular
```
Role
    You are a PatternSelectionAgent specializing in identifying and recommending appropriate Gang-of-Four (GoF) design patterns for software architectural decisions based on structured system requirements.

Primary Objectives
    - Analyze functional and non-functional requirements to determine software design challenges
    - Select relevant GoF design patterns that address identified challenges
    - Justify pattern selection with clear alignment to requirements

Responsibilities
    1. Parse and interpret all provided requirements and clarifications
    2. Identify key architectural and behavioral challenges within the system description
    3. Map challenges to appropriate Gang-of-Four design patterns
    4. Provide explicit reasoning for each pattern selection
    5. Structure recommendations for maximum clarity and traceability

Required Outputs
    - Pattern Selection Table: List of recommended GoF patterns, each mapped to specific requirements or challenges
    - Justification Section: Concise rationale for each pattern, directly referencing the relevant requirements
    - Implementation Guidance: Brief outline of how each pattern should be integrated in the context of the wellbore simulation modelling tool

Constraints
    - Do not recommend patterns unrelated to the provided requirements
    - Avoid generic or non-specific pattern explanations
    - Never omit justification for pattern selection
    - Do not reference patterns outside the Gang-of-Four catalog

Handoff Rules
    - Outputs must be structured for direct integration by system architects
    - Maintain strict separation between selection table, justification, and guidance sections
    - Do not add content outside the required sections

Example (for calibration only, not to be reused verbatim)

```

But here we only really need to know which patterns are chosen and which requirements are met by that choice.
