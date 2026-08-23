# MiniZINC - Constraint Modelling Language

[MiniZINC](https://www.minizinc.org/) is a high-level constraint modelling language that allows you to easily express and solve discrete optimization problems. It has an IDE that can be installed locally, which gives access to multiple different constraint solvers, with the option to install more.

The workflow for creating an initial MiniZINC program follows 3 steps in the **Thrifty** [`examples/coding`](https://github.com/Schlumberger/frugalai/tree/main/examples/coding) system. 

Start **Thrifty** using:
```
python -m app --config ../examples/coding/routes_coding.yaml
```
First use the `Classify` option and use the proposed follow-up questions to guide you towards a MiniZINC project. 

A test prompt that will immediately favour MiniZINC is something like:
```
A sudoku solver
```

With the initial prompt refined, next use the `Scope Minizinc` option. 

**Tip** Modelling for formal AI methods requires information, so the scoping step allows the use of the LLM as a chatbot to gather the required information from the user. If targeting your own formal AI approach, consider implementing a scoping step in addition to the code generation workflow.

Typically it will take several refinements to establish a prompt that is well-specified for the MiniZINC code builder.

Once you have one, go into the `Minizinc` section and paste your prompt.

The MiniZINC workflow is:
<img width="506" height="857" alt="image" src="https://github.com/user-attachments/assets/de3f7c20-f570-4897-b024-9e8d67757c4b" />

This is quite linear, and seems less complex than the current [PDDL]() workflow, for example.

The steps are:
- **InvariantGeneratorAgent** - Given structured input about a domain, creates a Generator Semantic Specification (GSS). This is to encourage abstraction.
- **GSS2CSPAgent** - From a Generator Semantic Specification (GSS) in YAML to a fully specified constraint program (CSP). A formal mapping to constraint program form.
- **MiniZINCAgent** - converting the constraint program to MiniZINC code.

A [visitor](https://github.com/Schlumberger/frugalai/wiki/Using-Visitors) is used to write out `MiniZINCAgent.mzn` which can be directly read into the MiniZINC IDE for testing and further development.

