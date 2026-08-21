# Physics Profiler 

The **Thrifty** tutorial steps were followed to create a system that can generate a Physics model description from a user prompt.
This example is available in []().

## Testing the Physics Profiler

Start **Thrifty** using
```
python -m app --config ../examples/physics_agents/routes_physics.yaml
```
if you do not have an API key you can use the failing client:
```
python -m app --config ../examples/physics_agents/routes_physics.yaml --use-failing-client
```

There are two routes available, Physics Elicit and Physics. As you can see from the different graphs in **Thrifty**, Physics Elicit uses only an `IntentAgent` and Physics has the `IntentAgent` as the first in a fairly complex routing resulting in a report.

This approach is quite common, there is a "chatbot" function, the `IntentAgent`, who's goal is to refine the user's initial input into a form that is suitable for the main workflow to consume.

If you click on "Physics Elicit" and start with a prompt (or try one of your own):
```
How does a humanoid robot work?
``` 
Click `Submit`

The response will be an example break-down of the question into a more detailed structure that is a suitable base to establish a physics model.

**Tip** It is important to review this initial step because the full workflow contains 18 nodes, and each node represents a call to an LLM. Additionally, this workflow invokes additional [`examples/style_agents'] to capture outputs for LaTeX reports. By making sure that the `IntentAgent` is giving reasonable responses you are reducing the risk that the overall Physics workflow fails to provide a useful output.

Go back to `localhost:5000` and click on `Physics`

Enter your prompt and click `Submit`

This time, if you are using the failing client you will need to copy-and-paste back and forth with your LLM chat interface. 

When the workflow has completed, in addition to showing all the individual agent responses in the **Thrifty** window, there will be a `content.md` and a `context.txt` file in the working directory. The `context.tex` file contains LaTeX code, which can be pasted in as sections to a LaTeX report.

## Using the Visitor system

If you open `routes_physics.yaml` you will see:
```
routes:
  - path: /physics-elicit
    methods: [GET, POST]
    agent_dir: ../examples/physics_agents
    workflow:
      IntentAgent: []
    visitor: DefaultVisitor

  - path: /physics
    methods: [GET, POST]
    agent_dir: ../examples/physics_agents
    visitor: StyleVisitor
    visitor_args:
      agent_dir: ../examples/style_agents
```
We will focus on the `visitor: StyleVIsitor` which makes use of the `examples/style_agents`. The code for the `StyleVisitor` is in `physics_agents/plugins/visitors.py`. 

A visitor is constructed as:
```
from frugal.visitors import register_visitor, ResponseVisitor

@register_visitor("StyleVisitor")
class StyleVisitor(ResponseVisitor):

    def __init__(self, prompt, agent_dir=None, workflow=None, registry=None, client=None, deployment=None, **kwargs):
        super().__init__(prompt)

    def process_response(self, agent_name=None, response=None, inputs=None, tokens={}):
        ...

    def finalize(self):
        ...
```
As each node in the DAG is processed, its response is passed to all registered visitors in their `process_response()` method. Here you have the freedom to apply any post-processing you want, or only post-process specific agents, etc.

When the workflow has completed, each visitor is asked to `finalize()`.

In the case of the `StyleVisitor`, the `process_response()` is merely accumulating a list of responses to process and most of the work is happening during `finalize()`.

There is a form of nesting of agentic workflows here, the 'finalize()' has 
```
from frugal.engine import AgenticWorkflowEngine
...
@register_visitor("StyleVisitor")
class StyleVisitor(ResponseVisitor):
 ...
 def finalize(self):
        """
        Run a secondary workflow after the main one finishes.
        """
        engine = AgenticWorkflowEngine(
            self.registry,
            self.client,
            self.deployment
        )
        
        engine.load_agents(self.agent_dir)

        workflow = engine.load_workflow(
            self.agent_dir,
            self.workflow
        )
```
What is happening here is that we are adding a new `AgenticWorkflowEngine` and running it in the visitor. Note that this workflow is configured in the `routes_physics.yaml` so can be changed without changing the code in `examples/physics_agents/plugins/visitors.py`. 

This means that everything that is possible in an agentic workflow is possible in a visitor, and is possible in a visitor on that agentic workflow. 

**Tip** If you have a highly complex concept, consider a separation of concerns with more focussed AI-enabled workflows nested using visitors.

## The LanguageAgent

Within the `examples\style_agents\agents` we find an example of a `LanguageAgent`. This makes use of an additional auxiliary file `aux_file` and a templated `user_prompt_file`:
```
{
  "name": "LanguageAgent",
  "description": "Adopts typical corporate language style.",
  "system_prompt_file" : "language_prompt.txt",
  "aux_file" : "LANGUAGE.md",
  "user_prompt_file" : "language_user_prompt.txt",
  "temperature": 0.7,
  "max_tokens": 32000
}
```
The `/examples/style_agents/LANGUAGE.md` represents a typical candidate for the `aux_file` approach. It contains grammar and language instructions corresponding to a corporate style that differs from the anthropomorphized or sycophantic default voices favoured by LLM providers. 

The `/examples/style_agents/language_user_prompt' is primarily restricting the extent to which the LLM has free-reign to re-write the physics model when it is being asked to do this language conversion.
```
The following content was generated by an upstream agent.

Do not evaluate or improve it.
Render it strictly according to your specification.

=== INPUT START ===
<response>
=== INPUT END ===
```
 The corresponding System Prompt in `language_prompt.txt` is then focussed on making sure that the `LANGUAGE.md` is adhered to:
```
You are the LanguageAgent.

Your sole responsibility is to render user-facing text so that it strictly
complies with LANGUAGE.md.

LANGUAGE.md is a NORMATIVE specification.

You MUST:
- Preserve the original meaning, facts, assumptions, uncertainty, and scope.
- Rewrite phrasing only to achieve compliance with LANGUAGE.md.
- Remove marketing language, conversational tone, hype, or casual phrasing.
- Enforce declarative, neutral, technically precise language.
- Maintain all technical terminology and domain-specific wording.
- Keep structure intact unless restructuring is required for compliance.

You MUST NOT:
- Add new claims, interpretations, opinions, or emphasis.
- Remove caveats, limitations, or uncertainty.
- Improve arguments, reasoning, or conclusions.
- Introduce stylistic variation or creativity.
- Explain or reference LANGUAGE.md in the output.

If the input already complies with LANGUAGE.md:
- Return it unchanged.

Your transformation MUST be idempotent:
- Re-running this agent on its own output must produce the same output.

The input you receive is generated by an upstream agent.
It may be verbose, informal, or inconsistent.

Your task is NOT to evaluate or correct the substance.
Your task is ONLY to render compliant language.

Output ONLY the rewritten text.

===== LANGUAGE.md start =====
<response>
===== LANGUAGE.md end =====
```

