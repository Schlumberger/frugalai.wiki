# VEHICLE 

The [Vehicle](https://github.com/vehicle-lang/vehicle/tree/dev) specification language is a high-level, functional language for writing mathematically-precise specifications for your neural networks.

There is an excellent [tutorial](https://vehicle-lang.github.io/tutorial/) to get started with Vehicle, which highlight its use for proving neural network robustness; property-driven training; and working with Interactive Theorem Provers (ITPs).

Start the **Thrifty** `examples/coding` using:
```
python -m app --config ../examples/coding/routes_coding.yaml
```

Use the `Classify` option to refine an initial prompt towards something suitable for neural network verification. For example:
```
verified emergency situation performance of an autonomous vehicle that uses a neural network controller
```
The `StrategyAgent` will initially suggest multiple clarifications that guide the choice towards formal verification (VEHICLE); or optimizing against multiple scenarios and objectives (pyMOO); or possibly action sequences for emergency response (PDDL).

An update to the prompt will clarify the classification:
```
verified emergency situation performance of an autonomous vehicle that uses a neural network controller.

Proving that the neural network controller always meets safety requirements.
```

This can then generate a suggested prompt for the Vehicle workflow (yours will likely differ):
```
Formalise and verify the safety requirements for an autonomous vehicle controlled by a neural network. Specify all safety properties to be proven, the operational scenarios (including emergency situations), and the details of the neural network architecture. Elicit any further information needed to construct a formal verification model and check that the controller always satisfies the defined requirements.
```

Now go back to `localhost:5000` and select the `Vehicle Elicit` option. 

Paste in the prompt and click `Submit`

Some back-and-forth with the `Vehicle Elicit` workflow will allow you to expand the prompt until that workflow is able to provide a proposed prompt for the Vehicle workflow itself.

Under testing the final prompt fo `Vehicle Elicit` was:
```
Formalise and verify the safety requirements for an autonomous vehicle controlled by a neural network. Specify all safety properties to be proven, the operational scenarios (including emergency situations), and the details of the neural network architecture. Elicit any further information needed to construct a formal verification model and check that the controller always satisfies the defined requirements.

Inputs: processed perception data; Outputs: high-level commands

The safety properties most critical for the autonomous vehicle controller are:
- Collision avoidance
- Maintaining safe distance
- Obeying traffic laws
- Robustness to perception errors
- Emergency braking

The neural network architecture is a feed-forward network

The operational scope is urban environments only

The result should be a summary of whether each property is satisfied or violated
```
This provided the following prompt for the `Vehicle` workflow:
```
Task:
Formalise and verify the safety requirements for an autonomous vehicle controller implemented as a feed-forward neural network. The verification must cover the controller's operation in urban environments, including normal and emergency scenarios.

Assumptions:
- The neural network architecture is feed-forward.
- The operational scope is limited to urban environments.
- Inputs to the controller are processed perception data.
- Outputs from the controller are high-level driving commands.
- Emergency situations are within scope.
- The controller operates under the assumption that perception data may contain errors.

Properties to be verified:
1. Collision avoidance: The controller must prevent collisions with other vehicles, pedestrians, and static obstacles.
2. Maintaining safe distance: The controller must ensure a safe following distance from other vehicles at all times.
3. Obeying traffic laws: The controller must adhere to all relevant urban traffic regulations (e.g., speed limits, traffic signals, right-of-way).
4. Robustness to perception errors: The controller must maintain safe operation even when perception inputs are partially incorrect or noisy.
5. Emergency braking: The controller must initiate appropriate emergency braking actions when necessary to avoid imminent hazards.

Operational Scenarios:
- Typical urban driving (including intersections, traffic signals, and congestion)
- Emergency situations (e.g., sudden obstacle appearance, system faults)
- Scenarios with imperfect perception data

Expected Output:
Provide a structured natural language summary indicating, for each specified safety property, whether the feed-forward neural network controller satisfies or violates the property in the operational scenarios described.
```

Return to `localhost:5000` and choose the `Vehicle` workflow. Paste in your prompt and click `Submit`

A file `VehicleAgent.vhl` is generated which is a starting point for the specification. Other steps in the workflow outline an approach to establish whether the specification aligns with the request.
<img width="372" height="861" alt="image" src="https://github.com/user-attachments/assets/55c8e6e4-c02c-4ae8-8f15-9e0c55691c6b" />

The steps in the process are:
- **SpecificationAgent** - converts a structured input prompt into a clear, modular, structured natural language specification of formal requirements.
- **NormalizationAgent** - Transforms a structured natural language specification into a canonical, unambiguous intermediate representation.
- **DisambiguationAgent** - Converts a normalized logical specification into a fully disambiguated, internally consistent logical specification.
- **FormalizationAgent** - Translates a fully disambiguated logical specification into a structured, VEHICLE-compatible intermediate representation.
- **VehicleAgent** - Translates a Vehicle-compatible intermediate representation into Vehicle code.
- **PrevalidAgent** - Takes artifacts generated across the pipeline and produces a structured, aligned validation package that is optimized for consistency checking.
- **ValidationAgent** - Verifies that the final VEHICLE program correctly encodes the original intent.

**Work in progress** Like all the [`coding`](https://github.com/Schlumberger/frugalai/tree/main/examples/coding) examples, this is an on-going development effort where we welome participation.