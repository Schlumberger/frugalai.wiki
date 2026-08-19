# The Code Architect - Part 5 - the Critic and the Updater

When you come across self-refining or self-improving agent systems, they will typically be using a method loosely based on [Actor-Critic Algorithms](https://en.wikipedia.org/wiki/Actor-critic_algorithm)

This means that some verification test is needed, so that the Critic can suggest what is wrong with the current prompt. Then the Updater prompt will be asked to respond to the criticism by updating the System Prompt, typically with some sort of level of change (e.g. low, moderate, or high).

Go to `localhost:5000` and click on Critic.

The format for the Critic's prompt is:
```
The system prompt: {} gave the response: {} but the expected output was: {}
``` 
where you fill in the `{}` with the existing System Prompt, the response that your original prompt gave and the neatly structured `JSON` we wanted to receive as the output in [Part 4](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-4).


