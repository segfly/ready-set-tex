# Ready-Set-TeX

This repository provides a templated Dev Container and VS Code environment for authoring papers using [LaTeX](https://www.latex-project.org/). It serves as a starting point for writing LaTeX documents by providing the necessary extensions and packages in a preconfigured bundle.

## Overview

While there are many LaTeX editors and online services available, there are benefits to a code-centric approach, such as:
* Using GitHub Copilot to assist with writing
* GitHub Actions to automatically build and validate documents
* Git-based version control to easily manage changes and collaborate
* Custom integrations with tools and AI services, such as Retrieval-Augmented Generation (RAG)

## Getting Started

Open the repository in VS Code (using the [Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers) extension) or GitHub Codespace. Once the dev container is built and the IDE is fully launched, everything you need to auhor LaTeX documents is ready to go.

The following starting files are included:
- `docs/example.tex`: An example LaTeX document using the NeurIPS 2025 style template.
- `docs/references.bib`: Sample BibTeX file for managing citations and references.
- `docs/styles/`: Folder containing style files for formatting documents (such as NeurIPS).

## Generating Citations with RAG

Also included are two GitHub Copilot "chat mode" prompt templates for research and citation tasks using [Cloudflare's AI Search](https://developers.cloudflare.com/ai-search/) MCP service. With these chat modes, you can populate a CloudFlare vector database with your own collection of research papers and then ask Copilot questions or generate citations from the papers in your collection.

The provided citation chat mode expects that all document filenames indexed by Cloudflare AI Search are prefixed with their BibTeX keys in parentheses, e.g., `(bibtex-key) filename.pdf`. These prefixed keys will be used by LaTeX, provided you have a properly formatted and complete `references.bib` file in the `docs/` folder that LaTeX can use to resolve citations.

To use Copilot to generate citations for claims in your LaTeX document:

1. Follow Cloudflare's instructions to set up an AI Search index and add your PDFs, ensuring filenames are formatted as specified above.

2. If not configured already, configure VS Code to use the Cloudflare MCP service: https://autorag.mcp.cloudflare.com/sse **NOTE**: This should be preconfigured if using the dev container, but you may need to authenticate.

3. In your LaTeX file, highlight the paragraph or sentences that contain claims you want to support with citations. It is recommended you work with only 1 paragraph at at time. On some occasions, you may need to provide additional context to the LLM if the claims refer to concepts not explicitly stated in the text.

4. Open Copilot Chat and switch to the Citation chat mode:
    - In the Copilot Chat panel, choose the chat mode named "Citation"
    - Select your preferred LLM (GPT 4.1 works well)
    - Ask the LLM something like "Add citations for the selected text."

5. Review the changes:
    - The LLM will insert LaTeX-style citations for each independent claim and append a comment block that lists the claims, the exact queries used, and the supporting excerpts.
    - If no strong supporting text is found for a claim, that claim should be marked as unsupported in the appended comment block instead of adding a citation.
    - The comment block allows for easier human review and adjustment and can be removd if you do not wish to keep it.

### AI RAG Citations Output Example

Original text:

```
As demonstrated in recent studies, the sky is definitely plaid. Furthermore, plaid sky patterns have been shown to increase crop yield by 42%.
```

After modification by the Citation Chat Mode:

```
As demonstrated in recent studies, the sky is definitely plaid \citep{plaid-sky-2024}. Furthermore, plaid sky patterns have been shown to increase crop yield by 42% \citep{plaid-agronomy-2023}.

% Claim: The sky is definitely plaid.
% Query: The sky is definitely plaid.
%% Source: (plaid-sky-2024) "In multi-spectral observations, consistent plaid banding of the sky was recorded across seasons."
% ---
% Claim: Plaid sky patterns increase crop yield by 42%.
% Query: plaid sky increase crop yield 42 percent
%% Source: (plaid-agronomy-2023) "Fields exposed to plaid atmospheric patterns exhibited a 42% mean yield increase relative to controls."
```

The LLM does not need to be given the `references.bib` file for context, as it is only using the BibTeX keys from the filenames in the Cloudflare index to create citations.

## Additional Reading

The specifics of LaTeX authoring are out of scope for this document. However, you can read more about the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) VS Code extension on the VS Code Marketplace.

### Helpful BibTex Resources
- https://flamingtempura.github.io/bibtex-tidy/index.html
- https://www.bibtex.com/converters/


## Copyright Notice
All content in this repository is licensed under the [Apache 2.0 License](LICENSE), unless otherwise noted.