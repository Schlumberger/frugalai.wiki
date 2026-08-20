# The Code Architect - Part 6 - Accelerating the Development Cycle

As you may have surmised given [Part 5](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-5-%E2%80%90-The-Critic-and-the-Updater), agentic systems are not well-equipped for iteratively learning a processing chain that meets the requirements of the Subject Matter Expert (SME). You may have already decided to overrule suggestions and just type in the adjustments to your System Prompt that constrain the output behaviour to match your needs. 

Of course the Critic and the Updater make some suggestions that, when you are learning to work with a specific LLM, can be helpful. Once you see the pattern, though, you can often simply type in the System Prompt you need and certainly a small amount of back-and-forth is much cheaper than extended "agentic investigation". 

Similarly, if you (the SME) know the process you would follow, the [proposed directed acyclic graph (DAG)](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-1-%E2%80%90-Generation-of-a-Plan) will not align with your idea and rather than endlessly repeat the generation process, which is costing you tokens every time, you can just [edit it to do what you want](https://github.com/Schlumberger/frugalai/wiki/Tutorial-Part-3-%E2%80%90-Custom-Workflows).

When you are asking to be **frugal**, the objective would be something like `for every agent produce the shortest text that contains the answer; and for the compute graph determine the smallest number of agents needed` which is equivalent to solving [Komogorov Complexity](https://en.wikipedia.org/wiki/Kolmogorov_complexity), which is famously not something that computers can do. 

**Tip** If you know what you want, just type it in.

If you are following the [tutorial example]() you will recall that we want