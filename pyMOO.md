# pyMOO - Multi-Objective Optimization

[pymoo](https://pypi.org/project/pymoo/) gives access to a number of multiobjective optimization algorithms. 

The creation of a suitable prompt for the `pymoo` workflow is similar to that for [`MiniZINC`]().

Start **Thrifty** with the `examples/coding` configuration:
```
python -m app --config ../examples/coding/routes_coding.yaml
```
First use the `Classify` option to clarify your initial prompt towards being suitable for a multi-objective solver.

Then use the `Scope Pymoo` option to further expand on details such as variables and constraints.

**Tip** One possible benefit of using LLMs is to support subject matter experts (SMEs) in clarifying their thinking about how to model their problem and the compromises required to focus on a solution.

Once you have a prompt that is suitable for the pymoo workflow, you can use it in the `Pymoo` workflow.
<img width="982" height="628" alt="image" src="https://github.com/user-attachments/assets/74ba396a-97eb-415a-9898-e07ea831a2b2" />

