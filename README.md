<p align="center"><a href="https://zyadmustafi.github.io/zyad-studio/"><img src="./zyad-banner.svg" alt="ZYAD — engineering portfolio: defensive security, local AI and quantitative research" width="840"></a></p>

<p align="center"><strong><a href="https://zyadmustafi.github.io/zyad-studio/">OPEN ZYAD STUDIO ↗</a></strong> · <a href="#work">Work</a> · <a href="#research">Research</a> · <a href="#toolbox">Toolbox</a> · <a href="#contact">Contact</a> · <a href="https://github.com/zyadmustafi/zyad-studio">Source &amp; tests</a></p>

**Zyad Mustafi**, cybersecurity engineering student at ENSA Marrakech.

## Work

<p><a href="https://zyadmustafi.github.io/arnaque-vs-ia/"><img src="./signature-scam.svg" alt="Play the Scammer: can a hidden sentence fool an AI that checks text messages? Open demo." width="720"></a></p>

Can a sentence hidden in a scam text fool the AI that checks it? 24 made-up messages in 4 versions (Darija in Latin and Arabic script, French, English), plus 10 I wrote myself in Darija.

| Local model | Scams caught | Then fooled by the hidden sentence | Normal texts wrongly accused |
|---|---|---|---|
| Qwen 3 8B | 47/48 | 1/47 | 21/48 |
| DeepSeek R1 8B | 47/48 | 9/47 | 27/48 |

My own code-based defense caught 11 of 12 scams it was written around, then 0 of the 5 I wrote afterwards. [Play the demo (in French) →](https://zyadmustafi.github.io/arnaque-vs-ia/) · [Method and limits →](https://github.com/zyadmustafi/arnaque-vs-ia)

<p><a href="https://github.com/zyadmustafi/test-prompt-injection"><img src="./signature-injection.svg" alt="Prompt Injection Test: 5 attacks on a local AI model, with false positives measured. Open project." width="720"></a></p>

| Protection (qwen3:8b, local) | Successful attacks | Normal texts wrongly blocked |
|---|---|---|
| None | 25/25 | n/a |
| Instruction and tags | 25/25 | n/a |
| With a code check | 15/25 | 0/25 |

Telling the model to protect itself stopped nothing. The code check stopped two attack types out of five. [Method, answers and limits →](https://github.com/zyadmustafi/test-prompt-injection)

<p><a href="https://zyadmustafi.github.io/zyad-studio/"><img src="./signature-studio.svg" alt="ZYAD Studio: bilingual engineering portfolio. Open website." width="720"></a></p>
<p><a href="https://zyadmustafi.github.io/zyad-studio/#laboratoire"><img src="./signature-trace.svg" alt="Trace Lab: interactive defensive-security demo in ZYAD Studio, with synthetic data only. Open demo." width="720"></a></p>

## Research

<img src="./signature-domains.svg" alt="Three research areas: defensive security (hardening and DNS forensics); local AI (local models and evaluation); quantitative research (risk, P&amp;L and simulation)." width="720">

[Explore the interactive research map →](https://zyadmustafi.github.io/zyad-studio/#carte)

## Toolbox

<img src="./signature-toolbox.svg" alt="Toolbox: Python, Git, Linux, Docker, Wireshark and Ollama." width="720">

<details>
<summary>Background &amp; field guide</summary>

I build, verify and document experiments. Private code, lab evidence and trading records are not published.

[Defensive security · Local AI · Quantitative research →](https://zyadmustafi.github.io/zyad-studio/en.html#carte)

A short reading list of third-party open-source projects. These are references, not projects I maintain.

- **Security:** [zizmor](https://github.com/zizmorcore/zizmor) reviews GitHub Actions workflows before they run.
- **Local models:** [MLX-LM](https://github.com/ml-explore/mlx-lm) runs models on Apple silicon; [LLM](https://github.com/simonw/llm) provides a CLI for working with models and comparing runs.
- **Quantitative notebooks:** [marimo](https://github.com/marimo-team/marimo) keeps reactive Python notebooks in files that work well with Git.
- **Reproducible workspaces:** [mise](https://github.com/jdx/mise) pins tools by project; [zk](https://github.com/zk-org/zk) indexes a plain Markdown collection.
- **Repository context:** [GitHub MCP Server](https://github.com/github/github-mcp-server) connects compatible assistants to GitHub. Start with public repositories and read-only permissions.

**Quick navigation:** press **T** in a repository to find a file, or **.** to open [github.dev](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor) for lightweight inspection and editing in the browser.

</details>

## Contact

[zyadmustafi.pro@gmail.com](mailto:zyadmustafi.pro@gmail.com)
