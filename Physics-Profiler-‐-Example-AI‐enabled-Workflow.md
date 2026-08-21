# Physics Profiler 

The **Thrifty** tutorial steps were followed to create a system that can generate a Physics model description from a user prompt.
This example is available in [`examples/physics_agents'](https://github.com/Schlumberger/frugalai/tree/main/examples/physics_agents). The Physics Profiler demonstrates the use of the [visitor](https://github.com/Schlumberger/frugalai/wiki/Using-Visitors) and the [LANGUAGE.md](https://github.com/Schlumberger/frugalai/wiki/LANGUAGE.md). It also provides an example of [converting from LLM to no-token]() and how to decide when to switch.

## Testing the Physics Profiler

Start **Thrifty** using
```
python -m app --config ../examples/physics_agents/routes_physics.yaml
```
if you do not have an API key you can use the failing client:
```
python -m app --config ../examples/physics_agents/routes_physics.yaml --use-failing-client
```

There are two routes available, Physics Elicit and Physics. As you can see from the different graphs in **Thrifty**, Physics Elicit uses only an `IntentAgent` and Physics has the `IntentAgent` as the first in a fairly complex routing resulting in a report.

This approach is quite common, there is a "chatbot" function, the `IntentAgent`, who's goal is to refine the user's initial input into a form that is suitable for the main workflow to consume.

If you click on "Physics Elicit" and start with a prompt (or try one of your own):
```
How does a humanoid robot work?
``` 
Click `Submit`

The response will be an example break-down of the question into a more detailed structure that is a suitable base to establish a physics model.

**Tip** It is important to review this initial step because the full workflow contains 18 nodes, and each node represents a call to an LLM. Additionally, this workflow invokes additional [`examples/style_agents`](https://github.com/Schlumberger/frugalai/tree/main/examples/style_agents) to capture outputs for LaTeX reports. By making sure that the `IntentAgent` is giving reasonable responses you are reducing the risk that the overall Physics workflow fails to provide a useful output.

Go back to `localhost:5000` and click on `Physics`

Enter your prompt and click `Submit`

This time, if you are using the failing client you will need to copy-and-paste back and forth with your LLM chat interface. 

When the workflow has completed, in addition to showing all the individual agent responses in the **Thrifty** window, there will be a `content.md` and a `context.txt` file in the working directory. The `context.tex` file contains LaTeX code, which can be pasted in as sections to a LaTeX report.

The content was reworded to align with formal reporting language and formatted to LaTeX by using the [vistor system](https://github.com/Schlumberger/frugalai/wiki/Using-Visitors) which runs its own AI-enabled workflow to apply a [`LANGUAGE.md`](https://github.com/Schlumberger/frugalai/wiki/LANGUAGE.md)
