# Semantic Web

There are a lot of good introductions to [Semantic Web](https://www.w3.org/2001/sw/wiki/Main_Page). For this example one approach has been taken, however, as is also true in the other coding examples to a greater or lesser extent, there is no universally agreed process for developing a Semantic Web representation of a subject.

We recommend at least authoring an overview of several paragraphs when seeding the Semantic Web workflow.

Start the `examples/coding` in **Thrifty** using:
```
python -m app --config ../examples/coding/routes_coding.yaml
``` 

Go into the Semantic Web option and paste your subject overview into the prompt, then click `Submit`

<img width="1018" height="856" alt="image" src="https://github.com/user-attachments/assets/3cfa1cf0-244a-45f0-9628-6a8f9c08ee48" />

The Semantic Web agents each have distinct functionality:
- **AssertionAgent** - Generates and validates atomic Aristotelian sentences to describe concepts with clarity and logical correctness.
- **CanonicalizationAgent** - Extracts, normalizes, and canonicalizes all terms appearing in the form [[A]], [[B]], and [[C]] across a set of input sentences and questions.
- **IdentityResolutionAgent** - Ensures that each term refers to one and only one concept, and that each concept is uniquely and consistently represented.
- **TaxonomyAgent** - Builds a strict, logically consistent taxonomy.
- **ExtractionAgent** - Transforms implicit defining characteristics ([[C]] clauses from Aristotelian sentences) into explicit ontology properties.
- **ConsistencyAgent** - Ensures that an ontology is logically consistent, contradiction-free, and compatible with OWL reasoning.
- **AxiomAgent** - Transforms semantic knowledge (assertions, taxonomy, and properties) into explicit logical axioms suitable for OWL reasoning.
- **CQAgent** - Generates competency questions that test whether an ontology can answer meaningful, real-world, concept-based questions.
- **SHACLAgent** - Generates SHACL shapes that enforce data conformance to an ontology.
- **gUFOSerializationAgent** - Converts a fully defined semantic model into deployable gUFO ontology format.
- **SPARQLAgent** - Produces a system prompt for a prompt-to-SPARQL agent.

Here there are some design choices. For example, the writing of Aristotelian sentences is one approach to try to provide a clean bridge between human authored text to an ontology; alternative such as defining competency questions, or using box-and-arrows diagrams or hierarchical entity-relationship modelling are all valid choices.

The alignment with an upper ontology is deferred until the **gUFOSerializationAgent**. 

Finally the **SPARQLAgent** is designing a System Prompt under the assumption that an LLM-to-SPARQL chatbot access to the knowledge structures is going to form part of the deploymnent.

**Tip** When authoring additional coding agents, always consider the process of the Subject Matter Expert (SME) that performs the role today. If the agentic graph does not reflect the SME's process, it should be questioned in depth and often adjusted to suit. In areas where SMEs take different approaches the automation of LLM-enabled workflows can be used to elaborate from an initial prompt across these different approaches. 

**Tip** In most workflows there are many microdecisions relying on the SME retaining and further developing their own skills (e.g. in generating Aristotelian sentences), so consider how [resilience](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-9-%E2%80%90-The-Ironies-of-Automation) will be implemented for your workflow.

