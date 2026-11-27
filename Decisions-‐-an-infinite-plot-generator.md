# Decisions and `HumanInputRequired`

The [Plot](https://github.com/Schlumberger/frugalai/tree/main/examples/plot) example is used throughout this section. Here we mean plot as in story, and the example implements an infinite story-line generator where every twist in the story is selected by choosing between options based on Georges Polti's [36 Dramatic Situations](https://en.wikipedia.org/wiki/The_Thirty-Six_Dramatic_Situations). The user also decides whether to add another twist to the story or try to resolve an ending. The initial prompt can be vague, for example `an archeologist makes a discovery`. You are encouraged to try the example alongside reading the article to get a complete picture of the concepts being employed.

**Note:** Human interruption is treated as an exception to automation. So when using this feature you need to use the `--use-resumable-registry` commandline option for Thrifty. 

## Decisions
Decisions, as defined here, are made by humans. They are subjective and involve consideration of trade-offs. 

In [Agents and Routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing) there is an example of a Directed Acyclic Graph (DAG) of purely software "agents" interacting by message passing; and in [the tutorial](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-1-%E2%80%90-Generation-of-a-Plan) we discuss why we always want a DAG for our LLM workflows to avoid the [Halting Problem](https://en.wikipedia.org/wiki/Halting_problem). This means that any itertive loops must be unrolled ahead of letting the workflow loose to consume tokens, because accidentally coming across an inifinite loop can be very expensive. 

Here we will look at two interesting situations that a fully automated workflow cannot handle:
1. An agent can generate examples but a human decision maker is needed to select a preference.
2. An iterative scheme may have sufficiently resolved the problem, or it may not, a human decision maker is needed to judge sufficiency and loop again or move the result on to a new chain.

### An agent can generate examples but human decision maker is needed to select a preference

Custom Agents can throw an exception, the `HumanInputRequired` exception, and this will be passed up to the top level.
In the [https://github.com/Schlumberger/frugalai/blob/main/examples/plot/plugins/agents.py](https://github.com/Schlumberger/frugalai/blob/main/examples/plot/plugins/agents.py) example we have:
```
class DramaticSituationSelectionAgent(BaseAgent):

    def prompt(self, user_prompt: str):

        data = json.loads(user_prompt)

        raise HumanInputRequired({
            "type": "single_select_table",
            "title": "Choose Next Story Direction",
            "paragraph": data["paragraph"],
            "columns": [
                "Dramatic Situation",
                "Description",
                "score"
            ],
            "rows": data["decision_branch_table"]
        })
```
The input `user_prompt`comes from an upstream agent and is passed through with minimal processing into a `HumanInputRequired` exception, that is handled in the Thrifty [`app.py`](https://github.com/Schlumberger/frugalai/blob/main/thrifty/app.py) via the same `registry.interrupt` mechanism used by the [resilient registry](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-9-%E2%80%90-The-Ironies-of-Automation). 

In [`app.py`](https://github.com/Schlumberger/frugalai/blob/main/thrifty/app.py) an example implementation detects that the 1registry.interrupt` reason is `"ui"` and offers simple implementations for rendering the paragraph and radio-button table:
```
def render_ui_interrupt(interrupt):
    ui = interrupt["ui_spec"]
    ui_type = ui.get("type")
    if ui_type == "textarea":
        return render_textarea_interrupt(interrupt)

    if ui_type == "single_select_table":
        return render_single_select_table(interrupt)

    return f"""
    <h2>Unknown UI Type</h2>
    <pre>{json.dumps(ui, indent=4)}</pre>
    """
```
This is sufficient to demonstrate how a user decision point can be accommodated in the middle of a DAG, and by keeping this handled as an exception (from the perspective of the agent code it is an exception because the "agent" is "autonomous"), the implementation via a custom non-LLM agent and rendering by the host app leave the human interaction completely external to the Frugal library.

### Routing decisions

To enable these, Frugal treats the DAGs as partial plans. An extra section in the YAML then maps each DAG's `path` across steps where a `step` has `options` that represent the user's choices.

For example in [https://github.com/Schlumberger/frugalai/blob/main/examples/plot/plot_routes.yaml](https://github.com/Schlumberger/frugalai/blob/main/examples/plot/plot_routes.yaml)
```
decisions:
  - step: /begin_story
    options:
      Continue:
        path : /middle_story

  - step: /middle_story
    question: What next?
    options:
      Continue:
        path : /middle_story
      End:
        path : /end_story
``` 
Again the implementation is delegated to the app level, so in Thrifty a minimal implementation simply renders buttons with the names of the options.

The changes to the original `routes:` are minimal, in order to support `decisions:` the DAGs need to be able to persist output which is handled by locally routing into variables that a `path:` `produces:` and these variables can then be consumed at the top of a DAG. For example:
```
routes:
  - path: /begin_story
    methods: [GET, POST]
    agent_dir: ../examples/plot
    workflow:
      PremiseInterpretationAgent : [] 
    visitor: DefaultVisitor
    produces : 
      story_state : PremiseInterpretationAgent

  - path: /middle_story
    methods: [GET, POST]
    agent_dir: ../examples/plot
    workflow:
      IngestAgent : [story_state]
      PoltiSituationAgent : [ IngestAgent ]
      DramaticSituationSelectionAgent : [PoltiSituationAgent]
      SituationTransitionAgent : [IngestAgent, DramaticSituationSelectionAgent]
      ResolutionAssessmentAgent : [IngestAgent, SituationTransitionAgent]
    visitor: DefaultVisitor
    produces : 
      story_state : SituationTransitionAgent

  - path: /end_story
    methods: [GET, POST]
    agent_dir: ../examples/plot
    workflow:
      EndingAgent : [story_state]
    visitor: DefaultVisitor
```
Here the variable `story_state` can be produced by the path `/begin_story` and by the path `/middle_story`. It is consumed by either the `IngestAgent` in the `/middle_story' or by the `EndingAgent` in the `/end_story`.

**Note:** in the Thrifty reference implementation we do not support the use of the 'produces' output from a DAG other than as an entry-point to a subsequent DAG. The minimal no-token agent is illustrated by `IngestAgent` from the [example/plot/plugins/agents.py](https://github.com/Schlumberger/frugalai/blob/main/examples/plot/plugins/agents.py):
```
class IngestAgent(BaseAgent):
    def prompt(self, user_prompt : str):
        return user_prompt
```
In your own implementations you may want to restrict this further by taking a copy of `user_prompt` rather than passing it through, so that DAGs cannot alter externally provided input.

## Summary of the philosophy

A DAG represents a partially ordered plan or plan-fragment, it is designed to execute automaatically end-to-end. Sometimes an individual task requires a human decision and it may not make sense to host it externally, for example having the human provide the response because the LLM-failed or because it is important that the person responsible for the workflow knows how a specific task works (the "stick-and-rudder" skills retention). In each case this is an exception to full automation, so a task raises an exception.

When chaining together the partial plans, there can be a human intervention to select one branch or another. These are captured in the YAML as `decisions:` In the reference [Thrifty app](https://github.com/Schlumberger/frugalai/blob/main/thrifty/app.py) the user sees simple buttons that allow them to choose which branch to take next. 