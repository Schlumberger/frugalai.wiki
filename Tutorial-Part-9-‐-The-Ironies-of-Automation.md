# The Code Architect - Part 9 - The Ironies of Automation

In [Part 8](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-8-%E2%80%90-Packaging-for-Deployment) our code was finished and packaged for our subject matter experts (SMEs) to start using.

Unfortunately this exposes us to the [Ironies of Automation](https://en.wikipedia.org/wiki/Ironies_of_Automation).

For example, a software architect working with an SME will typically:
1. Interview the SME and possibly other stakeholders
2. Discover contradictions
3. Identify hidden assumptions
4. Negotiate trade-offs
5. Challenge vague requirements

A software architect, over time, may provide reviews that are recognition-based like:
```
The AI usually chooses Strategy here.
```
Rather than reasoning-based:
```
What forces Strategy to be the right choice here?
```

Important design questions
```
Why was this decision made?
What was this pattern selected?
Which assumptions failed?
```
can be lost when most of the time the AI generates an architecture that works. 

The architect is then left with:
- cascading failures
- race conditions
- emergent coupling
- unexpected scaling collapse

This is the **handover problem** where the architect requires a deep causal understanding to diagnose the issue, but that understanding needs to have been built over many examples - the architect receives control when the situation is most difficult to handle.

Emerging architectural innovations are not in the LLM's training set, so you are increasingly optimized around yesterday's solutions. This is illustrated starkly by our choice of tutorial case - the Gang-of-Four patterns do not include microservices, for example.

The basic apprenticeship space of software architects involves working with:
- design reviews
- whiteboard sessions
- pattern debates
- root-cause analysis
- architectural failures

**Tip** A good starting point is to create a list, like the one above, of the skills that are needed and how they are learned today.

**Tip** Have Red-Team reviews. These are reviews where the goal is to pick fault with the AI-generated content, not to review but to actively find the imperfections and overlooked alternatives.

**Tip** Rotate manual fulfillment. For any skill that needs to be trained and retained, have that task manually fulfilled some percentage of the time.

In **frugal** there is an illustrative [resilient registry](https://github.com/Schlumberger/frugalai/blob/main/frugal/resilient_registry.py) that can be accessed in **Thrifty** via a command-line option
```
python -m app --use-resilient-registry --user my_name
```

You will see that a user name is required with the resilient registry, that is because tracking of an individual's expertise as a training log can be key to monitoring and providing training opportunities to retain skills at the high level of expertise required.

Whilst far from being a solved problem, the [resilient registry](https://github.com/Schlumberger/frugalai/blob/main/frugal/resilient_registry.py) can provide examples of:
1. Skill-atrophy detection
2. Competency-based intervention
3. Task-specific proficiency tracking
4. Preventing "rubber-stamp" authorization by tracking how often AI recommendations are rejected in review

It currently does not, for example, guarantee that training in reasoning is applied (the user could copy-and-paste the request into their favourite LLM, by-passing the training element); it does not deliberately train outside of the workflow. So unfortunately this is no silver bullet solution.

**Tip** Before rolling out an automated workflow, think about how [Bainbridge's ironies of automation](https://www.sciencedirect.com/science/article/abs/pii/0005109883900468) apply in your case and sketch a plan to handle it.

