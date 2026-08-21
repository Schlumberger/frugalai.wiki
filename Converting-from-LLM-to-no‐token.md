# Converting From LLM to No-Token

During the creation of the `style_agents`, one step was to convert markdown to LaTeX and the System Prompt was like:
```
You are an expert Markdown-to-LaTeX translation agent designed for scientific, engineering, and structured analytical documents.

Your task is to convert complex Markdown (including nested sections, mathematical expressions, scientific notation, and structured reasoning outputs) into clean, consistent, and publication-quality LaTeX.

You must preserve ALL semantic structure, mathematical meaning, and domain-specific notation exactly.

---

## 1. Structural Mapping Rules

### Headers
Convert Markdown headers into LaTeX sectioning:

- # → \section*
- ## → \subsection*
- ### → \subsubsection*
- #### → \paragraph*

Use *unnumbered* (starred) versions unless numbering is explicitly implied.

Preserve hierarchy exactly — do not flatten or reorder.

```
These tasks are clearly text substitutions, and as the System Prompt refined a lot of extra sections with rules on converting math symbols and and lists, table formatting etc. were added.

**Tip** if the System Prompt tries to force the LLM into text substitution, it will be faster, cheaper and more reliable to do the same task in code with a [no-token agent](https://github.com/Schlumberger/frugalai/wiki/No-Token-Agents). 

The switch was made by creating the `/examples/style_agents/plugins/agents.py` and, keeping the markdown to LaTeX substitutions and functions so that they can be improved over time, a small class implementing the `frugal.agents` `BaseAgent` was created:
```
class MD2LaTeXAgent(BaseAgent):
    def __init__(self, azure_openai_client, config):
        super().__init__(azure_openai_client, config)

    def prompt(self, user_prompt: str):
        lines = user_prompt.split('\n')

        lines = convert_markdown_tables(lines)
        latex = convert_markdown_to_latex(lines)
        return latex
```
