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
We will focus on the `visitor: StyleVIsitor` which makes use of the `examples/style_agents`. The code for the `StyleVisitor` is in `physics_agents/plugins/visitors.py`. A visitor is constructed as:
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
