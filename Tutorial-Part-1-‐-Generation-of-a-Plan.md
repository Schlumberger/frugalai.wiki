# The Code Architect - Part 1 - Generation of a Plan

In this first tutorial we will use **thrifty** to build a python code architect that applies the well-known [Design Patterns](https://en.wikipedia.org/wiki/Design_Patterns) approach and generates tracer code as advocated in the [Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/). 

If you haven't already, begin by cloning the `frugalai` repository, and for convenience you can install the frugal module via `pip install frugalai`
or build and install the python wheel yourself from the code.

If you are using an LLM client, such as `azureopenai` see the information on [attaching to LLM clients](https://github.com/Schlumberger/frugalai/wiki/Clients)
If not, then open your favourite LLM assistant and use the `--use-failing-client` option.

An example of the system created through this tutorial is available in [`software_architect_agents`](https://github.com/Schlumberger/frugalai/tree/main/examples/software_architect_agents)
The result from running this tutorial will differ because LLMs are stochastic and your own decisions will guide the outcome.

## The Thrifty Interface

In a command window, navigate to the `frugalai\thrifty` directory.
If this is the first use, make sure the supporting modules are installed by running `python -m pip install -r requirements.txt`

Start thrifty using `python -m app` or `python -m app --use-failing-client` if you are not using a backend LLM.

Open `localhost:5000` in your favourite browser.

The interface shows a number of links, each accompanied by a sublink to a graph. The bottom pair are empty, so if you click on `Automation` you will get a server error, and if you click on `Graph of Automation` you will get a message `Automation not found in ROUTES. No graph page created.` Once you have completed the first steps of this tutorial, your creation will appear here.


Click on `Graph of Dag` and it opens a box-and-arrows picture. Each box is an agent that will complete a task and the arrow shows the communication routing. So in this case a `DAGAgent` will operate on your initial prompt, and the `ExtractAgent` will work on the output of the `DAGAgent`.

**What is a DAG?** A directed acyclic graph (DAG) has no loops. This means that information flows in the direction of the arrows and, importantly, has a well-defined start and end. By deciding that we will only run workflows that are DAGs we avoid the [Halting Problem](https://en.wikipedia.org/wiki/Halting_problem). The `DAGAgent`, then, generates a possible graph of agents and their interactions that will meet the requested prompt. There are richer computational structures for which termination can be established; see [Ara et al. (2025)](https://arxiv.org/abs/2312.00429) for methods. The **frugal** requirement is that an agentic system be restricted to computation graphs that have estimable costs.

**Tip** In some vendor systems you provide a list of "skills" and their agent will generate the order in which to run them. If not carefully controlled this can result in a loop where the same tasks are being done over and over, which is potentially expensive! By making sure you always have a DAG for the computation graph, you are doing one of the most important things you can do to be **frugal** because repeatable workflows allow controlled costs.

The `DAGAgent` is generating suggestions as to both what agents we should build and also the order in which we should then run them. If we had all the agents already, and knew which inputs they need and which outputs they generate, we could instead use [AI Planning](https://planning.wiki/guide) which has the advantage of being sound (if it finds a plan, that plan does meet the goal) and complete (if a valid plan exists it will eventually find it). 

**Key Point** Each agent in this system will do a single specialized task. This might be called a "skill" in a system where the agent selects between skills and one or more get applied. We recommend always generating the DAG, whether for a fixed workflow like we are here, or by using [AI Planning](https://planning.wiki/guide). If you are using a system that does not support [AI Planning](https://planning.wiki/guide), a weaker alternative is to run in "Plan Mode" first so that you can estimate the compute cost.

Hit the back-button on your browser and click on the Dag link.

This opens the prompt page, with a textbox for your to enter your prompt, 
```
A workflow that uses Gang-of-Four software patterns to create an object-oriented python code
```
and click `Submit`

If you are not using a backend LLM, when you click `Submit` you will see a page called **Human Input Required** indicating that no LLM-generated response was found. Usefully this lets you see the complete **System Prompt** and **User Prompt**. Simply copy and paste all the text below **Input:** into your favourite LLM and check the response. 

Copy just the JSON code from the LLM's response and paste it into the text box in **thrifty** and click 'Submit'

The page now shows the full workflow completion, the **ExtractAgent** completed even though there was no LLM! If you examine the output you will see that the **ExtractAgent** output is also a JSON and a reduced form from the output of the **DagAgent**. If you inspect your directory structure you will find that a new directory has been inserted call `automation` and it will have the substructure:
```
automation
 |- agents
 |     |- MyThing_agent.json
 |     |- MyThing_prompt.txt
 |- config,json
```
The `agents` directory contains pairs of JSON and text files, the JSON files carry descriptions and default information about how an LLM can treat the task. The text files just have a title but will soon contain your System Prompts.

Meanwhile the `config.json` carries the DAG structure. 

So everything proposed by the **DAGAgent** was created on your local device by the **ExtractAgent**. Here a number of our principles are a play:
- **Frugal** – we can readily and repeatably post-process JSON format information in python, so there is no need to spend tokens asking an LLM to do the task.
- **Secure** – an agent has access to your device but only in a limited specific way. There is no way for another agent to supply information that would cause this agent to perform other unwanted actions.
- **Independent** – right-sizing the choice of LLM for every task
- **Hybrid** - non-LLM-based agents interacting directly with LLM-based agents.

See [ExtractAgent](https://github.com/Schlumberger/frugalai/wiki/No-Token-Agents) for more details on how a "no-token" agent can be constructed. 

Return to `localhost:5000` and click on the `Graph of Automation` to see the proposed [agents and routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing).

In [Part 2](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-2-%E2%80%90-System-Prompts) we will add some functionality to those tasks.