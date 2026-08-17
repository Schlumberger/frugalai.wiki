# The Code Architect - Part 4 - Creating Agents that Receive Upstream Input

When we created the System Prompt for the `RequirementsAgent` it was the root of the DAG and so the only input was the user's prompt. Now that we are going deeper into the computation graph will have the output from upstream agents as well. 

Often the intermediate outputs are not intended for the subject matter expert; so we can be more concise and use structured formats such as `JSON` to encourage compact outputs that have roughly the same token-count each time (meeting our **frugal** requirement).

The next prompt in our [routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing) is a `DomainModelAgent` but this is, of course, just a generated suggestion from an LLM. Our goal is to use [standard architectural patterns](https://en.wikipedia.org/wiki/Design_Patterns) so we will instead find out whether a `PatternSelectionAgent` can do this directly from the output for our `RequirementsAgent`.

In the `automation\agents` directory see whether your initial DAG created a `PatternSelectionAgent`, if not you can create one by copying and renaming one of the existing `*_agent.json` `*_prompt.txt` pairs.

From `localhost:5000` open the Prompt Creator.

This time the prompt should contain both the instructions and the example input (which you can copy from the previous [test of the RequirementsAgent](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-3)).

```
As the PatternSelection agent in a system that is A workflow that uses Gang-of-Four software patterns to create an object-oriented python code,
this agent Selects the most appropriate Gang-of-Four design patterns for the identified requirements.

The input to this agent comes from an upstream RequirementsAgent and is like:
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

This time the RequirementsAgent will run and pass the requirements to the PatternSelectionAgent.
