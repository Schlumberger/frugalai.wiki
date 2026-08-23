# Coding for Formal AI

Most agentic coding systems focus on general purpose imperative languages such as Python, Java, and C++.

As AI-enabled workflows become more common, however, there is a growing need for agentic coding systems that formalize problems into domain-specific representations.

The `examples/coding` provides:
- [Coding for constraints (MiniZinc)](https://github.com/Schlumberger/frugalai/wiki/MniiZIINC)
- [Coding for Planning (PDDL)](https://github.com/Schlumberger/frugalai/wiki/PDDL)
- [Coding for Multi-Objective Optimization (pyMOO)](https://github.com/Schlumberger/frugalai/wiki/pyMOO)
- [Coding for Knowledge Graphs (Semantic Web)](https://github.com/Schlumberger/frugalai/wiki/Semantic-Web)
- [Coding for Formal Verification (VEHICLE)](https://github.com/Schlumberger/frugalai/wiki/Vehicle)

Start by running 
```
python -m app --config ../examples/coding/routes_coding.yaml
```
The top option, Classify, is a back-and-forth chatbot to assist in figuring out which type of problem you have. 

Click on Classify and try the prompt:
```
automate a geothermal drilling operation
```
If the `StrategyAgent` cannot immediately determine which sort of problem is meant, it will offer multiple choice questions to help in clarifying the prompt.

For example, in testing we got the response:
```
Context

You want to automate a geothermal drilling operation. It is unclear whether your focus is on planning sequences of drilling actions, optimising operational efficiency, verifying safety requirements, or modelling the entities involved.

### Clarification Questions

**Which best describes your primary goal?**
  A. Generate a sequence of actions for the drilling process (PDDL)
  B. Optimise drilling parameters for efficiency or cost (pyMOO)
  C. Verify that operational safety requirements are always met (VEHICLE)
  D. Model the relationships between equipment, resources, and sites (Semantic Web)
  E. Allocate resources and schedule tasks subject to constraints (MiniZinc)

**Are you interested in:**
  A. Achieving a desired end state through planned actions (PDDL)
  B. Ensuring compliance with safety-critical requirements (VEHICLE)
```
Let's assume we want to generate the sequence of actions to complete the drilling process, so we update the prompt to:
```
automate a geothermal drilling operation by generating a sequence of actions for the drilling process so we can achieve a desired end state through planned actions.
```
This prompt should now be aligned with using PDDL.

The output this time, suggests the use of PDDL and provides an initial user prompt suggestion that we can try:
```
## Suggested User Prompt

Please specify the initial state, desired end state, and define the available actions for automating a geothermal drilling operation. The goal is to generate a sequential plan of actions that transitions the drilling process from the initial state to the desired end state. Describe any relevant preconditions, effects, and constraints for each action involved in the drilling workflow.

## Selected Formalism

PDDL

## Routing Justification

The problem requires sequential planning by generating a sequence of actions to achieve a specified end state, which aligns with PDDL's action-based planning and state transition modeling.

## Readiness Statement

The problem has been classified and routed to the appropriate formal-specification agent.
```
Go back to `localhost:5000` and this time choose ["PDDL"](https://github.com/Schlumberger/frugalai/wiki/PDDL) and enter the suggested prompt.
 
