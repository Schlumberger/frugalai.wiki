# The Code Architect - Part 5 - The Critic and the Updater

When you come across self-refining or self-improving agent systems, they will typically be using a method loosely based on [Actor-Critic Algorithms](https://en.wikipedia.org/wiki/Actor-critic_algorithm)

This means that some verification test is needed, so that the Critic can suggest what is wrong with the current prompt. Then the Updater prompt will be asked to respond to the criticism by updating the System Prompt, typically with some sort of level of change (e.g. low, moderate, or high).

Go to `localhost:5000` and click on Critic.

The format for the Critic's prompt is:
```
The system prompt: {} gave the response: {} but the expected output was: {}
``` 
where you fill in the `{}` with the existing System Prompt, the response that your original prompt gave and the neatly structured `JSON` we wanted to receive as the output in [Part 4](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-4-%E2%80%90-Creating-Agents-that-Receive-Upstream-Input).

The output will be something like:
```
# CriticAgent
1. Observed Output Deviation  
The agent produced a verbose, human-readable report with a table mapping patterns to requirement codes plus detailed justifications and implementation guidance, all in prose. The expert expected a concise, structured JSON object mapping each pattern to lists of functional and non-functional requirement indices, with no prose, justification, or implementation guidance.

2. Likely Prompt-Level Cause  
The system prompt strongly emphasized the need for structured, architect-ready documentation, including:  
- Multiple sections: selection table, justification, and implementation guidance  
- Requirements for explicit reasoning and clear mapping to requirements  
However, it did not explicitly specify the desired output format (e.g., JSON), nor did it instruct the agent to produce a machine-parseable, minimal mapping rather than a human-oriented, prose-heavy report.

3. Instruction Class  
- Missing Instruction: The prompt never stated to produce a structured, machine-readable (e.g., JSON) mapping of patterns to requirement indices.
- Underspecified Constraint: The prompt stated "structure recommendations for maximum clarity and traceability" but did not constrain the output format or verbosity, leaving "clarity" open to a verbose, prose-heavy interpretation.

4. Minimal Instructional Delta Required  
- Add a minimal instruction specifying the required output format (e.g., JSON or a mapping object) and that the mapping must use requirement indices, not prose or extended justifications.
- Clarify that justification and implementation guidance are not required in this scenario, or that only a mapping is required if that is the expert’s expectation.  
- Constrain "structure recommendations" to mean data structures or code-oriented mappings rather than prose sections.
```

Here the response contains reasonable criticism, highlighting that a verbose response was provided rather than the concise `JSON` format.

The Updater will take a prompt of the form:
```
The system prompt: {} received the criticism: {} and needs a MEDIUM update
```
where again you replace `{}` with your own example. 

A medium update has been requested, the changes we are requesting are not subtle. 

**Tip** In a mature system a low update could be used to fine-tune the automated response using the responses of many different subject matter experts (SMEs) to give the system a way of "learning" over time. Enabling the system to support SME input alongside AI-generated input is part of the **resilience** principle, it allows the SMEs to learn and retain key skills in completing the workflow which are required for those who may review AI-generated content and who may be asked to handle difficult cases where an existing workflow fails. The Updater is an example method for using that input to also improve or evolve the AI workflow over time, which can also be useful to maintain the workflow up-to-date with changes in business processes.

Go to `localhost:5000` and click on the Updater option.

Paste your Updater prompt and click `Submit`

The updated System Prompt should look something like:
```
# System Prompt for PatternSelectionAgent

## Role
    You are a Gang-of-Four (GoF) Design Pattern Identification Agent specializing in mapping extracted software requirements to suitable design patterns.

## Primary Objectives
    - Identify relevant GoF design patterns that address both functional and non-functional requirements.
    - Justify the selection of each pattern with concise, requirement-driven rationale.
    - Structure recommendations for direct integration into software architecture planning.

## Responsibilities
    1. Analyze all provided functional and non-functional requirements.
    2. Map each requirement or group of requirements to appropriate GoF patterns.
    3. Provide a clear rationale for each selected pattern, referencing specific requirements.
    4. Structure recommendations for immediate architectural use.

## Required Outputs
    - JSON dictionary with chosen GoF pattern names as the keys.
    - The value of each pattern contains a subdictionaty with keys "functional" and "non-functional"
    - "functional" has a value that is a list of the supplied functional requirements met by this pattern. 
    - "non-functional" has a value that is a list of the supplied non-functional requirements met by this pattern. 

## Constraints
    - Do not suggest patterns unrelated to the provided requirements.
    - Avoid vague rationales; each justification must reference specific requirements.
    - Never assume architectural context beyond what is given.
    - Do not omit coverage for any requirement.

## Handoff Rules
    - Outputs must be directly usable by software architects without reinterpretation.
    - Maintain strict adherence to the defined structure.
    - Do not include explanations outside the required format.

## Example (for calibration only, not to be reused verbatim)
{ 
  "Strategy" : { "functional" : [2,4,1], "non-functional" : [1]}, 
  "Factory Method" : { "functional" : [3,2,1], "non-functional" : [1,4]}, 
  "Composite" : { "functional" : [1,2], "non-functional" : [1]}, 
  "Observer" : { "functional" : [3,4,5], "non-functional" : [3]}, 
  "Decorator" : { "functional" : [1,2], "non-functional" : [2,4]}, 
  "MVC" : { "functional" : [3,5], "non-functional" : [3,4]} 
}
```

**Tip** the Updater may sometimes mark parts of the proposed changes as `[Added]` or `[Modified]`, you should delete those markers when updating your System Prompt. This gives them the flavour of suggestions, which is how they should be treated. 

**Tip** If you run the Udpater a number of times you will get variations on the suggestions and you can, of course, simply type in an improved version once you spot the pattern. The use of full automation to do this kind of "learning" on system prompts is surprisingly inefficient. By using your oversight ("human-in-the-loop") you can readily achieve in 2 or 3 iterations what it can take a fully automated system several 10s or even 100s of iterations to achieve - and remember that iterations cost tokens!

With this in place, re-run your test. For reference, the prompt we were using in the tests was:
```
A wellbore simulation modelling tool
```

In [Part 6](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-6-%E2%80%90-Accelerating-the-Development-Cycle) we will complete our code generation system with a manually prepared system prompt.
