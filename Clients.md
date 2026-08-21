# Connecting to an LLM Client

In **Thrifty** there are two example clients. The `FailingClient` can be used when you have no specific API keys and are restricted to the standard chat interface of an LLM vendor. It is the minimal implementation and simply raises an exception when called.
```
from frugal.agents import Client

class FailingClient(Client):
    def chat(self, *args, **kwargs):
        raise RuntimeError("Simulated LLM failure")
```

This triggers return of control and in **Thrifty** this results in the System Prompt and User Prompt being displayed ready for copy-and-paste into an LLM vendor's chat interface, together with a text entry box where the response can be copied back. This enables the `--use-failing-client` option.

## The Client base class

The `Client` base class only requires a `chat()` method implementation.
```
class Client(ABC):
    @abstractmethod
    def chat(self,model=None,temperature=None,max_tokens=None,messages=None):
        # return the response
        pass
```
The class is a Facade pattern that hides the client's implementation features from **frugal** so that we are only dealing with the `chat()` method. You can see here that there are explicit keywords for model choice, temperature, max_tokens etc. and these can appear in the specification of agents via their `*_agent.json` files. They are, however, suggestions only because the **frugal** system can be accessed using any implementation of the 

## An AzureOpenAI Client

If you have API keys, for AzureOpenAI, for example, you should store those credentials in a separate `JSON` file and write a loading function. This is good practice as it avoids your keys being accidentally uploaded as source code. Here is the implementation in [**Thrifty**](https://github.com/Schlumberger/frugalai/blob/main/thrifty/app.py)

```
from frugal.agents import Client

def getLLM():
    try:
        from openai import AzureOpenAI
    except:
        return None
    
    if not os.path.exists("./credfile.json"):
        return None
    
    with open("credfile.json") as f:
        credentials = json.load(f)

    cfg = credentials["default"]

    return AzureOpenAI(
        api_version=cfg['api_version'],
        azure_endpoint=cfg['endpoint'],
        api_key=cfg['credential']
    )

class AzureOpenAIClient(Client):
    def __init__(self, client):
        self.client = client

    def chat(self, model=None, temperature=None, max_tokens=None, messages=None):
        response =  self.client.chat.completions.create(
            model=model,
            temperature=temperature,
            max_tokens=max_tokens,
            messages=messages
            )
        return response
```
Since `azureopenai` offers access to different models and some control over temperature etc., it explicitly passes on the keywords.

