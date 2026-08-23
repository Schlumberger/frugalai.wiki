# Planning Domain Definition Language (PDDL)

PDDL is a standard language used in AI planning to describe a problem that an automated planner can solve. The [Planning.Wiki](https://planning.wiki/) is a great starting point and contains many useful reasources.

There is a [plug-in for VSCode](https://marketplace.visualstudio.com/items?itemName=jan-dolejsi.pddl) that can support the devlopment of planning solutions. For local use, the python module [pyperplan](https://pypi.org/project/pyperplan/); for online testing there is [editor.planning](https://editor.planning.domains/#); and [PPDL4J](http://pddl4j.imag.fr) offers a Java-based option.

In the [`examples\coding`](https://github.com/Schlumberger/frugalai/tree/main/examples/coding) example, a PDDL workflow has been created. 
The graph for the process is:
<img width="786" height="860" alt="image" src="https://github.com/user-attachments/assets/02693291-ce49-4f18-b766-16c614262196" />

To test, if you start **Thrifty** with:
```
python -m app --config ../examples/coding/routes_coding.yaml
```
Then use the `Classify` option, guided by the follow-up questions, to develop a planning prompt. 

Use that prompt in the `Pddl` option.

The **ProblemInstanceAgent** and **DomainOptimizationAgent** result in `ProblemInstaneAgent.pddl` and `DomainOptimizationAgent.pddl` files respectively that can be run in a Planner or loaded into VS Code for use with the [plug-in for VSCode](https://marketplace.visualstudio.com/items?itemName=jan-dolejsi.pddl).

**Work in Progress** As with all the `example\coding` cases, this is an active area of development. Improving on the LLM-based generation of PDDL is an active area of interest, you are welcome to use this example as a starting point for your own investigations. 