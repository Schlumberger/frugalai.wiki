# The Code Architect - Part 8 - Packaging for Deployment

The industry does not yet have a standard for packaging and deploying agents, but [Agent Plugins](https://agent-plugins.org/) is a start. Now you have developed the Code Architect example, could you create an AI-enabled workflow that repackaged **Thrifty** creations? (Why not try - and maybe share your success in the [`examples`](https://github.com/Schlumberger/frugalai/tree/main/examples)).

We will show how to package your example so that you can deploy using **Thrifty**.

Firstly the `thrifty/automation` directory is going to be overwritten by your next creation, so rename it to something that reflects your application like `thrifty/my_great_app`

Next, you want your subject matter experts (SMEs) to be able to generate useful code architectures based on sound principles, but you don't necessarily want them changing the AI-enabled workflow, so you want a custom `routes.yaml` containing only the path to your endpoint:
```
routes:
  - path: /Coding_Architect
    methods: [GET, POST]
    agent_dir: ./my_great_app
    workflow:
       RequirementsAgent : []
       PatternSelectionAgent : [RequirementsAgent]
       ClassDesignAgent : [RequirementsAgent, PatternSelectionAgent]
       CodeGenerationAgent : [ClassDesignAgent]
    visitor: DefaultVisitor
```
Instead of having the `workflow` defined in the YAML, you could update the `config.json` in your `my_great_app` directory. 

To avoid clutter, you can delete all the unused `*_agent.json` and `*_prompt.txt` files. These were merely suggestions generated pseudo-randomly by the LLM in [Part 1]() and if they are unused at this point then they are not needed.

In [`examples/software_architect_agents`](https://github.com/Schlumberger/frugalai/tree/main/examples/software_architect_agents) we have left the clutter from the test run of the tutorial, so you can get an idea of a "normal" level of clutter that an agentic system might create. This will also give you an appreciation for the role of the SME in guiding what, at first glance, can give the impression of a fully automated approach.

**Tip** De-cluttering the workflow is good practice. When working with enterprise grade agentic systems, there will be a level of unused clutter that builds up as "skills" or "agents". This is normal because the LLM is stochastically generating stuff and you as the SME need to decide what is irrelevant or duplicating.

You can then zip the directory structure:
```
thrifty
  |---- app.py
  |---- /static
  |---- /templates
  |---- /my_great_app
  |---- routes.yaml
  |---- requirements.txt
```
or you can use a tool like [pyinstaller](https://pypi.org/project/pyinstaller/) to create an executable. Note you will need to pay attention to the way paths are handled - see [how pyinstaller uses __file__](https://pyinstaller.org/en/stable/runtime-information.html#using-file).

If you now start **Thrifty** with your revised `routes.yaml` you will see that it shows only your AI-enabled workflow as an option.

This would be great if all software architecture problems could be solved automatically, but we know that is not the case. Any AI-enabled workflow needs **resilience**, to train and retain the skills of the SME. In our example this is so that they are making informed reviews of generated code, and have sufficient working knowledge of Software Design Patterns to be able to step in and make design choices in cases where the LLM fails.

This is part of the [Ironies of Automation](https://en.wikipedia.org/wiki/Ironies_of_Automation) and in [Part 9](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-9-%E2%80%90-The-Ironies-of-Automation) we explore some basic approaches to the problem.