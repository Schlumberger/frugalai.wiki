# The Code Architect - Part 7 - No Token Agents

Not every task needs to be handle by an LLM. We require that non-LLM, or "no token", agents are supported so that there is no unnecessary tokenization which costs us money without adding any benefit to the result.

Here we have such a case, in [Part 6](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-6-%E2%80%90-Accelerating-the-Development-Cycle) we ended up with a system that completed the task we wanted and produced runnable python code. Whilst we could copy-and-paste that code to test it, we might instead want to write out the file, or even write out the file and submit a return to github.

Those tasks do not require an LLM, so we will avoid the overhead of using an LLM.

We do this by creating a file `agents.py` in an `automation/plugins` directory. You may have seen this before when we discussed the [ExtractAgent](https://github.com/Schlumberger/frugalai/wiki/No-Token-Agents).

Save the following in the `agents.py` file:
```
from frugal.agents import BaseAgent

class CodeGenerationAgent(BaseAgent):
    def __init__(self, azure_openai_client, config):
        super().__init__(azure_openai_client, config)

    def prompt(self, user_prompt: str):
        # correct common LLM errors
        user_prompt = user_prompt.replace("```python","")
        user_prompt = user_prompt.replace("```","")

        with open('./output_code.py','w',encoding='utf-8') as f:
            f.write(user_prompt)
        return user_prompt # a simple pass through

```

Building off the `frugal.agents` base class means that this can then be treated like any other agent in the tree. 

We need to inform the computation graph that this agent is in code rather than being a system prompt, so in `automation/agents/CodeGeneration_agent.json` put:
```
{
  "name": "CodeGenerationAgent",
  "type" : "plugins/agents.py",
  "description": "Produces idiomatic, complete object-oriented Python code implementing the specified patterns and wiring.",
  "system_prompt_file" : "CodeGeneration_prompt.txt",   
  "temperature": 0.7,
  "max_tokens": 32000
}
```
Here the `"type"` is pointing to the file where the agent's code is defined.

Separately, the `routes_testing.yaml` must be updated to route the output from the `ClassDesignAgent` into the `CodeGenerationAgent`:
```
  - path: /testing
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementsAgent : []
       PatternSelectionAgent : [RequirementsAgent]
       ClassDesignAgent : [RequirementsAgent, PatternSelectionAgent]
       CodeGenerationAgent : [ClassDesignAgent]
    visitor: DefaultVisitor
```
You will need to restart **Thrifty** to pick up the changes in the routing.

We now have an end-to-end code generation system that takes a user's prompt and turns it into running code that follows the architectural principles of [Design Patterns](https://en.wikipedia.org/wiki/Design_Patterns) and presents an example trace through that code.

In [Part 8](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-8-%E2%80%90-Packaging-for-Deployment) we package it for use by others.
