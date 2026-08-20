# The Code Architect - Part 9 - The Ironies of Automation

In [Part 8]() our code was finished and packaged for our subject matter experts (SMEs) to start using.

Unfortunately this exposed us to the [Ironies of Automation](https://en.wikipedia.org/wiki/Ironies_of_Automation).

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
can be lost when most of the time the AI generates an architecture that works. The architect is then left with:
- cascading failures
- race conditions
- emergent coupling
- unexpected scaling collapse
This is the **handover problem** where the architect requires a deep causal understanding to diagnose the issue, but that understanding needs to have been built over many examples - the architect receives control when the situation is most difficult to handle.

Emerging architectural innovation is not in the LLM's training set, so you are increasingly optimized around yesterday's solutions. This is illustrated starkly by our choice of tutorial case - the Gang-of-Four patterns do not include microservices, for example.

The basic apprenticeship space of software architects involves working with:
- design reviews
- whiteboard sessions
- pattern debates
- root-cause analysis
- architectural failures

