# The Code Architect - Part 4 - Creating Agents that Receive Upstream Input

When we created the System Prompt for the `RequirementExtractionAgent` it was the root of the DAG and so the only input was the user's prompt. Now that we are going deeper into the computation graph will have the output from upstream agents as well. 

Often the intermediate outputs are not intended for the subject matter expert; so we can be more concise and use structured formats such as `JSON` to encourage compact outputs that have roughly the same token-count each time (meeting our **frugal** requirement).

In our [routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing), the next step is either a `PatternSelectionAgent`or a `ClassDesignAgent`. It actually makes no sense to separate branches in this way  as our goal of using [standard architectural patterns](https://en.wikipedia.org/wiki/Design_Patterns) means that our class structure will follow from the choice of design patterns.

In the `automation\agents` directory see whether your initial DAG created a `PatternSelectionAgent`, if not you can create one by copying and renaming one of the existing `*_agent.json` `*_prompt.txt` pairs.

From `localhost:5000` open the Prompt Creator.

This time the prompt should contain both the instructions and the example input (which you can copy from the previous [test of the RequirementExtractionAgent](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows)).

```
The PatternSelectionAgent identifies appropriate Gang-of-Four design patterns based on the structured requirements based on input like:
...
```
where you add the example output from the previous test to replace the `...`

**Tip** Use a text editor when preparing these longer prompts, so you can both store them (e.g. if you want to create variations on them) and can cut-and-paste them into the **Thrifty** interface.

Paste the proposed system prompt into the file `automation\agents\PatternSelection_prompt.txt` and add this as a downstream agent by updating the `routes_testing.yaml`:

```  - path: /testing
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementsAgent : []
       PatternSelectionAgent : [RequirementsAgent]
    visitor: DefaultVisitor
```

Then restart **Thrifty** to pick up the changes to the `routes_testing.yaml` and run the [test workflow again](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows). For our example we were using:
```
A wellbore simulation modelling tool
```

This time the `RequirementExtractionAgent` will run and pass the requirements to the `PatternSelectionAgent`.

The output from the `PatternSelectionAgent` is currently in 3 sections and tabular
```
# PatternSelectionAgent
**Pattern Selection Table**

| GoF Pattern         | Mapped Requirement / Challenge                                        |
|---------------------|-----------------------------------------------------------------------|
| Strategy            | Modeling various simulation algorithms/scenarios (FR2, FR4, NF1, NF3) |
| Builder             | Inputting and constructing wellbore objects from parameters (FR3)     |
| Factory Method      | Creating wellbore or simulation components based on input (FR2, FR3)  |
| Composite           | Handling scalable wellbore structures/components (NF3, FR2)           |
| Observer            | Updating display of simulation results (FR5, Clarification 3)         |
| Decorator           | Extending wellbore properties or simulation features (NF2)            |

---

**Justification Section**

1. **Strategy**  
   - *Mapped to:* Modeling various simulation algorithms/scenarios (FR2, FR4, NF1, NF3)  
   - *Rationale:* Supports interchangeable simulation logic for different wellbore scenarios, ensuring accuracy and scalability by allowing new algorithms to be added without affecting the core system.

2. **Builder**  
   - *Mapped to:* Inputting and constructing wellbore objects from parameters (FR3)  
   - *Rationale:* Facilitates creation of complex wellbore objects from user-input parameters, improving maintainability and clarity in object construction.

3. **Factory Method**  
   - *Mapped to:* Creating wellbore or simulation components based on input (FR2, FR3)  
   - *Rationale:* Enables instantiation of wellbore or simulation types based on user input, supporting extensibility and maintainability for future scenarios or parameter sets.

4. **Composite**  
   - *Mapped to:* Handling scalable wellbore structures/components (NF3, FR2)  
   - *Rationale:* Allows wellbore structures to be composed of smaller, scalable components (e.g., segments, layers), addressing the need to handle different sizes and complexities.

5. **Observer**  
   - *Mapped to:* Updating display of simulation results (FR5, Clarification 3)  
   - *Rationale:* Ensures that presentation components (tables, charts, graphics) are updated when simulation results change, promoting decoupling and maintainability.

6. **Decorator**  
   - *Mapped to:* Extending wellbore properties or simulation features (NF2)  
   - *Rationale:* Allows dynamic addition of new features (e.g., additional properties or calculations) to wellbore objects without modifying their core structure, supporting maintainability and future extensions.

---

**Implementation Guidance**

1. **Strategy**  
   - Define an interface for simulation algorithms. Implement concrete strategies for each scenario (e.g., temperature, pressure, flow). Allow the simulation engine to select and use strategies based on user scenario selection.

2. **Builder**  
   - Implement a Builder class to construct wellbore objects step-by-step from user parameters. The Builder manages the assembly of complex objects (dimensions, fluids, pressures) in a clear, maintainable way.

3. **Factory Method**  
   - Use Factory Methods to instantiate wellbore types or simulation components depending on parameter input or scenario selection. This supports extensibility as new types can be added with minimal code changes.

4. **Composite**  
   - Model wellbore structures as composites (e.g., a wellbore made up of segments/layers). Each component implements a common interface, allowing recursive operations and scalable structuring.

5. **Observer**  
   - Implement the Observer pattern so that display modules (tables, charts, graphics) subscribe to simulation result changes. Upon update, all observers refresh their presentation automatically.

6. **Decorator**  
   - Use Decorators to enhance wellbore objects with additional properties or calculations (e.g., structural integrity checks, special fluid properties), supporting easy extension and maintainability.

---

**For System Architects:**  
Integrate each pattern as outlined, ensuring clear separation of concerns and facilitating future scalability and maintainability. Each pattern directly addresses specific requirements and challenges, forming a robust foundation for the wellbore simulation modelling tool.
```

But here we only really need to know which patterns are chosen and which requirements are met by that choice. So the table at the top is only part we need, and we could summarize it in `JSON` likw:
```
{
  "Strategy" : { "functional" : [2,4], "non-functional" : [1,3] },
  "Builder"  : { "functional" : [3]},
  "Factory"  : { "functional" : [2,3]},
  "Composite" : { "functional" : [2], "non-functional" : [3] },
  "Observer" :  { "functional" : [5] },
  "Decorator" : { "non-functional" : [2] }
}
```

In [Part 5](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-5-%E2%80%90-The-Critic-and-the-Updater) we will use the Critic and the Updater to improve the System Prompt for the `PatternSelectionAgent`.
