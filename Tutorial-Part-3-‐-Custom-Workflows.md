# The Code Architect - Part 3 - Custom Workflows

We saw that the DAG creator in [Part 1](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-1-%E2%80%90-Generation-of-a-Plan) created a complete sketch of the workflow giving us lots of [agents and their routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing). Then in [Part 2](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-2-%E2%80%90-System-Prompts) we elaborated one agent, which is going to write software requirements for us. We could run the whole automation workflow, but most of the agents do not yet have system prompts defined. Instead we will create a custom workflow.

Copy `thrify\routes.yaml` to `thrifty\routes_testing.yaml` and open the file.

It will have a set of routes that full describe the workflows used by **Thrifty**
```
routes:
  - path: /dag
    methods: [GET, POST]
    agent_dir: ../examples/prompt_refiner
    workflow:
       DAGAgent : []
       ExtractAgent : [DAGAgent]
    visitor: DefaultVisitor

  - path: /prompt_creator
    methods: [GET, POST]
    agent_dir: ../examples/prompt_refiner
    workflow:
      CreateAgent : []
    visitor: DefaultVisitor

  - path: /critic
    methods: [GET, POST]
    agent_dir: ../examples/prompt_refiner
    workflow:
       CriticAgent : []
    visitor: DefaultVisitor

  - path: /updater
    methods: [GET, POST]
    agent_dir: ../examples/prompt_refiner
    workflow:
       UpdaterAgent : []
    visitor: DefaultVisitor

  - path: /automation
    methods: [GET, POST]
    agent_dir: ./automation
    visitor: DefaultVisitor
```

Compare the view in `localhost:5000` and the directory structure of `thrifty` to see how:
- `path:` points to an endpoint on `localhost:5000`
- `methods:` are the standard HTML methods for `GET` and `POST` 
- `agent_dir:` tells Thrifty where to find the agents for this endpoint
- `workflow:` describes a custom workflow that can override the default `config.json` in `agent_dir` **this is where we construct our test workflow**
- `visitor:` is a feature of **Thrifty** that we do not use in this tutorial but you can learn about in the {Physics Profiler example]().


Add a new path with the following (noting that your agent may be called something different that `RequirementExtractionAgent`):
```
  - path: /test
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementExtractionAgent : []
    visitor: DefaultVisitor
```

Save `thirfty\routes_testing.yaml`
Now restart Thrifty with
```
python -m app --config routes_testing.yaml
```
or 
```
python -m app --config routes_testing.yaml --use-failing-client
```
if you are running the tutorial without an API key from an LLM provider.

Now when you go to `localhost:5000` you will see the additional option to use the `test` workflow that you have just created.

Run the test workflow with a prompt (you can, of course, try any prompt you wish here):
```
A wellbore simulation modelling tool
```

**Tip** if you are running with `--use-failing-client` it can be good practice to open a second thread with the LLM for use when testing. This is because most online basic access systems (ChatGPT, Co-Pilot in Edge) store the chat thread and re-load it to prime the context. Here you have two contexts, one where you are building an agentic workflow and the other where you are running the agentic workflow to achieve some goal.

**Tip** You can use the output from this test to add the `Example (for calibration only, not to be reused verbatim)` section to your requirements agent.

In [Part 4](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-4-%E2%80%90-Creating-Agents-that-Receive-Upstream-Input) we will complete our Code Architect and explore improving system prompts using a Critic and Updater approach.
