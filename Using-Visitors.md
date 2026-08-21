# Using the Visitor system

The [Physics example]() makes use of visitors to control the language style and the LaTeX formatting of the output, this is achieved by enabling a separate AI-enabled workflow to operate on the responses of the first workflow.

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
